# Phase 6：Text2SQL 核心引擎（核心重点 ⭐）

> 实现自然语言转 SQL 的智能分析系统

---

## 📌 阶段目标

本阶段是整个项目的核心，实现自然语言转 SQL 的智能分析系统。具体需要完成：

1. **数据源管理** - 数据库连接配置与管理
2. **Agent 状态定义** - 定义 LangGraph 的状态结构
3. **工作流图构建** - 使用 LangGraph 编排处理流程
4. **数据源选择** - 根据上下文选择数据源
5. **表结构检索** - 获取数据库表结构信息
6. **SQL 生成** - 基于 LLM 生成 SQL 语句
7. **权限过滤** - 行级/列级权限控制
8. **SQL 执行** - 执行生成的 SQL
9. **结果总结** - LLM 对结果进行解读
10. **图表生成** - 自动生成可视化图表

---

## 🧠 为什么这是核心？

**Text2SQL 是 ChatBI 的心脏**：

1. **端到端流程** - 从用户问题到 SQL 再到结果
2. **LangGraph 编排** - 现代化的 Agent 工作流
3. **多阶段处理** - 每阶段专注一件事
4. **可扩展性** - 容易添加新节点

---

# 第一部分：数据源管理

## 🛠️ 数据源管理详细实操步骤

### 第一步：理解数据源模型

**目的**：了解数据源需要存储哪些配置

**操作步骤**：

在 `model/datasource_models.py` 中定义数据源相关模型：

```python
from sqlalchemy import Column, Integer, String, Boolean, JSON, DateTime
from sqlalchemy.ext.declarative import declarative_base

Base = declarative_base()


class Datasource(Base):
    """数据源配置表"""
    __tablename__ = "t_datasource"
    
    id = Column(Integer, primary_key=True)
    name = Column(String(255), nullable=False)  # 数据源名称
    type = Column(Integer, nullable=False)  # 数据库类型 (1:MySQL, 2:PostgreSQL, 3:ClickHouse, etc.)
    host = Column(String(255))  # 主机地址
    port = Column(Integer)  # 端口
    database = Column(String(255))  # 数据库名
    username = Column(String(255))  # 用户名
    password = Column(String(255))  # 密码（建议加密存储）
    configuration = Column(JSON)  # 额外配置（如 SSL、连接池等）
    description = Column(String(500))  # 描述
    status = Column(Integer, default=1)  # 状态：1启用，0禁用
    create_time = Column(Integer)  # 创建时间戳


class DatasourceTable(Base):
    """数据源表结构表"""
    __tablename__ = "t_datasource_table"
    
    id = Column(Integer, primary_key=True)
    datasource_id = Column(Integer, nullable=False)  # 关联数据源
    table_name = Column(String(255), nullable=False)  # 表名
    table_comment = Column(String(500))  # 表注释
    table_type = Column(String(50))  # 表类型
    row_count = Column(Integer)  # 行数
    create_time = Column(Integer)


class DatasourceField(Base):
    """数据源字段表"""
    __tablename__ = "t_datasource_field"
    
    id = Column(Integer, primary_key=True)
    table_id = Column(Integer, nullable=False)  # 关联表
    field_name = Column(String(255), nullable=False)  # 字段名
    field_type = Column(String(50))  # 字段类型
    field_comment = Column(String(500))  # 字段注释
    is_primary = Column(Boolean, default=False)  # 是否主键
    is_nullable = Column(Boolean, default=True)  # 是否可空


class DatasourceAuth(Base):
    """数据源授权表"""
    __tablename__ = "t_datasource_auth"
    
    id = Column(Integer, primary_key=True)
    datasource_id = Column(Integer, nullable=False)  # 数据源ID
    user_id = Column(Integer, nullable=False)  # 用户ID
    enable = Column(Boolean, default=True)  # 是否启用
    create_time = Column(Integer)
```

**源码对照**：
- 完整实现：[model/datasource_models.py](file:///d:/PycharmProjects/Aix-DB/model/datasource_models.py)

---

### 第二步：创建数据源服务层

**目的**：实现数据源的增删改查、连接测试

**操作步骤**：

创建 `services/datasource_service.py`：

```python
import json
import logging
from typing import List, Dict, Optional

from sqlalchemy import text

from common.exception import MyException
from constants.code_enum import SysCodeEnum
from model.db_connection_pool import get_db_pool
from model.datasource_models import Datasource, DatasourceTable, DatasourceField, DatasourceAuth
from model.serializers import model_to_dict

logger = logging.getLogger(__name__)
pool = get_db_pool()


async def query_datasource_list(user_id: int = None) -> List[dict]:
    """
    查询数据源列表
    
    Args:
        user_id: 用户ID（可选，用于过滤用户授权的数据源）
        
    Returns:
        数据源列表
    """
    with pool.get_session() as session:
        query = session.query(Datasource)
        
        if user_id:
            from common.permission_util import is_admin
            if not is_admin(user_id):
                # 非管理员只能看授权的数据源
                auth_ds_ids = session.query(DatasourceAuth.datasource_id).filter(
                    DatasourceAuth.user_id == user_id,
                    DatasourceAuth.enable == True
                ).all()
                ds_ids = [a[0] for a in auth_ds_ids]
                if ds_ids:
                    query = query.filter(Datasource.id.in_(ds_ids))
                else:
                    return []
        
        datasources = query.filter(Datasource.status == 1).all()
        return [model_to_dict(ds) for ds in datasources]


async def add_datasource(data: dict, user_id: int) -> int:
    """
    添加数据源
    
    Args:
        data: 数据源配置
        user_id: 创建者ID
        
    Returns:
        新数据源ID
    """
    with pool.get_session() as session:
        # 加密密码（实际使用中应加密存储）
        ds = Datasource(
            name=data["name"],
            type=data["type"],
            host=data.get("host"),
            port=data.get("port"),
            database=data.get("database"),
            username=data.get("username"),
            password=data.get("password"),
            configuration=json.dumps(data.get("configuration", {})) if data.get("configuration") else None,
            description=data.get("description"),
            status=1,
            create_time=int(datetime.now().timestamp())
        )
        session.add(ds)
        session.commit()
        return ds.id


async def update_datasource(ds_id: int, data: dict) -> bool:
    """
    更新数据源
    """
    with pool.get_session() as session:
        ds = session.query(Datasource).filter(Datasource.id == ds_id).first()
        if not ds:
            raise MyException(SysCodeEnum.DATA_NOT_FOUND, "数据源不存在")
        
        if "name" in data:
            ds.name = data["name"]
        if "host" in data:
            ds.host = data["host"]
        if "port" in data:
            ds.port = data["port"]
        if "database" in data:
            ds.database = data["database"]
        if "username" in data:
            ds.username = data["username"]
        if "password" in data:
            ds.password = data["password"]
        
        session.commit()
        return True


async def delete_datasource(ds_id: int) -> bool:
    """删除数据源"""
    with pool.get_session() as session:
        ds = session.query(Datasource).filter(Datasource.id == ds_id).first()
        if ds:
            ds.status = 0  # 软删除
            session.commit()
        return True


async def check_datasource_connection(data: dict) -> dict:
    """
    测试数据源连接
    
    Args:
        data: 数据源配置
        
    Returns:
        连接结果
    """
    ds_type = data.get("type")
    host = data.get("host")
    port = data.get("port")
    database = data.get("database")
    username = data.get("username")
    password = data.get("password")
    
    try:
        if ds_type == 1:  # MySQL
            import pymysql
            conn = pymysql.connect(
                host=host,
                port=port,
                user=username,
                password=password,
                database=database,
                connect_timeout=5
            )
            conn.close()
            return {"success": True, "message": "连接成功"}
            
        elif ds_type == 2:  # PostgreSQL
            import psycopg2
            conn = psycopg2.connect(
                host=host,
                port=port,
                user=username,
                password=password,
                dbname=database
            )
            conn.close()
            return {"success": True, "message": "连接成功"}
        
        # 其他数据库类型...
        else:
            return {"success": False, "message": "不支持的数据库类型"}
            
    except Exception as e:
        logger.error(f"数据库连接测试失败: {e}")
        return {"success": False, "message": f"连接失败: {str(e)}"}


async def sync_table_schema(ds_id: int) -> bool:
    """
    同步数据源表结构
    
    从数据源查询表结构并存储到数据库
    """
    with pool.get_session() as session:
        ds = session.query(Datasource).filter(Datasource.id == ds_id).first()
        if not ds:
            raise MyException(SysCodeEnum.DATA_NOT_FOUND, "数据源不存在")
        
        # 根据数据库类型获取连接
        # 这里简化处理，实际需要根据 ds.type 选择不同的连接方式
        
        # 1. 获取表列表
        tables_sql = text("""
            SELECT table_name, table_comment 
            FROM information_schema.tables 
            WHERE table_schema = :database
        """)
        
        # 2. 获取字段列表
        fields_sql = text("""
            SELECT 
                c.column_name,
                c.data_type,
                c.column_comment,
                c.is_nullable,
                CASE WHEN pk.column_name IS NOT NULL THEN TRUE ELSE FALSE END as is_primary
            FROM information_schema.columns c
            LEFT JOIN (
                SELECT ku.column_name
                FROM information_schema.table_constraints tc
                JOIN information_schema.key_column_usage ku ON tc.constraint_name = ku.constraint_name
                WHERE tc.table_schema = :database AND tc.constraint_type = 'PRIMARY KEY'
            ) pk ON c.column_name = pk.column_name
            WHERE c.table_schema = :database AND c.table_name = :table
        """)
        
        # 存储表结构...
        return True
```

**源码对照**：
- 完整实现：[services/datasource_service.py](file:///d:/PycharmProjects/Aix-DB/services/datasource_service.py)

---

### 第三步：创建数据源 API 控制器

**目的**：提供数据源的 HTTP 接口

创建 `controllers/datasource_api.py`：

```python
from sanic import Blueprint, Request
from sanic_ext import openapi

from common.res_decorator import async_json_resp
from common.token_decorator import check_token
from common.param_parser import parse_params
from services.datasource_service import (
    query_datasource_list,
    add_datasource,
    update_datasource,
    delete_datasource,
    check_datasource_connection,
    sync_table_schema,
)

bp = Blueprint("datasource", url_prefix="/datasource")


@bp.get("/list")
@openapi.summary("查询数据源列表")
@openapi.tag("数据源管理")
@check_token
@async_json_resp
async def list_datasources(request: Request):
    """查询数据源列表"""
    user_id = request.json.get("user_id") if request.json else None
    return await query_datasource_list(user_id)


@bp.post("/add")
@openapi.summary("添加数据源")
@openapi.tag("数据源管理")
@check_token
@async_json_resp
async def create_datasource(request: Request):
    """添加数据源"""
    data = request.json
    return await add_datasource(data, request.ctx.user_id)


@bp.post("/update")
@openapi.summary("更新数据源")
@openapi.tag("数据源管理")
@check_token
@async_json_resp
async def modify_datasource(request: Request):
    """更新数据源"""
    ds_id = request.json.get("id")
    data = request.json
    return await update_datasource(ds_id, data)


@bp.post("/delete/<ds_id:int>")
@openapi.summary("删除数据源")
@openapi.tag("数据源管理")
@check_token
@async_json_resp
async def remove_datasource(request: Request, ds_id: int):
    """删除数据源"""
    return await delete_datasource(ds_id)


@bp.post("/check")
@openapi.summary("测试数据源连接")
@openapi.tag("数据源管理")
@check_token
@async_json_resp
async def test_connection(request: Request):
    """测试数据源连接"""
    data = request.json
    return await check_datasource_connection(data)


@bp.post("/syncTables/<ds_id:int>")
@openapi.summary("同步表结构")
@openapi.tag("数据源管理")
@check_token
@async_json_resp
async def sync_tables(request: Request, ds_id: int):
    """同步数据源表结构"""
    return await sync_table_schema(ds_id)
```

**源码对照**：
- 完整实现：[controllers/datasource_api.py](file:///d:/PycharmProjects/Aix-DB/controllers/datasource_api.py)

---

### 第四步：创建权限管理服务

**目的**：实现数据源的用户授权

创建 `services/permission_service.py`：

```python
import logging
from typing import List, Dict

from model.db_connection_pool import get_db_pool
from model.datasource_models import DatasourceAuth
from model.serializers import model_to_dict

logger = logging.getLogger(__name__)
pool = get_db_pool()


async def query_datasource_permissions(datasource_id: int) -> List[dict]:
    """
    查询数据源的授权用户列表
    
    Args:
        datasource_id: 数据源ID
        
    Returns:
        授权用户列表
    """
    with pool.get_session() as session:
        auths = session.query(DatasourceAuth).filter(
            DatasourceAuth.datasource_id == datasource_id
        ).all()
        return [model_to_dict(auth) for auth in auths]


async def authorize_datasource(datasource_id: int, user_id: int, enabled: bool = True) -> bool:
    """
    授权用户访问数据源
    
    Args:
        datasource_id: 数据源ID
        user_id: 用户ID
        enabled: 是否启用
        
    Returns:
        是否成功
    """
    with pool.get_session() as session:
        # 检查是否已存在授权记录
        auth = session.query(DatasourceAuth).filter(
            DatasourceAuth.datasource_id == datasource_id,
            DatasourceAuth.user_id == user_id
        ).first()
        
        if auth:
            auth.enable = enabled
        else:
            auth = DatasourceAuth(
                datasource_id=datasource_id,
                user_id=user_id,
                enable=enabled,
                create_time=int(datetime.now().timestamp())
            )
            session.add(auth)
        
        session.commit()
        return True


async def revoke_datasource(datasource_id: int, user_id: int) -> bool:
    """
    撤销用户数据源访问权限
    """
    with pool.get_session() as session:
        auth = session.query(DatasourceAuth).filter(
            DatasourceAuth.datasource_id == datasource_id,
            DatasourceAuth.user_id == user_id
        ).first()
        
        if auth:
            auth.enable = False
            session.commit()
        
        return True
```

**源码对照**：
- 完整实现：[services/permission_service.py](file:///d:/PycharmProjects/Aix-DB/services/permission_service.py)

---

# 第二部分：Text2SQL Agent

## 🛠️ Text2SQL Agent 详细实操步骤

### 第五步：理解 Agent 状态定义

**目的**：定义整个工作流中传递的数据结构

创建 `agent/text2sql/state/agent_state.py`：

```python
from typing import Optional, Dict, List, Any
from pydantic import BaseModel
from typing_extensions import TypedDict


class ExecutionResult(BaseModel):
    """SQL 执行结果"""
    success: bool
    data: Optional[List[Dict[str, Any]]] = None
    error: Optional[str] = None


class AgentState(TypedDict):
    """
    LangGraph 状态定义
    
    整个工作流中，所有节点都操作这个状态
    """
    user_query: str
    db_info: Optional[Dict]
    table_relationship: Optional[List[Dict[str, Any]]]
    generated_sql: Optional[str]
    filtered_sql: Optional[str]
    execution_result: Optional[ExecutionResult]
    report_summary: Optional[str]
    chart_type: Optional[str]
    chart_config: Optional[Dict[str, Any]]
    render_data: Optional[Dict[str, Any]]
    recommended_questions: Optional[List[str]]
    attempts: int = 0
    correct_attempts: int = 0
    used_tables: Optional[List[str]]
    bm25_tokens: Optional[List[str]]
    datasource_id: Optional[int]
    user_id: Optional[int]
    error_message: Optional[str]
```

**源码对照**：
- 完整实现：[agent/text2sql/state/agent_state.py](file:///d:/PycharmProjects/Aix-DB/agent/text2sql/state/agent_state.py)

---

### 第六步：创建工作流图

创建 `agent/text2sql/analysis/graph.py`：

```python
import logging
from langgraph.graph import StateGraph, END
from langgraph.graph.state import CompiledStateGraph

from agent.text2sql.analysis.data_render_antv import data_render_ant
from agent.text2sql.analysis.llm_summarizer import summarize
from agent.text2sql.analysis.parallel_collector import parallel_collect_after_sql_executor
from agent.text2sql.analysis.early_recommender_helper import start_early_recommender
from agent.text2sql.analysis.unified_collector import unified_collect
from agent.text2sql.database.db_service import DatabaseService
from agent.text2sql.sql.generator import sql_generate
from agent.text2sql.permission.filter_injector import permission_filter_injector
from agent.text2sql.chart.generator import chart_generator
from agent.text2sql.datasource.selector import datasource_selector
from agent.text2sql.state.agent_state import AgentState

logger = logging.getLogger(__name__)


def should_continue_after_datasource_selector(state: AgentState) -> str:
    datasource_id = state.get("datasource_id")
    if not datasource_id:
        return "error_handler"
    return "schema_inspector"


def handle_datasource_error(state: AgentState) -> AgentState:
    if not state.get("error_message"):
        state["error_message"] = "当前没有可用的数据源，请先在数据源管理中配置。"
    return state


def create_graph(datasource_id: int = None) -> CompiledStateGraph:
    graph = StateGraph(AgentState)
    db_service = DatabaseService(datasource_id)

    graph.add_node("datasource_selector", datasource_selector)
    graph.add_node("error_handler", handle_datasource_error)
    graph.add_node("schema_inspector", db_service.get_table_schema)
    graph.add_node("early_recommender", start_early_recommender)
    graph.add_node("sql_generator", sql_generate)
    graph.add_node("permission_filter", permission_filter_injector)
    graph.add_node("sql_executor", db_service.execute_sql)
    graph.add_node("parallel_collector", parallel_collect_after_sql_executor)
    graph.add_node("unified_collector", unified_collect)

    graph.set_entry_point("datasource_selector")
    graph.add_conditional_edges(
        "datasource_selector",
        should_continue_after_datasource_selector,
        {
            "error_handler": "error_handler",
            "schema_inspector": "schema_inspector",
        },
    )
    graph.add_edge("error_handler", END)
    graph.add_edge("schema_inspector", "early_recommender")
    graph.add_edge("early_recommender", "sql_generator")
    graph.add_edge("sql_generator", "permission_filter")
    graph.add_edge("permission_filter", "sql_executor")
    graph.add_edge("sql_executor", "parallel_collector")
    graph.add_edge("parallel_collector", END)

    return graph.compile()
```

**源码对照**：
- 完整实现：[agent/text2sql/analysis/graph.py](file:///d:/PycharmProjects/Aix-DB/agent/text2sql/analysis/graph.py)

---

### 第七步：创建 Text2SQL Agent 主类

创建 `agent/text2sql/text2_sql_agent.py`：

```python
import asyncio
import json
import logging
import os
import uuid
from typing import Any, Dict

from langgraph.graph.state import CompiledStateGraph

from agent.text2sql.analysis.graph import create_graph
from agent.text2sql.state.agent_state import AgentState
from constants.code_enum import DataTypeEnum, IntentEnum
from services.user_service import add_user_record, decode_jwt_token

logger = logging.getLogger(__name__)

STEP_NAME_MAP = {
    "schema_inspector": "表结构检索...",
    "sql_generator": "SQL生成...",
    "permission_filter": "权限过滤...",
    "sql_executor": "SQL执行...",
    "chart_generator": "图表配置...",
    "summarize": "结果总结...",
    "datasource_selector": "数据源选择...",
    "error_handler": "错误处理",
}


class Text2SqlAgent:
    """
    文本语言转SQL代理
    """

    def __init__(self):
        self.running_tasks = {}
        self.ENABLE_TRACING = os.getenv("LANGFUSE_TRACING_ENABLED", "false").lower() == "true"

    async def run_agent(
        self,
        query: str,
        response=None,
        chat_id: str = None,
        uuid_str: str = None,
        user_token=None,
        datasource_id: int = None,
    ) -> None:
        try:
            user_dict = await decode_jwt_token(user_token)
            user_id = user_dict.get("id", 1)
            task_id = user_dict["id"]

            initial_state = AgentState(
                user_query=query,
                attempts=0,
                correct_attempts=0,
                datasource_id=datasource_id,
                user_id=user_id,
            )

            if datasource_id:
                from sqlalchemy import and_
                from common.permission_util import is_admin
                from model.datasource_models import DatasourceAuth
                from model.db_connection_pool import get_db_pool

                db_pool = get_db_pool()
                with db_pool.get_session() as session:
                    if not is_admin(user_id):
                        auth = session.query(DatasourceAuth).filter(
                            and_(
                                DatasourceAuth.datasource_id == datasource_id,
                                DatasourceAuth.user_id == user_id,
                                DatasourceAuth.enable == True,
                            )
                        ).first()

                        if not auth:
                            error_msg = "您没有访问该数据源的权限，请联系管理员授权。"
                            initial_state["error_message"] = error_msg
                            initial_state["datasource_id"] = None

            graph: CompiledStateGraph = create_graph(datasource_id)
            task_context = {"cancelled": False}
            self.running_tasks[task_id] = task_context

            config = {}
            if self.ENABLE_TRACING:
                from langfuse.langchain import CallbackHandler
                langfuse_handler = CallbackHandler()
                callbacks = [langfuse_handler]
                config = {"callbacks": callbacks, "metadata": {"langfuse_session_id": chat_id}}

            async for event in graph.astream(initial_state, config=config):
                # 处理流式输出
                for node_name, node_output in event.items():
                    step_name = STEP_NAME_MAP.get(node_name, node_name)
                    # 流式输出处理...
                    pass

        except Exception as e:
            logger.error(f"Text2SQL Agent 执行失败: {e}")
            # 错误处理...
```

**源码对照**：
- 完整实现：[agent/text2sql/text2_sql_agent.py](file:///d:/PycharmProjects/Aix-DB/agent/text2sql/text2_sql_agent.py)

---

### 第八步：数据库服务节点

创建 `agent/text2sql/database/db_service.py`：

```python
import json
import logging
from typing import Dict, Any

from sqlalchemy import text
from agent.text2sql.state.agent_state import AgentState
from model.db_connection_pool import get_db_pool

logger = logging.getLogger(__name__)


class DatabaseService:
    def __init__(self, datasource_id: int = None):
        self.datasource_id = datasource_id
    
    def get_table_schema(self, state: AgentState) -> AgentState:
        """获取数据库表结构"""
        datasource_id = state.get("datasource_id")
        
        if not datasource_id:
            state["error_message"] = "未指定数据源"
            return state
        
        db_pool = get_db_pool()
        
        try:
            with db_pool.get_session() as session:
                tables_sql = text("""
                    SELECT table_name, table_comment 
                    FROM information_schema.tables 
                    WHERE table_schema = database()
                """)
                
                db_info = state.get("db_info", {})
                db_info["tables"] = []
                state["db_info"] = db_info
                
        except Exception as e:
            logger.error(f"获取表结构失败: {e}")
            state["error_message"] = f"获取表结构失败: {str(e)}"
        
        return state
    
    def execute_sql(self, state: AgentState) -> AgentState:
        """执行 SQL"""
        sql = state.get("filtered_sql") or state.get("generated_sql")
        
        if not sql:
            state["error_message"] = "没有可执行的 SQL"
            return state
        
        db_pool = get_db_pool()
        
        try:
            with db_pool.get_session() as session:
                result = session.execute(text(sql))
                rows = result.fetchall()
                
                columns = result.keys()
                data = [dict(zip(columns, row)) for row in rows]
                
                state["execution_result"] = {
                    "success": True,
                    "data": data,
                }
                
        except Exception as e:
            logger.error(f"SQL 执行失败: {e}")
            state["execution_result"] = {
                "success": False,
                "error": str(e),
            }
        
        return state
```

**源码对照**：
- 完整实现：[agent/text2sql/database/db_service.py](file:///d:/PycharmProjects/Aix-DB/agent/text2sql/database/db_service.py)

---

### 第九步：SQL 生成节点

创建 `agent/text2sql/sql/generator.py`：

```python
import json
import logging
from typing import Dict

from agent.text2sql.state.agent_state import AgentState
from common.llm_util import get_llm

logger = logging.getLogger(__name__)


def sql_generate(state: AgentState) -> AgentState:
    """SQL 生成节点"""
    user_query = state.get("user_query")
    db_info = state.get("db_info", {})
    tables = db_info.get("tables", [])
    
    if not tables:
        state["error_message"] = "没有可用的表结构信息"
        return state
    
    prompt = f"""根据用户问题生成 SQL 查询。

用户问题: {user_query}

可用表结构:
{json.dumps(tables, ensure_ascii=False, indent=2)}

请生成 SQL 语句。只返回 SQL，不要其他解释。"""
    
    try:
        llm = get_llm(temperature=0.1)
        from langchain.schema import HumanMessage
        messages = [HumanMessage(content=prompt)]
        response = llm.invoke(messages)
        sql = response.content.strip()
        
        if sql.startswith("```"):
            sql = sql.split("\n", 1)[1]
        if sql.endswith("```"):
            sql = sql.rsplit("```", 1)[0]
        
        state["generated_sql"] = sql.strip()
        
    except Exception as e:
        logger.error(f"SQL 生成失败: {e}")
        state["error_message"] = f"SQL 生成失败: {str(e)}"
    
    return state
```

**源码对照**：
- 完整实现：[agent/text2sql/sql/generator.py](file:///d:/PycharmProjects/Aix-DB/agent/text2sql/sql/generator.py)

---

### 第十步：权限过滤节点

创建 `agent/text2sql/permission/filter_injector.py`：

```python
import logging
from typing import Dict

from agent.text2sql.state.agent_state import AgentState

logger = logging.getLogger(__name__)


def permission_filter_injector(state: AgentState) -> AgentState:
    """权限过滤节点"""
    generated_sql = state.get("generated_sql")
    user_id = state.get("user_id")
    
    if not generated_sql:
        state["error_message"] = "没有可过滤的 SQL"
        return state
    
    permission_where = f"user_id = {user_id}"
    
    if "WHERE" in generated_sql.upper():
        filtered_sql = generated_sql + f" AND {permission_where}"
    else:
        filtered_sql = generated_sql + f" WHERE {permission_where}"
    
    state["filtered_sql"] = filtered_sql
    logger.info(f"权限过滤后的 SQL: {filtered_sql}")
    
    return state
```

**源码对照**：
- 完整实现：[agent/text2sql/permission/filter_injector.py](file:///d:/PycharmProjects/Aix-DB/agent/text2sql/permission/filter_injector.py)

---

## ✅ 阶段验收标准

完成本阶段后，你应该能够：

1. ✅ 数据源管理 CRUD
2. ✅ 数据源连接测试
3. ✅ 表结构同步
4. ✅ 用户授权管理
5. ✅ Text2SQL Agent 执行
6. ✅ SQL 生成与执行
7. ✅ 权限过滤
8. ✅ 图表生成
9. ✅ 结果总结

---

## 📚 源码对照汇总表

| 功能模块 | 参考文件 | 行号 |
|----------|----------|------|
| 数据源模型 | [model/datasource_models.py](file:///d:/PycharmProjects/Aix-DB/model/datasource_models.py) | 11-60 |
| 数据源服务 | [services/datasource_service.py](file:///d:/PycharmProjects/Aix-DB/services/datasource_service.py) | - |
| 数据源 API | [controllers/datasource_api.py](file:///d:/PycharmProjects/Aix-DB/controllers/datasource_api.py) | 55+ |
| 权限服务 | [services/permission_service.py](file:///d:/PycharmProjects/Aix-DB/services/permission_service.py) | - |
| Agent 主类 | [agent/text2sql/text2_sql_agent.py](file:///d:/PycharmProjects/Aix-DB/agent/text2sql/text2_sql_agent.py) | 1-150 |
| 状态定义 | [agent/text2sql/state/agent_state.py](file:///d:/PycharmProjects/Aix-DB/agent/text2sql/state/agent_state.py) | 1-40 |
| 工作流图 | [agent/text2sql/analysis/graph.py](file:///d:/PycharmProjects/Aix-DB/agent/text2sql/analysis/graph.py) | 1-100 |
| 数据库服务 | [agent/text2sql/database/db_service.py](file:///d:/PycharmProjects/Aix-DB/agent/text2sql/database/db_service.py) | - |
| SQL 生成 | [agent/text2sql/sql/generator.py](file:///d:/PycharmProjects/Aix-DB/agent/text2sql/sql/generator.py) | - |
| 权限过滤 | [agent/text2sql/permission/filter_injector.py](file:///d:/PycharmProjects/Aix-DB/agent/text2sql/permission/filter_injector.py) | - |

---

## 🚀 下一步

完成 Phase 6 后，你将进入 **Phase 7：扩展功能与 MCP 多智能体**。

---

**✅ Phase 6 开发指南完成！**
