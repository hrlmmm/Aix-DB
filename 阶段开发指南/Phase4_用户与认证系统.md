# Phase 4：用户与认证系统

> 实现完整的用户注册、登录与权限管理功能

---

## 📌 阶段目标

本阶段的目标是实现完整的用户认证和权限管理功能。具体需要完成：

1. **用户登录 API** - 用户名密码验证
2. **JWT Token 生成** - 登录成功返回 Token
3. **用户信息管理** - 获取、修改用户信息
4. **问答记录管理** - 存储和查询用户的问答历史
5. **Schema 定义** - 请求/响应数据结构

---

## 🧠 为什么要先实现用户系统？

**用户系统是业务系统的基础**：

1. **安全第一** - 保护数据不被未授权访问
2. **责任追踪** - 谁做了什么，一目了然
3. **个性化服务** - 不同用户看到不同的数据
4. **权限控制** - 管理员和普通用户权限不同

---

## 🛠️ 详细实操步骤

### 第一步：创建 Pydantic Schema 定义

**目的**：定义 API 的请求和响应数据结构

**为什么要用 Pydantic？**
- 自动验证数据类型
- 生成 Swagger 文档
- IDE 自动补全

**操作步骤**：

1. 在 `model/schemas.py` 中添加用户相关模型：

```python
# ==================== 用户服务相关模型 ====================

class LoginRequest(BaseModel):
    """登录请求"""
    username: str = Field(description="用户名")
    password: str = Field(description="密码")


class LoginResponse(BaseResponse):
    """登录响应"""
    data: Dict[str, str] = Field(description="登录结果，包含token")


class QueryUserRecordRequest(PaginationParams):
    """查询用户聊天记录请求"""
    search_text: Optional[str] = Field(None, description="搜索关键词，可选")
    chat_id: Optional[str] = Field(None, description="聊天ID，可选")


class QueryUserRecordResponse(BaseResponse):
    """查询用户聊天记录响应"""
    data: PaginatedResponse[Dict[str, Any]] = Field(description="聊天记录列表和总数")


class ConversationHistoryListItem(BaseModel):
    """对话历史列表项（简化版）"""
    uuid: str = Field(description="唯一ID")
    question: str = Field(description="用户问题")
    chat_id: str = Field(description="对话ID")
    qa_type: str = Field(description="问答类型")
    datasource_id: Optional[int] = Field(None, description="数据源ID")
    datasource_name: Optional[str] = Field(None, description="数据源名称")


class QueryUserRecordListRequest(PaginationParams):
    """查询用户对话历史列表请求（简化版）"""
    search_text: Optional[str] = Field(None, description="搜索关键词，可选")


class QueryUserRecordListResponse(BaseResponse):
    """查询用户对话历史列表响应（简化版）"""
    data: PaginatedResponse[ConversationHistoryListItem] = Field(
        description="对话历史列表和总数"
    )


class DeleteUserRecordRequest(BaseModel):
    """删除用户聊天记录请求"""
    record_ids: List[str] = Field(description="要删除的记录ID列表")


class DeleteUserRecordResponse(BaseResponse):
    """删除用户聊天记录响应"""
    data: Dict[str, Any] = Field(description="删除结果")


class DifyFeedbackRequest(BaseModel):
    """Dify反馈请求"""
    task_id: str = Field(description="任务ID")
    message_id: str = Field(description="消息ID")
    rating: Optional[int] = Field(None, description="评分")


class DifyFeedbackResponse(BaseResponse):
    """Dify反馈响应"""
    data: Dict[str, Any] = Field(description="反馈结果")
```

**源码对照**：
- 完整实现：[model/schemas.py](file:///d:/PycharmProjects/Aix-DB/model/schemas.py)（第 310-380 行）

---

### 第二步：创建用户服务层

**目的**：实现用户认证和业务逻辑

**操作步骤**：

创建 `services/user_service.py`：

```python
import json
import logging
import os
import traceback
from datetime import datetime, timedelta
from typing import List, Any

import bcrypt
import jwt
from sqlalchemy import text
from sqlalchemy.orm import Session

from common.exception import MyException
from constants.code_enum import SysCodeEnum, IntentEnum
from model.db_connection_pool import get_db_pool
from model.db_models import TUserQaRecord, TUser
from model.serializers import model_to_dict
from model.schemas import PaginatedResponse

logger = logging.getLogger(__name__)

# 固定盐值，确保相同的密码生成相同的哈希值
PASSWORD_SALT = b'$2b$12$rmnFss1KlnSgcRKCv/Q8e.'

pool = get_db_pool()


def execute_sql_dict(sql: str, params: tuple = None) -> List[dict]:
    """执行 SQL 查询并返回字典列表"""
    with pool.get_session() as session:
        if params:
            param_dict = {f"param_{i}": val for i, val in enumerate(params)}
            sql_with_params = sql
            for i in range(len(params)):
                sql_with_params = sql_with_params.replace("%s", f":param_{i}", 1)
            result = session.execute(text(sql_with_params), param_dict)
        else:
            result = session.execute(text(sql))
        rows = result.fetchall()
        columns = result.keys()

        result_list = []
        for row in rows:
            row_dict = {}
            for i, col in enumerate(columns):
                value = row[i]
                if isinstance(value, datetime):
                    value = value.strftime("%Y-%m-%d %H:%M:%S")
                row_dict[col] = value
            result_list.append(row_dict)
        return result_list


def execute_sql_update(sql: str, params: tuple = None):
    """执行 SQL 更新/插入/删除操作"""
    with pool.get_session() as session:
        if params:
            param_dict = {f"param_{i}": val for i, val in enumerate(params)}
            sql_with_params = sql
            for i in range(len(params)):
                sql_with_params = sql_with_params.replace("%s", f":param_{i}", 1)
            result = session.execute(text(sql_with_params), param_dict)
        else:
            result = session.execute(text(sql))
        session.commit()
        return result.rowcount


async def authenticate_user(username, password):
    """
    验证用户凭据并返回用户信息或 None
    
    支持三种密码验证方式：
    1. 固定盐值 bcrypt 验证
    2. 标准 bcrypt 验证（随机盐值）
    3. 明文密码验证（兼容性）
    """
    with pool.get_session() as session:
        user = session.query(TUser).filter(TUser.userName == username).first()
        if user and user.password:
            # 1. 优先尝试使用固定盐值验证
            try:
                if bcrypt.hashpw(password.encode('utf-8'), PASSWORD_SALT).decode('utf-8') == user.password:
                    return model_to_dict(user)
            except Exception:
                pass

            # 2. 兼容性验证：标准bcrypt验证
            try:
                if bcrypt.checkpw(password.encode('utf-8'), user.password.encode('utf-8')):
                    return model_to_dict(user)
            except ValueError:
                pass

            # 3. 兼容性验证：明文密码
            if user.password == password:
                return model_to_dict(user)
        return False


async def generate_jwt_token(user_id, username, role="user"):
    """
    生成 JWT token
    
    Args:
        user_id: 用户ID
        username: 用户名
        role: 用户角色
        
    Returns:
        JWT token 字符串
    """
    payload = {
        "id": str(user_id),
        "username": username,
        "role": role,
        "exp": datetime.utcnow() + timedelta(hours=24),
    }
    token = jwt.encode(
        payload, 
        os.getenv("JWT_SECRET_KEY", "550e8400-e29b-41d4-a716-446655440000"), 
        algorithm="HS256"
    )
    return token


async def decode_jwt_token(token):
    """
    解析 JWT token 并返回 payload
    """
    try:
        payload = jwt.decode(
            token, 
            key=os.getenv("JWT_SECRET_KEY", "550e8400-e29b-41d4-a716-446655440000"), 
            algorithms=["HS256"]
        )
        if "exp" in payload and datetime.utcfromtimestamp(payload["exp"]) < datetime.utcnow():
            raise jwt.ExpiredSignatureError("Token has expired")
        return payload
    except jwt.ExpiredSignatureError as e:
        return None, 401, str(e)
    except jwt.InvalidTokenError as e:
        return None, 400, str(e)
    except Exception as e:
        return None, 500, str(e)


async def get_user_info(request) -> dict:
    """获取登录用户信息"""
    token = request.headers.get("Authorization")

    if not token:
        logging.error("Authorization header is missing")
        raise MyException(SysCodeEnum.c_401)

    if not token.startswith("Bearer "):
        logging.error("Invalid Authorization header format")
        raise MyException(SysCodeEnum.c_400)

    token = token.split(" ")[1].strip()

    if not token:
        logging.error("Token is empty or whitespace")
        raise MyException(SysCodeEnum.c_400)

    try:
        user_info = await decode_jwt_token(token)
    except Exception as e:
        logging.error(f"Failed to decode JWT token: {e}")
        raise MyException(SysCodeEnum.c_401)

    return user_info
```

**源码对照**：
- 完整实现：[services/user_service.py](file:///d:/PycharmProjects/Aix-DB/services/user_service.py)（第 1-180 行）

---

### 第三步：创建用户 API 控制器

**目的**：实现 HTTP 接口

**操作步骤**：

创建 `controllers/user_rest_api.py`：

```python
from sanic import Blueprint, Request
from sanic_ext import openapi

from common.exception import MyException
from common.res_decorator import async_json_resp
from common.token_decorator import check_token
from constants.code_enum import SysCodeEnum
from common.param_parser import parse_params
from services.user_service import (
    authenticate_user,
    generate_jwt_token,
    query_user_record,
    query_user_record_list,
    get_user_info,
    delete_user_record,
    send_dify_feedback,
    query_user_list,
    add_user,
    update_user,
    delete_user,
    get_record_sql,
)
from model.schemas import (
    LoginRequest,
    LoginResponse,
    QueryUserRecordRequest,
    QueryUserRecordResponse,
    QueryUserRecordListRequest,
    QueryUserRecordListResponse,
    DeleteUserRecordRequest,
    DeleteUserRecordResponse,
    DifyFeedbackRequest,
    DifyFeedbackResponse,
    QueryUserListRequest,
    UserListResponse,
    AddUserRequest,
    UpdateUserRequest,
    DeleteUserRequest,
    GetRecordSqlRequest,
    GetRecordSqlResponse,
    get_schema,
)

bp = Blueprint("userService", url_prefix="/user")


@bp.post("/login")
@openapi.summary("用户登录")
@openapi.description("用户登录接口，验证用户名和密码，返回JWT token")
@openapi.tag("用户服务")
@openapi.body(
    {
        "application/json": {
            "schema": get_schema(LoginRequest),
        }
    },
    description="登录请求体",
    required=True,
)
@openapi.response(
    200,
    {
        "application/json": {
            "schema": get_schema(LoginResponse),
        }
    },
    description="登录成功，返回token",
)
@openapi.response(401, description="登录失败，用户名或密码错误")
@async_json_resp
@parse_params
async def login(request: Request, body: LoginRequest):
    """
    用户登录
    
    流程：
    1. 接收用户名和密码
    2. 调用服务层验证用户
    3. 验证通过后生成 JWT token
    4. 返回 token 给客户端
    """
    username = body.username
    password = body.password

    # 调用用户服务进行验证
    user = await authenticate_user(username, password)
    if user:
        # 验证通过，生成 JWT token
        role = user.get("role") or "user"
        token = await generate_jwt_token(user["id"], user["userName"], role)
        return {"token": token}
    else:
        # 验证失败，返回错误
        raise MyException(SysCodeEnum.c_401, "用户名或密码错误")


@bp.post("/query_user_record")
@openapi.summary("查询用户聊天记录")
@openapi.description("分页查询当前用户的聊天记录，支持按关键词和聊天ID筛选")
@openapi.tag("用户服务")
@openapi.body(
    {
        "application/json": {
            "schema": get_schema(QueryUserRecordRequest),
        }
    },
    description="查询参数",
    required=True,
)
@openapi.response(
    200,
    {
        "application/json": {
            "schema": get_schema(QueryUserRecordResponse),
        }
    },
    description="查询成功",
)
@check_token
@async_json_resp
@parse_params
async def query_user_qa_record(request: Request, body: QueryUserRecordRequest):
    """
    查询用户聊天记录
    """
    page = body.page
    limit = body.size
    search_text = body.search_text
    chat_id = body.chat_id
    user_info = await get_user_info(request)
    return await query_user_record(user_info["id"], page, limit, search_text, chat_id)


@bp.post("/query_user_record_list")
@openapi.summary("查询用户对话历史列表")
@openapi.description("分页查询当前用户的对话历史列表，只返回必要字段")
@openapi.tag("用户服务")
@check_token
@async_json_resp
@parse_params
async def query_user_record_list_handler(request: Request, body: QueryUserRecordListRequest):
    """查询用户对话历史列表"""
    page = body.page
    limit = body.size
    search_text = body.search_text
    user_info = await get_user_info(request)
    return await query_user_record_list(user_info["id"], page, limit, search_text)


@bp.post("/delete_user_record")
@openapi.summary("删除用户聊天记录")
@openapi.tag("用户服务")
@check_token
@async_json_resp
@parse_params
async def delete_user_record_handler(request: Request, body: DeleteUserRecordRequest):
    """删除用户聊天记录"""
    user_info = await get_user_info(request)
    return await delete_user_record(user_info["id"], body.record_ids)


@bp.get("/info")
@openapi.summary("获取当前用户信息")
@openapi.tag("用户服务")
@check_token
@async_json_resp
async def get_user_info_handler(request: Request):
    """获取当前用户信息"""
    user_info = await get_user_info(request)
    return {"data": user_info}
```

**源码对照**：
- 完整实现：[controllers/user_rest_api.py](file:///d:/PycharmProjects/Aix-DB/controllers/user_rest_api.py)

---

### 第四步：补充用户服务中的查询方法

**目的**：完善用户服务的 CRUD 功能

**操作步骤**：

在 `services/user_service.py` 中添加更多方法：

```python
async def query_user_record(user_id: int, page: int, limit: int, search_text: str = None, chat_id: str = None):
    """
    分页查询用户问答记录
    
    Args:
        user_id: 用户ID
        page: 页码
        limit: 每页数量
        search_text: 搜索关键词
        chat_id: 聊天ID
        
    Returns:
        分页结果
    """
    offset = (page - 1) * limit
    
    # 构建查询条件
    where_clause = f"WHERE user_id={user_id}"
    if search_text:
        where_clause += f" AND question LIKE '%{search_text}%'"
    if chat_id:
        where_clause += f" AND chat_id='{chat_id}'"
    
    # 查询总数
    count_sql = f"SELECT COUNT(*) as total FROM t_user_qa_record {where_clause}"
    count_result = execute_sql_dict(count_sql)
    total = count_result[0]["total"] if count_result else 0
    
    # 查询列表
    sql = f"""
        SELECT id, uuid, question, to2_answer, to4_answer, qa_type, 
               datasource_id, chat_id, create_time
        FROM t_user_qa_record 
        {where_clause}
        ORDER BY create_time DESC
        LIMIT {limit} OFFSET {offset}
    """
    records = execute_sql_dict(sql)
    
    return {
        "records": records,
        "total_count": total,
        "current_page": page,
        "total_pages": (total + limit - 1) // limit
    }


async def query_user_record_list(user_id: int, page: int, limit: int, search_text: str = None):
    """
    查询用户对话历史列表（简化版，用于登录后渲染）
    """
    offset = (page - 1) * limit
    
    where_clause = f"WHERE user_id={user_id}"
    if search_text:
        where_clause += f" AND question LIKE '%{search_text}%'"
    
    # 查询总数
    count_sql = f"SELECT COUNT(DISTINCT chat_id) as total FROM t_user_qa_record {where_clause}"
    count_result = execute_sql_dict(count_sql)
    total = count_result[0]["total"] if count_result else 0
    
    # 查询列表（去重）
    sql = f"""
        SELECT DISTINCT ON (chat_id) 
               uuid, question, chat_id, qa_type, datasource_id, create_time
        FROM t_user_qa_record 
        {where_clause}
        ORDER BY chat_id, create_time DESC
        LIMIT {limit} OFFSET {offset}
    """
    records = execute_sql_dict(sql)
    
    return {
        "records": records,
        "total_count": total,
        "current_page": page,
        "total_pages": (total + limit - 1) // limit
    }


async def delete_user_record(user_id: int, record_ids: List[str]):
    """
    删除用户问答记录
    """
    if not record_ids:
        return {"deleted": 0}
    
    ids_str = ",".join([f"'{rid}'" for rid in record_ids])
    sql = f"DELETE FROM t_user_qa_record WHERE user_id={user_id} AND uuid IN ({ids_str})"
    deleted = execute_sql_update(sql)
    
    return {"deleted": deleted}
```

---

### 第五步：在服务入口注册 Blueprint

**目的**：将用户 API 注册到 Sanic 应用

**操作步骤**：

修改 `serv.py`，添加 Blueprint 注册：

```python
# 在导入部分添加
from controllers.user_rest_api import bp as user_bp

# 在应用创建后注册
app = Sanic("Aix-DB", configure_logging=False)

# 注册 Blueprint
app.blueprint(user_bp)
```

---

## ✅ 阶段验收标准

完成本阶段后，你应该能够：

1. ✅ POST `/user/login` 接口正常工作
2. ✅ 用户登录成功返回 JWT Token
3. ✅ 访问受保护接口需要携带 Token
4. ✅ 可以查询和删除问答记录
5. ✅ Swagger 文档正常显示

---

## 🧪 测试验证

### 测试 1：用户登录

```bash
curl -X POST http://localhost:8088/user/login \
  -H "Content-Type: application/json" \
  -d '{"username": "admin", "password": "admin123"}'
```

**预期响应**：
```json
{
  "code": 200,
  "message": "success",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

### 测试 2：查询用户信息（需要 Token）

```bash
curl -X GET http://localhost:8088/user/info \
  -H "Authorization: Bearer <your_token>"
```

### 测试 3：查询问答记录

```bash
curl -X POST http://localhost:8088/user/query_user_record \
  -H "Authorization: Bearer <your_token>" \
  -H "Content-Type: application/json" \
  -d '{"page": 1, "size": 20}'
```

---

## 📚 源码对照汇总表

| 功能模块 | 参考文件 | 行号 |
|----------|----------|------|
| Schema 定义 | [model/schemas.py](file:///d:/PycharmProjects/Aix-DB/model/schemas.py) | 310-380 |
| 用户服务 | [services/user_service.py](file:///d:/PycharmProjects/Aix-DB/services/user_service.py) | 1-180 |
| 用户 API | [controllers/user_rest_api.py](file:///d:/PycharmProjects/Aix-DB/controllers/user_rest_api.py) | 1-150 |
| ORM 模型 | [model/db_models.py](file:///d:/PycharmProjects/Aix-DB/model/db_models.py) | 24-35 |

---

## ⚠️ 常见问题

### Q1: 登录报错 "用户名或密码错误"
**解决**：检查数据库中是否有该用户，默认管理员账号 admin/admin123

### Q2: Token 验证失败
**解决**：检查 JWT_SECRET_KEY 环境变量是否一致

---

## 🚀 下一步

完成 Phase 4 后，你将进入 **Phase 5：AI 模型与 LLM 集成层**。

在下一阶段，我们将：
- AI 模型配置管理
- Embedding 模型管理
- 统一的 LLM 调用封装
- 智能对话服务

---

**✅ Phase 4 开发指南完成！**
