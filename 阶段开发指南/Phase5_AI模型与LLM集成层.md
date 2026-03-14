# Phase 5：AI 模型与 LLM 集成层

> 实现 AI 模型管理和大语言模型调用能力

---

## 📌 阶段目标

本阶段的目标是实现 AI 模型管理和 LLM 调用能力。具体需要完成：

1. **AI 模型配置管理** - 支持多供应商（OpenAI、DeepSeek、Azure、Ollama 等）
2. **Embedding 模型管理** - 向量嵌入模型配置
3. **统一的 LLM 调用封装** - 屏蔽不同供应商的差异
4. **智能对话服务** - 对接各种智能体

---

## 🧠 为什么要单独做 LLM 集成层？

**LLM 是 AI 应用的核心**：

1. **统一接口** - 不同的 LLM 供应商有不同的 API，用统一层屏蔽差异
2. **配置化管理** - 模型信息存在数据库中，动态可配置
3. **热插拔** - 切换模型不需要改代码
4. **Agent 集成** - 为 Text2SQL、Excel 分析等 Agent 提供 LLM 能力

---

## 🛠️ 详细实操步骤

### 第一步：理解 AI 模型表结构

**目的**：了解需要存储哪些模型配置

AI 模型表 `t_ai_model` 包含以下字段：

| 字段 | 说明 |
|------|------|
| id | 模型 ID |
| supplier | 供应商（1:OpenAI, 2:Azure, 3:Ollama, 5:DeepSeek 等） |
| name | 模型名称 |
| model_type | 模型类型（1:LLM, 2:Embedding, 3:Rerank） |
| base_model | 基础模型名 |
| default_model | 是否默认模型 |
| api_key | API 密钥 |
| api_domain | API 地址 |
| protocol | 协议（1:OpenAI, 2:Ollama） |
| config | 配置 JSON |
| status | 状态 |
| create_time | 创建时间 |

---

### 第二步：创建 AI 模型服务层

**目的**：实现模型的增删改查

**操作步骤**：

创建 `services/aimodel_service.py`：

```python
import json
import logging
from datetime import datetime
from typing import List, Optional

from sqlalchemy import desc

from common.exception import MyException
from constants.code_enum import SysCodeEnum
from model.db_connection_pool import get_db_pool
from model.db_models import TAiModel
from model.serializers import model_to_dict

logger = logging.getLogger(__name__)
pool = get_db_pool()


async def query_model_list(keyword: str = None, model_type: int = None) -> List[dict]:
    """
    查询模型列表
    
    Args:
        keyword: 搜索关键词
        model_type: 模型类型（1:LLM, 2:Embedding, 3:Rerank）
        
    Returns:
        模型列表
    """
    with pool.get_session() as session:
        query = session.query(TAiModel)
        
        if keyword:
            query = query.filter(TAiModel.name.like(f"%{keyword}%"))
        
        if model_type:
            query = query.filter(TAiModel.model_type == model_type)
        
        # 按 default_model 降序，再按 name 升序
        models = query.order_by(desc(TAiModel.default_model), TAiModel.name).all()
        
        result = []
        for model in models:
            m_dict = model_to_dict(model)
            result.append(m_dict)
        return result


async def get_model_detail(model_id: int) -> dict:
    """
    获取模型详情
    """
    with pool.get_session() as session:
        model = session.query(TAiModel).filter(TAiModel.id == model_id).first()
        if not model:
            raise MyException(SysCodeEnum.PARAM_ERROR, "Model not found")
        
        data = model_to_dict(model)
        if data.get('config'):
            try:
                data['config_list'] = json.loads(data['config'])
            except:
                data['config_list'] = []
        else:
            data['config_list'] = []
        return data


async def add_model(data: dict) -> bool:
    """
    添加模型
    
    Args:
        data: 模型数据字典
        
    Returns:
        是否成功
    """
    with pool.get_session() as session:
        model_type = data.get('model_type', 1)
        
        # 第一个 LLM 默认为默认模型
        is_default = False
        if model_type == 1:
            count = session.query(TAiModel).filter(
                TAiModel.model_type == 1
            ).count()
            is_default = (count == 0)

        config_list = data.get('config_list', [])
        config_str = json.dumps(config_list)

        # 处理 api_key：空字符串转换为 None
        api_key = data.get('api_key')
        if api_key is not None and api_key.strip() == '':
            api_key = None

        new_model = TAiModel(
            name=data['name'],
            base_model=data['base_model'],
            model_type=data.get('model_type', 1),
            supplier=data.get('supplier', 1),
            protocol=data.get('protocol', 1),
            api_domain=data['api_domain'],
            api_key=api_key,
            config=config_str,
            default_model=is_default,
            status=1,
            create_time=int(datetime.now().timestamp())
        )
        session.add(new_model)
        session.commit()
        return True


async def update_model(model_id: int, data: dict) -> bool:
    """
    更新模型
    """
    with pool.get_session() as session:
        model = session.query(TAiModel).filter(TAiModel.id == model_id).first()
        if not model:
            raise MyException(SysCodeEnum.PARAM_ERROR, "Model not found")
        
        # 更新字段
        if 'name' in data:
            model.name = data['name']
        if 'base_model' in data:
            model.base_model = data['base_model']
        if 'supplier' in data:
            model.supplier = data['supplier']
        if 'api_domain' in data:
            model.api_domain = data['api_domain']
        if 'api_key' in data:
            model.api_key = data['api_key'] if data['api_key'] else None
        if 'model_type' in data:
            model.model_type = data['model_type']
        if 'protocol' in data:
            model.protocol = data['protocol']
        if 'config' in data:
            model.config = json.dumps(data['config'])
        
        session.commit()
        return True


async def delete_model(model_id: int) -> bool:
    """
    删除模型
    """
    with pool.get_session() as session:
        model = session.query(TAiModel).filter(TAiModel.id == model_id).first()
        if not model:
            raise MyException(SysCodeEnum.PARAM_ERROR, "Model not found")
        
        session.delete(model)
        session.commit()
        return True


async def set_default_model(model_id: int) -> bool:
    """
    设置默认模型
    """
    with pool.get_session() as session:
        # 先取消所有默认
        session.query(TAiModel).filter(
            TAiModel.model_type == 1
        ).update({'default_model': False})
        
        # 设置新的默认模型
        model = session.query(TAiModel).filter(TAiModel.id == model_id).first()
        if not model:
            raise MyException(SysCodeEnum.PARAM_ERROR, "Model not found")
        
        model.default_model = True
        session.commit()
        return True
```

**源码对照**：
- 完整实现：[services/aimodel_service.py](file:///d:/PycharmProjects/Aix-DB/services/aimodel_service.py)

---

### 第三步：创建 AI 模型 API 控制器

**目的**：提供 HTTP 接口

**操作步骤**：

创建 `controllers/aimodel_api.py`：

```python
from sanic import Blueprint, Request
from sanic_ext import openapi

from common.res_decorator import async_json_resp
from common.token_decorator import check_token
from common.param_parser import parse_params
from services.aimodel_service import (
    query_model_list,
    get_model_detail,
    add_model,
    update_model,
    delete_model,
    set_default_model,
    check_llm_status,
    fetch_base_models,
)
from model.schemas import get_schema, AiModelListResponse, AiModelDetailResponse, AiModelCreator, AiModelEditor

bp = Blueprint("aiModelService", url_prefix="/system/aimodel")


@bp.get("/")
@openapi.summary("查询模型列表")
@openapi.tag("模型管理")
@openapi.parameter("keyword", str, description="搜索关键词")
@openapi.parameter("model_type", int, description="模型类型")
@openapi.response(200, {"application/json": {"schema": get_schema(AiModelListResponse)}})
@check_token
@async_json_resp
async def list_models(request: Request):
    """查询模型列表"""
    keyword = request.args.get("keyword")
    model_type = request.args.get("model_type")
    if model_type:
        try:
            model_type = int(model_type)
        except ValueError:
            model_type = None
    return await query_model_list(keyword, model_type)


@bp.get("/<id:int>")
@openapi.summary("获取模型详情")
@openapi.tag("模型管理")
@openapi.response(200, {"application/json": {"schema": get_schema(AiModelDetailResponse)}})
@check_token
@async_json_resp
async def get_model(request: Request, id: int):
    """获取模型详情"""
    return await get_model_detail(id)


@bp.post("/")
@openapi.summary("添加模型")
@openapi.tag("模型管理")
@openapi.body({"application/json": {"schema": get_schema(AiModelCreator)}})
@check_token
@async_json_resp
@parse_params
async def create_model(request: Request, body: AiModelCreator):
    """添加模型"""
    return await add_model(body.model_dump())


@bp.put("/")
@openapi.summary("更新模型")
@openapi.tag("模型管理")
@openapi.body({"application/json": {"schema": get_schema(AiModelEditor)}})
@check_token
@async_json_resp
@parse_params
async def modify_model(request: Request, body: AiModelEditor):
    """更新模型"""
    return await update_model(body.id, body.model_dump())


@bp.delete("/<id:int>")
@openapi.summary("删除模型")
@openapi.tag("模型管理")
@check_token
@async_json_resp
async def remove_model(request: Request, id: int):
    """删除模型"""
    return await delete_model(id)


@bp.post("/set_default/<id:int>")
@openapi.summary("设置默认模型")
@openapi.tag("模型管理")
@check_token
@async_json_resp
async def set_default(request: Request, id: int):
    """设置默认模型"""
    return await set_default_model(id)
```

**源码对照**：
- 完整实现：[controllers/aimodel_api.py](file:///d:/PycharmProjects/Aix-DB/controllers/aimodel_api.py)

---

### 第四步：创建 LLM 服务层

**目的**：统一的 LLM 调用入口，对接各种 Agent

**操作步骤**：

创建 `services/llm_service.py`：

```python
import json
import logging
import os
import re
import traceback

import aiohttp
import requests

from agent.common_react_agent import CommonReactAgent
from agent.deepagent.deep_research_agent import DeepAgent
from agent.excel.excel_agent import ExcelAgent
from agent.text2sql.text2_sql_agent import Text2SqlAgent
from common.exception import MyException
from constants.code_enum import DataTypeEnum, DiFyCodeEnum, IntentEnum, SysCodeEnum
from constants.dify_rest_api import DiFyRestApi
from services.db_qadata_process import process
from services.user_service import (
    add_question_record,
    decode_jwt_token,
    query_user_qa_record,
)

logger = logging.getLogger(__name__)


class QaContext:
    """问答上下文信息"""
    def __init__(self, token, question, chat_id):
        self.token = token
        self.question = question
        self.chat_id = chat_id


# 创建 Agent 实例
common_agent = CommonReactAgent()
sql_agent = Text2SqlAgent()
excel_agent = ExcelAgent()
deep_agent = DeepAgent()


class LLMRequest:
    """
    LLM 请求服务类
    
    根据 qa_type 分发到不同的 Agent
    """

    def __init__(self):
        pass

    async def exec_query(self, res, req_obj=None, token=None):
        """
        执行问答请求
        
        根据 qa_type 类型分发到不同的 Agent：
        - COMMON_QA: 通用问答
        - DATABASE_QA: 数据问答（Text2SQL）
        - FILEDATA_QA: 表格问答（Excel）
        - REPORT_QA: 深度搜索
        """
        try:
            if req_obj is None:
                # 从请求流中获取请求体
                req_body_content = res.request.body
                body_str = req_body_content.decode("utf-8")
                req_obj = json.loads(body_str)

            logging.info(f"query param: {json.dumps(req_obj, ensure_ascii=False)}")

            # 获取请求参数
            chat_id = req_obj.get("chat_id")
            qa_type = req_obj.get("qa_type")
            uuid_str = req_obj.get("uuid")
            file_list = req_obj.get("file_list")
            datasource_id = req_obj.get("datasource_id")
            query = req_obj.get("query")
            
            # 清理查询文本中的空白字符
            cleaned_query = re.sub(r"\s+", "", query) if query else ""

            # 获取 Token
            if token is None:
                token = res.request.headers.get("Authorization")
                if not token:
                    raise MyException(SysCodeEnum.c_401)
                if token.startswith("Bearer "):
                    token = token.split(" ")[1]

            # 根据问答类型调用不同的 Agent
            if qa_type == IntentEnum.COMMON_QA.value[0]:
                # 通用问答
                await common_agent.run_agent(
                    query, res, chat_id, uuid_str, token, file_list
                )
                return None
                
            elif qa_type == IntentEnum.DATABASE_QA.value[0]:
                # 数据问答（Text2SQL）
                await sql_agent.run_agent(
                    query, res, chat_id, uuid_str, token, datasource_id
                )
                return None
                
            elif qa_type == IntentEnum.FILEDATA_QA.value[0]:
                # 表格问答（Excel）
                await excel_agent.run_agent(
                    query, res, chat_id, uuid_str, token, file_list
                )
                return None
                
            elif qa_type == IntentEnum.REPORT_QA.value[0]:
                # 深度搜索
                await deep_agent.run_agent(
                    query, res, chat_id, uuid_str, token
                )
                return None
            else:
                raise MyException(SysCodeEnum.PARAM_ERROR, "未知的问答类型")

        except MyException:
            raise
        except Exception as e:
            traceback.print_exception(e)
            logger.error(f"LLM 请求处理失败: {e}")
            raise MyException(SysCodeEnum.SYSTEM_ERROR, f"处理失败: {str(e)}")
```

**源码对照**：
- 完整实现：[services/llm_service.py](file:///d:/PycharmProjects/Aix-DB/services/llm_service.py)

---

### 第五步：创建对话 API 控制器

**目的**：提供统一的问答入口

**操作步骤**：

创建 `controllers/db_chat_api.py`：

```python
from sanic import Blueprint, Request
from sanic_ext import openapi

from common.res_decorator import async_json_resp
from common.token_decorator import check_token
from services.llm_service import LLMRequest

bp = Blueprint("dbChatService", url_prefix="/chat")


@bp.post("/query")
@openapi.summary("通用问答接口")
@openapi.description("统一的问答入口，根据 qa_type 自动分发到不同的 Agent")
@openapi.tag("问答服务")
@openapi.parameter("Authorization", str, description="Bearer Token", location="header")
@check_token
@openapi.body(
    {
        "application/json": {
            "type": "object",
            "properties": {
                "query": {"type": "string", "description": "用户问题"},
                "qa_type": {"type": "string", "description": "问答类型: COMMON_QA, DATABASE_QA, FILEDATA_QA, REPORT_QA"},
                "chat_id": {"type": "string", "description": "会话ID"},
                "uuid": {"type": "string", "description": "唯一ID"},
                "datasource_id": {"type": "integer", "description": "数据源ID"},
                "file_list": {"type": "array", "items": {"type": "object"}, "description": "文件列表"},
            },
            "required": ["query", "qa_type", "chat_id"]
        }
    },
    description="请求体",
    required=True,
)
async def chat_query(request: Request):
    """
    统一的问答入口
    
    支持四种问答类型：
    - COMMON_QA: 通用问答
    - DATABASE_QA: 数据问答
    - FILEDATA_QA: 表格问答
    - REPORT_QA: 深度搜索
    """
    llm_request = LLMRequest()
    return await llm_request.exec_query(request)
```

**源码对照**：
- 完整实现：[controllers/db_chat_api.py](file:///d:/PycharmProjects/Aix-DB/controllers/db_chat_api.py)

---

### 第六步：注册 Blueprint

**目的**：将 AI 模型和对话服务注册到应用

修改 `serv.py`，添加 Blueprint 注册：

```python
# 导入 Blueprint
from controllers.aimodel_api import bp as aimodel_bp
from controllers.db_chat_api import bp as chat_bp

# 创建 Sanic 应用
app = Sanic("Aix-DB", configure_logging=False)

# 注册 Blueprint
app.blueprint(aimodel_bp)
app.blueprint(chat_bp)
```

---

## ✅ 阶段验收标准

完成本阶段后，你应该能够：

1. ✅ GET `/system/aimodel/` 查询模型列表
2. ✅ POST `/system/aimodel/` 添加模型
3. ✅ PUT `/system/aimodel/` 更新模型
4. ✅ DELETE `/system/aimodel/<id>` 删除模型
5. ✅ POST `/chat/query` 统一的问答入口

---

## 🧪 测试验证

### 测试 1：查询模型列表

```bash
curl -X GET http://localhost:8088/system/aimodel/ \
  -H "Authorization: Bearer <token>"
```

### 测试 2：添加模型

```bash
curl -X POST http://localhost:8088/system/aimodel/ \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "GPT-4",
    "base_model": "gpt-4",
    "supplier": 1,
    "api_domain": "https://api.openai.com/v1",
    "api_key": "sk-xxx"
  }'
```

### 测试 3：通用问答

```bash
curl -X POST http://localhost:8088/chat/query \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "你好，请介绍一下你自己",
    "qa_type": "COMMON_QA",
    "chat_id": "test-001",
    "uuid": "uuid-001"
  }'
```

---

## 📚 源码对照汇总表

| 功能模块 | 参考文件 | 行号 |
|----------|----------|------|
| AI 模型服务 | [services/aimodel_service.py](file:///d:/PycharmProjects/Aix-DB/services/aimodel_service.py) | 1-100 |
| AI 模型 API | [controllers/aimodel_api.py](file:///d:/PycharmProjects/Aix-DB/controllers/aimodel_api.py) | 1-80 |
| LLM 服务 | [services/llm_service.py](file:///d:/PycharmProjects/Aix-DB/services/llm_service.py) | 1-100 |
| 对话 API | [controllers/db_chat_api.py](file:///d:/PycharmProjects/Aix-DB/controllers/db_chat_api.py) | - |

---

## 🚀 下一步

完成 Phase 5 后，你将进入 **Phase 6：Text2SQL 核心引擎（核心重点）**。

这是项目最核心的阶段，包含：
- 数据源管理
- 表结构检索
- SQL 生成
- 权限过滤
- 图表生成

---

**✅ Phase 5 开发指南完成！**
