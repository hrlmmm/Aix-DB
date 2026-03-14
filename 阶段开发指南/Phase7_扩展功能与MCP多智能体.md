# Phase 7：扩展功能与 MCP 多智能体

> 实现高级功能和 MCP 多智能体协作

---

## 📌 阶段目标

本阶段的目标是实现高级功能和 MCP 多智能体协作。具体需要完成：

1. **术语管理** - 基于向量相似度搜索
2. **数据训练** - 基于向量库的示例学习
3. **文件问答** - PDF、Word 文档解析
4. **Excel 数据分析** - Excel 文件智能分析
5. **深度研究 Agent** - 多阶段深度研究
6. **MCP 工具集成** - MCP 多智能体协作

---

## 🧠 扩展功能的意义

**完善产品功能**：

1. **术语管理** - 让 AI 理解业务术语
2. **数据训练** - 让 AI 学习示例，持续优化
3. **文件问答** - 支持非结构化数据
4. **Excel 分析** - 处理表格数据
5. **深度研究** - 复杂问题的多轮分析

---

## 🛠️ 详细实操步骤

### 第一步：数据训练服务

**目的**：管理问答示例，让 AI 学习持续优化

**操作步骤**：

创建 `services/data_training_service.py`：

```python
import json
import logging
from datetime import datetime
from typing import List, Dict, Optional

from model.db_connection_pool import get_db_pool
from model.db_models import TDataTraining
from model.serializers import model_to_dict

logger = logging.getLogger(__name__)
pool = get_db_pool()


async def page_data_training(page: int, size: int, question: Optional[str] = None, oid: int = 1) -> Dict[str, Any]:
    """
    分页查询数据训练列表
    
    Args:
        page: 页码
        size: 每页数量
        question: 搜索关键词
        oid: 组织ID
        
    Returns:
        分页结果
    """
    with pool.get_session() as session:
        query = session.query(TDataTraining)
        
        if question:
            query = query.filter(TDataTraining.question.ilike(f"%{question}%"))
        
        total_count = query.count()
        records = query.order_by(desc(TDataTraining.create_time)).offset((page - 1) * size).limit(size).all()
        
        return {
            "records": [model_to_dict(r) for r in records],
            "total_count": total_count,
            "current_page": page,
            "total_pages": (total_count + size - 1) // size
        }


async def create_training(data: Dict[str, Any], oid: int = 1) -> bool:
    """
    创建数据训练
    
    Args:
        data: 训练数据 (question, answer, datasource_ids)
        
    Returns:
        是否成功
    """
    with pool.get_session() as session:
        training = TDataTraining(
            oid=oid,
            question=data["question"],
            answer=data["answer"],
            datasource_ids=json.dumps(data.get("datasource_ids", [])) if data.get("datasource_ids") else None,
            enabled=True,
            create_time=int(datetime.now().timestamp())
        )
        session.add(training)
        session.commit()
        return True


async def update_training(data: Dict[str, Any], oid: int = 1) -> bool:
    """
    更新数据训练
    """
    with pool.get_session() as session:
        training = session.query(TDataTraining).filter(TDataTraining.id == data["id"]).first()
        if not training:
            return False
        
        if "question" in data:
            training.question = data["question"]
        if "answer" in data:
            training.answer = data["answer"]
        if "datasource_ids" in data:
            training.datasource_ids = json.dumps(data["datasource_ids"])
        
        session.commit()
        return True


async def delete_training(ids: List[int]) -> bool:
    """删除数据训练"""
    with pool.get_session() as session:
        session.query(TDataTraining).filter(TDataTraining.id.in_(ids)).delete(synchronize_session=False)
        session.commit()
        return True


async def enable_training(training_id: int, enabled: bool) -> bool:
    """启用/禁用数据训练"""
    with pool.get_session() as session:
        training = session.query(TDataTraining).filter(TDataTraining.id == training_id).first()
        if training:
            training.enabled = enabled
            session.commit()
        return True
```

**源码对照**：
- 完整实现：[services/data_training_service.py](file:///d:/PycharmProjects/Aix-DB/services/data_training_service.py)

---

### 第二步：术语管理服务

**目的**：管理业务术语，让 AI 理解特定词汇

**操作步骤**：

创建 `services/terminology_service.py`：

```python
import json
import logging
import os
from datetime import datetime
from typing import List, Optional

from sqlalchemy import or_, text, desc
from sqlalchemy.orm import Session

from common.exception import MyException
from constants.code_enum import SysCodeEnum
from common.llm_util import get_llm
from model.db_connection_pool import get_db_pool
from model.db_models import TTerminology
from model.serializers import model_to_dict
from services.embedding_service import get_default_embedding_model

logger = logging.getLogger(__name__)
pool = get_db_pool()

EMBEDDING_ENABLED = os.getenv("EMBEDDING_ENABLED", "true").lower() == "true"


async def query_terminology_list(page: int, size: int, word: Optional[str] = None, dslist: Optional[List[int]] = None):
    """
    分页查询术语
    
    Args:
        page: 页码
        size: 每页数量
        word: 搜索关键词
        dslist: 数据源ID列表
        
    Returns:
        分页结果
    """
    with pool.get_session() as session:
        query = session.query(TTerminology)
        
        # 筛选条件
        filters = [TTerminology.pid.is_(None)]  # 只查询父节点
        
        if word:
            # 搜索匹配
            matched_ids_query = session.query(TTerminology.id).filter(
                TTerminology.word.ilike(f"%{word}%")
            )
            matched_ids = [row[0] for row in matched_ids_query.all()]
            
            if matched_ids:
                parent_ids_query = session.query(TTerminology.pid).filter(
                    TTerminology.id.in_(matched_ids),
                    TTerminology.pid.isnot(None)
                )
                parent_ids = [row[0] for row in parent_ids_query.all()]
                
                all_candidate_ids = set(matched_ids) | set(parent_ids)
                filters.append(TTerminology.id.in_(all_candidate_ids))
            else:
                return {"records": [], "total_count": 0}

        if dslist:
            # 数据源筛选
            ds_conditions = [TTerminology.specific_ds == False]
            filters.append(or_(*ds_conditions))

        query = query.filter(*filters)
        
        total_count = query.count()
        records = query.order_by(desc(TTerminology.create_time)).offset((page - 1) * size).limit(size).all()
        
        result_list = []
        for record in records:
            item = model_to_dict(record)
            result_list.append(item)
        
        return {
            "records": result_list,
            "total_count": total_count,
            "current_page": page,
            "total_pages": (total_count + size - 1) // size
        }


async def add_terminology(data: dict) -> bool:
    """
    添加术语
    
    Args:
        data: 术语数据
        
    Returns:
        是否成功
    """
    with pool.get_session() as session:
        # 生成 embedding
        embedding = None
        if EMBEDDING_ENABLED and data.get("word"):
            try:
                embedding_model = get_default_embedding_model()
                embedding = embedding_model.embed_query(data["word"])
            except Exception as e:
                logger.warning(f"生成 embedding 失败: {e}")

        new_term = TTerminology(
            oid=data.get("oid", 1),
            pid=data.get("pid"),
            word=data.get("word"),
            description=data.get("description"),
            specific_ds=data.get("specific_ds", False),
            datasource_ids=json.dumps(data.get("datasource_ids", [])) if data.get("datasource_ids") else None,
            enabled=data.get("enabled", True),
            embedding=embedding,
        )
        session.add(new_term)
        session.commit()
        return True


async def search_terminology_by_embedding(query: str, top_k: int = 5) -> List[dict]:
    """
    通过向量搜索术语
    
    Args:
        query: 查询文本
        top_k: 返回数量
        
    Returns:
        匹配的术语列表
    """
    if not EMBEDDING_ENABLED:
        return []
    
    try:
        embedding_model = get_default_embedding_model()
        query_embedding = embedding_model.embed_query(query)
        
        with pool.get_session() as session:
            # 使用 pgvector 的相似度搜索
            # 假设 embedding 字段是 VECTOR 类型
            sql = text("""
                SELECT * FROM t_terminology 
                WHERE embedding IS NOT NULL 
                ORDER BY embedding <=> :query_embedding::vector
                LIMIT :top_k
            """)
            
            result = session.execute(sql, {
                "query_embedding": str(query_embedding),
                "top_k": top_k
            })
            
            records = result.fetchall()
            return [dict(row._mapping) for row in records]
            
    except Exception as e:
        logger.error(f"向量搜索失败: {e}")
        return []
```

**源码对照**：
- 完整实现：[services/terminology_service.py](file:///d:/PycharmProjects/Aix-DB/services/terminology_service.py)

---

### 第二步：Embedding 服务

**目的**：提供文本向量化的能力

创建 `services/embedding_service.py`：

```python
import os
import logging
from typing import Optional

from model.db_connection_pool import get_db_pool
from model.db_models import TAiModel
from model.serializers import model_to_dict

logger = logging.getLogger(__name__)

pool = get_db_pool()


def get_default_embedding_model():
    """
    获取默认的 Embedding 模型
    
    从数据库查询默认的 Embedding 模型配置
    """
    with pool.get_session() as session:
        model = session.query(TAiModel).filter(
            TAiModel.default_model == True,
            TAiModel.model_type == 2  # 2 = Embedding
        ).first()
        
        if not model:
            # 使用默认配置
            from langchain_openai import OpenAIEmbeddings
            return OpenAIEmbeddings(
                model="text-embedding-ada-002",
                api_key=os.getenv("OPENAI_API_KEY"),
            )
        
        # 根据模型配置创建
        model_dict = model_to_dict(model)
        
        if model.supplier == 1:  # OpenAI
            from langchain_openai import OpenAIEmbeddings
            return OpenAIEmbeddings(
                model=model.base_model,
                api_key=model.api_key,
                base_url=model.api_domain,
            )
        elif model.supplier == 3:  # Ollama
            from langchain_community.embeddings import OllamaEmbeddings
            return OllamaEmbeddings(
                model=model.base_model,
            )
        
        # 默认返回
        from langchain_openai import OpenAIEmbeddings
        return OpenAIEmbeddings(model="text-embedding-ada-002")


def get_embedding(text: str) -> list:
    """
    获取文本的向量表示
    
    Args:
        text: 输入文本
        
    Returns:
        向量列表
    """
    embedding_model = get_default_embedding_model()
    return embedding_model.embed_query(text)
```

**源码对照**：
- 完整实现：[services/embedding_service.py](file:///d:/PycharmProjects/Aix-DB/services/embedding_service.py)

---

### 第三步：文件问答服务

**目的**：支持 PDF、Word 等文档的智能问答

创建 `services/file_chat_service.py`：

```python
import json
import logging
import os
from typing import List, Dict, Any

import pymupdf
import pymupdf4llm
from docx import Document

from common.llm_util import get_llm
from common.minio_util import MinioUtils
from constants.code_enum import IntentEnum

logger = logging.getLogger(__name__)


class FileChatService:
    """
    文件问答服务
    
    支持 PDF、Word 等文档的智能问答
    """
    
    def __init__(self):
        self.minio_utils = MinioUtils()
    
    def extract_text_from_pdf(self, file_path: str) -> str:
        """
        从 PDF 提取文本
        
        Args:
            file_path: 文件路径
            
        Returns:
            提取的文本
        """
        try:
            # 使用 pymupdf4llm 提取
            text = pymupdf4llm.to_markdown(file_path)
            return text
        except Exception as e:
            logger.error(f"PDF 文本提取失败: {e}")
            # 备用方案
            doc = pymupdf.open(file_path)
            text = ""
            for page in doc:
                text += page.get_text()
            return text
    
    def extract_text_from_docx(self, file_path: str) -> str:
        """
        从 Word 文档提取文本
        """
        doc = Document(file_path)
        text = ""
        for para in doc.paragraphs:
            text += para.text + "\n"
        return text
    
    def extract_text(self, file_path: str, file_type: str) -> str:
        """
        根据文件类型提取文本
        
        Args:
            file_path: 文件路径
            file_type: 文件类型 (pdf, docx, txt)
            
        Returns:
            提取的文本
        """
        if file_type.lower() == "pdf":
            return self.extract_text_from_pdf(file_path)
        elif file_type.lower() in ["docx", "doc"]:
            return self.extract_text_from_docx(file_path)
        else:
            # 纯文本
            with open(file_path, "r", encoding="utf-8") as f:
                return f.read()
    
    async def chat(self, query: str, file_key: str, chat_id: str = None) -> Dict[str, Any]:
        """
        文件问答
        
        Args:
            query: 用户问题
            file_key: MinIO 中的文件路径
            chat_id: 会话ID
            
        Returns:
            问答结果
        """
        # 1. 从 MinIO 下载文件
        bucket_name = os.getenv("MINIO_DEFAULT_BUCKET", "filedata")
        
        try:
            # 临时下载文件
            file_data = self.minio_utils.download_file(bucket_name, file_key)
            
            # 保存到临时文件
            import tempfile
            with tempfile.NamedTemporaryFile(delete=False) as tmp:
                tmp.write(file_data)
                tmp_path = tmp.name
            
            # 2. 提取文本
            file_type = file_key.split(".")[-1]
            text = self.extract_text(tmp_path, file_type)
            
            # 3. 使用 LLM 回答
            prompt = f"""基于以下文档内容回答用户问题。

文档内容:
{text[:8000]}  # 限制长度

用户问题: {query}

请基于文档内容回答问题。如果文档中没有相关信息，请说明。"""
            
            llm = get_llm(temperature=0.3)
            from langchain.schema import HumanMessage
            messages = [HumanMessage(content=prompt)]
            response = llm.invoke(messages)
            
            return {
                "answer": response.content,
                "source": file_key
            }
            
        except Exception as e:
            logger.error(f"文件问答失败: {e}")
            return {
                "answer": f"处理文件失败: {str(e)}",
                "source": None
            }
```

**源码对照**：
- 完整实现：[services/file_chat_service.py](file:///d:/PycharmProjects/Aix-DB/services/file_chat_service.py)

---

### 第四步：Excel 分析 Agent

**目的**：Excel 文件的智能分析

创建 `agent/excel/excel_agent.py`：

```python
import json
import logging
import os
import uuid
from typing import Any, Dict, Optional

from agent.excel.excel_agent_state import ExcelAgentState
from agent.excel.excel_sql_node import excel_sql_node
from agent.excel.excel_summarizer import excel_summarizer
from agent.excel.excel_graph import create_excel_graph

logger = logging.getLogger(__name__)


class ExcelAgent:
    """
    Excel 分析 Agent
    
    用于分析 Excel/CSV 文件，回答数据问题
    """
    
    def __init__(self):
        self.running_tasks = {}
    
    async def run_agent(
        self,
        query: str,
        response=None,
        chat_id: str = None,
        uuid_str: str = None,
        user_token=None,
        file_list: list = None,
    ) -> None:
        """
        运行 Excel 分析 Agent
        
        Args:
            query: 用户问题
            response: 响应对象
            chat_id: 会话ID
            uuid_str: 唯一ID
            user_token: 用户 Token
            file_list: 文件列表
        """
        try:
            # 1. 初始化状态
            initial_state = ExcelAgentState(
                user_query=query,
                file_list=file_list or [],
                attempts=0,
            )
            
            # 2. 创建工作流图
            graph = create_excel_graph()
            
            # 3. 执行工作流
            async for event in graph.astream(initial_state):
                # 处理事件...
                pass
            
        except Exception as e:
            logger.error(f"Excel Agent 执行失败: {e}")
            # 错误处理...
```

**源码对照**：
- 完整实现：[agent/excel/excel_agent.py](file:///d:/PycharmProjects/Aix-DB/agent/excel/excel_agent.py)

---

### 第五步：深度研究 Agent

**目的**：复杂问题的多阶段深度研究

创建 `agent/deepagent/deep_research_agent.py`：

```python
import logging
from typing import Any, Dict

from agent.deepagent.deep_research_agent import DeepAgent

logger = logging.getLogger(__name__)


class DeepAgent:
    """
    深度研究 Agent
    
    用于复杂问题的多阶段深度研究
    """
    
    def __init__(self):
        self.running_tasks = {}
    
    async def run_agent(
        self,
        query: str,
        response=None,
        chat_id: str = None,
        uuid_str: str = None,
        user_token=None,
    ) -> None:
        """
        运行深度研究 Agent
        
        Args:
            query: 用户问题
            response: 响应对象
            chat_id: 会话ID
            uuid_str: 唯一ID
            user_token: 用户 Token
        """
        try:
            # 1. 问题分析
            # 2. 信息收集
            # 3. 多轮推理
            # 4. 报告生成
            
            logger.info(f"深度研究: {query}")
            
        except Exception as e:
            logger.error(f"Deep Agent 执行失败: {e}")
```

**源码对照**：
- 完整实现：[agent/deepagent/deep_research_agent.py](file:///d:/PycharmProjects/Aix-DB/agent/deepagent/deep_research_agent.py)

---

### 第六步：MCP 工具集成

**目的**：MCP 多智能体协作

创建 `agent/mcp/query_qa_history_mcp.py`：

```python
import logging
from typing import Any, Dict, List

logger = logging.getLogger(__name__)


class QueryQAMCP:
    """
    MCP 工具：查询问答历史
    
    用于在 Agent 执行过程中查询历史问答记录
    """
    
    def __init__(self):
        pass
    
    async def execute(self, user_id: int, limit: int = 10) -> List[Dict]:
        """
        查询用户的问答历史
        
        Args:
            user_id: 用户ID
            limit: 返回数量
            
        Returns:
            问答历史列表
        """
        from services.user_service import execute_sql_dict
        
        sql = f"""
            SELECT uuid, question, to2_answer, create_time 
            FROM t_user_qa_record 
            WHERE user_id = {user_id}
            ORDER BY create_time DESC
            LIMIT {limit}
        """
        
        try:
            result = execute_sql_dict(sql)
            return result
        except Exception as e:
            logger.error(f"查询问答历史失败: {e}")
            return []
    
    def get_tool_definition(self) -> Dict:
        """
        获取 MCP 工具定义
        
        用于注册到 MCP 服务器
        """
        return {
            "name": "query_qa_history",
            "description": "查询用户的问答历史记录",
            "parameters": {
                "type": "object",
                "properties": {
                    "user_id": {
                        "type": "integer",
                        "description": "用户ID"
                    },
                    "limit": {
                        "type": "integer",
                        "description": "返回数量，默认10",
                        "default": 10
                    }
                },
                "required": ["user_id"]
            }
        }
```

**源码对照**：
- 完整实现：[agent/mcp/query_qa_history_mcp.py](file:///d:/PycharmProjects/Aix-DB/agent/mcp/query_qa_history_mcp.py)

---

### 第七步：技能/Skill 管理

**目的**：管理 Agent 的技能配置，支持灵活扩展

**操作步骤**：

创建 `services/skill_service.py`（如需要）和了解 `controllers/skill_api.py`：

```python
# skill_api.py 中的主要接口
from sanic import Blueprint, Request
from sanic_ext import openapi

from common.res_decorator import async_json_resp
from common.token_decorator import check_token

bp = Blueprint("skillService", url_prefix="/system/skill")


@bp.get("/list")
@openapi.summary("查询技能列表")
@openapi.tag("技能管理")
@check_token
@async_json_resp
async def list_skills(request: Request):
    """
    查询技能列表
    
    技能是指 Agent 可以使用的工具或能力
    如：SQL 编写技能、报表生成技能、图表探索技能等
    """
    # 实现略
    pass
```

**源码对照**：
- 完整实现：[controllers/skill_api.py](file:///d:/PycharmProjects/Aix-DB/controllers/skill_api.py)

---

## ✅ 阶段验收标准

完成本阶段后，你应该能够：

1. ✅ 术语管理：增删改查
2. ✅ 向量搜索：相似术语检索
3. ✅ 文件问答：PDF/Word 解析
4. ✅ Excel 分析：数据分析
5. ✅ 深度研究：多阶段推理
6. ✅ MCP 工具：多智能体协作

---

## 📚 源码对照汇总表

| 功能模块 | 参考文件 |
|----------|----------|
| 术语服务 | [services/terminology_service.py](file:///d:/PycharmProjects/Aix-DB/services/terminology_service.py) |
| Embedding 服务 | [services/embedding_service.py](file:///d:/PycharmProjects/Aix-DB/services/embedding_service.py) |
| 文件服务 | [services/file_chat_service.py](file:///d:/PycharmProjects/Aix-DB/services/file_chat_service.py) |
| Excel Agent | [agent/excel/excel_agent.py](file:///d:/PycharmProjects/Aix-DB/agent/excel/excel_agent.py) |
| Deep Agent | [agent/deepagent/deep_research_agent.py](file:///d:/PycharmProjects/Aix-DB/agent/deepagent/deep_research_agent.py) |
| MCP 工具 | [agent/mcp/query_qa_history_mcp.py](file:///d:/PycharmProjects/Aix-DB/agent/mcp/query_qa_history_mcp.py) |

---

## 🎉 恭喜完成！

**所有 7 个阶段已全部完成！**

你已成功构建了一个完整的：
- ✅ 企业级后端架构
- ✅ 用户认证系统
- ✅ AI 模型集成层
- ✅ Text2SQL 核心引擎
- ✅ 扩展功能模块

---

**✅ Phase 7 开发指南完成！**
