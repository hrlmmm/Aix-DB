# Phase 3：通用工具层与基础设施

> 构建可复用的公共工具模块

---

## 📌 阶段目标

本阶段的目标是构建可复用的通用工具模块，为上层业务提供基础能力。具体需要完成：

1. **异常处理封装** - 统一错误处理机制
2. **参数解析工具** - 自动解析请求参数
3. **JWT 认证与 Token 装饰器** - 接口安全认证
4. **通用响应封装** - 统一的 API 响应格式
5. **数据库工具** - MySQL、PostgreSQL 工具类
6. **文件处理工具** - MinIO 文件存储
7. **LLM 调用封装** - 统一的大模型调用接口

---

## 🧠 为什么要封装通用工具？

** DRY 原则（Don't Repeat Yourself）** 是软件工程的核心原则之一：

1. **避免重复代码** - 相同的逻辑写一次，处处可用
2. **统一规范** - 所有人都用相同的工具，代码风格一致
3. **便于维护** - 修一个 bug，所有地方都生效
4. **降低复杂度** - 业务代码只需要关注业务逻辑

---

## 🛠️ 详细实操步骤

### 第一步：创建常量定义

**目的**：定义系统中使用的枚举和常量

**为什么要用枚举？**
- 避免魔法字符串（Magic String）
- 有类型提示，IDE 能自动补全
- 修改时只需改一处

**操作步骤**：

1. 创建 `constants/__init__.py`：

**文件**：`constants/__init__.py`

```python
# constants 包的初始化文件，使 constants 成为一个可导入的 Python 包
# 枚举类按需导入，不在此处统一导出
```

**说明**：
- `__init__.py` 是 Python 包的标记文件，让 constants 目录成为一个可导入的包
- 枚举类按需从各自的模块导入，不在此处统一导出
- 例如：`from constants.code_enum import SysCodeEnum` 或 `from constants import code_enum`

**源码对照**：
- 完整实现：[constants/__init__.py](file:///d:/PycharmProjects/Aix-DB/constants/__init__.py)

2. 创建 `constants/code_enum.py`：

```python
from enum import Enum


class SysCodeEnum(Enum):
    """
    系统状态码定义
    
    每个枚举值是一个元组：(错误码, 中文消息, 英文消息)
    """
    c_200 = (200, "ok", "ok")
    c_401 = (401, "登录异常", "登录异常")
    c_400 = (401, "无效Token", "无效Token")
    c_9999 = (9999, "系统异常", "系统异常")

    # 业务相关状态码
    SUCCESS = (200, "成功", "操作成功")
    PARAM_ERROR = (400, "参数错误", "请求参数错误")
    DATA_NOT_FOUND = (404, "数据不存在", "请求的数据不存在")
    SYSTEM_ERROR = (500, "系统错误", "系统内部错误")


class IntentEnum(Enum):
    """
    意图分类枚举
    """
    DATABASE_QA = ("DATABASE_QA", "数据问答")
    FILEDATA_QA = ("FILEDATA_QA", "表格问答")
    COMMON_QA = ("COMMON_QA", "智能问答")
    REPORT_QA = ("REPORT_QA", "深度搜索")


class DataTypeEnum(Enum):
    """
    数据类型枚举
    """
    ANSWER = ("t02", "答案")
    LOCATION = ("t03", "溯源")
    BUS_DATA = ("t04", "业务数据")
    TASK_ID = ("t11", "任务ID")
    RECORD_ID = ("t12", "记录ID")
    STEP_PROGRESS = ("t14", "步骤进度信息")
    STREAM_END = ("t99", "流式推流结束")


class DiFyCodeEnum(Enum):
    """
    DiFy 返回数据流定义
    """
    MESSAGE = ("message", "答案")
    MESSAGE_END = ("message_end", "结束")
```

**源码对照**：
- 完整实现：[constants/code_enum.py](file:///d:/PycharmProjects/Aix-DB/constants/code_enum.py)

---

### 第二步：创建异常处理封装

**目的**：统一异常处理机制

**为什么要自定义异常？**
- 返回给前端的错误格式统一
- 包含错误码和错误信息
- 便于调试和日志记录

**操作步骤**：

创建 `common/exception.py`：

```python
from constants.code_enum import SysCodeEnum


class MyException(Exception):
    """
    自定义异常类，用于处理特定业务逻辑中的异常情况。

    继承自内置的 Exception 类，接收一个 SysCodeEnum 类型的参数，
    从中提取错误代码、错误消息和详细信息。
    """

    def __init__(self, ex_code: SysCodeEnum, message: str = ""):
        """
        初始化自定义异常实例。

        Args:
            ex_code (SysCodeEnum): 错误代码枚举值，包含错误代码、错误消息和详细信息。
            message (str, optional): 额外的错误详细信息，默认为空字符串。
        """
        self.code = ex_code.value[0]
        # 如果传入了 message，使用传入的；否则使用枚举中的默认消息
        self.message = message if message else ex_code.value[1]
        # 调用父类的初始化方法
        super().__init__(f"{ex_code.name}({self.code}): {self.message}")

    def __str__(self) -> str:
        """
        返回异常的字符串表示形式

        Returns:
            str: 异常的字符串表示
        """
        return f"MyException: code: {self.code}, message: {self.message}"

    def to_dict(self) -> dict:
        """
        将异常信息转换为字典格式，方便在 API 响应中返回。

        Returns:
            dict: 包含错误代码和错误消息的字典
        """
        return {"code": self.code, "message": self.message}
```

**使用示例**：

```python
from common.exception import MyException
from constants.code_enum import SysCodeEnum

# 抛出自定义异常
raise MyException(SysCodeEnum.DATA_NOT_FOUND, "用户不存在")
```

**源码对照**：
- 完整实现：[common/exception.py](file:///d:/PycharmProjects/Aix-DB/common/exception.py)

---

### 第三步：创建参数解析工具

**目的**：自动从请求中解析参数，减少重复代码

**为什么要用装饰器？**
- 每次写接口都要手动解析参数太麻烦
- 用装饰器自动解析，函数只关心业务逻辑
- 支持多种参数类型（Body、Query、Form）

**操作步骤**：

创建 `common/param_parser.py`：

```python
"""
参数解析中间件
用于在接口方法执行前自动提取和转换请求参数
"""
from functools import wraps
from typing import Any, Optional, get_type_hints, get_origin, get_args
from inspect import signature, Parameter

from pydantic import BaseModel, ValidationError
from sanic import Request

from common.exception import MyException
from constants.code_enum import SysCodeEnum


def parse_params(handler):
    """
    参数解析装饰器中间件
    
    自动根据函数签名提取和转换请求参数
    
    支持的参数类型：
    1. Pydantic BaseModel - 从请求体解析
    2. 基础类型（int, str, float, bool）- 从查询参数或表单解析
    3. Optional[类型] - 可选参数
    
    使用示例：
    @app.post("/api/user")
    @parse_params
    async def create_user(request: Request, user: UserModel, age: int):
        # user 会自动从 request.json 解析
        # age 会自动从 query/form 解析并转换为 int
        pass
    """
    @wraps(handler)
    async def wrapper(request: Request, *args, **kwargs):
        # 获取函数签名
        sig = signature(handler)
        type_hints = get_type_hints(handler)
        
        # 解析参数
        parsed_kwargs = {}
        
        for param_name, param in sig.parameters.items():
            # 跳过 request 参数
            if param_name == 'request':
                continue
            
            # 跳过已经传入的参数
            if param_name in kwargs:
                continue
            
            # 获取参数类型
            param_type = type_hints.get(param_name, str)
            
            # 通过类型判断是否为 Request 对象
            if param_type is Request or (isinstance(param_type, type) and issubclass(param_type, Request)):
                continue
            
            # 检查是否是 Optional 类型
            is_optional = get_origin(param_type) is type(Optional[int])
            if is_optional:
                actual_type = get_args(param_type)[0]
            else:
                actual_type = param_type
            
            # 获取默认值
            has_default = param.default != Parameter.empty
            default_value = param.default if has_default else None
            required = not has_default and not is_optional
            
            # 判断参数来源并解析
            if isinstance(actual_type, type) and issubclass(actual_type, BaseModel):
                # Pydantic 模型，从请求体解析
                parsed_kwargs[param_name] = _parse_body(request, actual_type, required)
            else:
                # 基础类型，从查询参数或表单解析
                parsed_kwargs[param_name] = _parse_query_or_form(
                    request, param_name, actual_type, default_value, required
                )
        
        # 合并解析的参数
        kwargs.update(parsed_kwargs)
        
        # 调用原函数
        return await handler(request, *args, **kwargs)
    
    return wrapper


def _parse_body(request: Request, model_class: type, required: bool):
    """从请求体解析 Pydantic 模型"""
    try:
        if request.json is None:
            if required:
                raise MyException(SysCodeEnum.PARAM_ERROR, "请求体不能为空")
            return None
        return model_class(**request.json)
    except ValidationError as e:
        raise MyException(SysCodeEnum.PARAM_ERROR, f"参数解析失败: {str(e)}")


def _parse_query_or_form(request: Request, param_name: str, param_type: type, default_value: Any, required: bool):
    """从查询参数或表单解析基础类型"""
    # 优先从 query 解析，其次从 form 解析
    value = request.args.get(param_name) or request.form.get(param_name)
    
    # 如果没有值，使用默认值
    if value is None:
        if required and default_value is None:
            raise MyException(SysCodeEnum.PARAM_ERROR, f"缺少必需参数: {param_name}")
        return default_value
    
    # 类型转换
    try:
        if param_type == int:
            return int(value)
        elif param_type == float:
            return float(value)
        elif param_type == bool:
            return value.lower() in ('true', '1', 'yes')
        else:
            return str(value)
    except (ValueError, TypeError):
        raise MyException(SysCodeEnum.PARAM_ERROR, f"参数 {param_name} 类型错误")
```

**源码对照**：
- 完整实现：[common/param_parser.py](file:///d:/PycharmProjects/Aix-DB/common/param_parser.py)

---

### 第四步：创建 JWT Token 认证装饰器

**目的**：保护 API 接口，只有登录用户才能访问

**为什么要用 Token？**
- 无状态，服务器不需要存储 session
- 适合分布式系统
- 移动端友好

**操作步骤**：

创建 `common/token_decorator.py`：

```python
import os
from datetime import datetime
from functools import wraps

import jwt
from sanic import response


def check_token(f):
    """
    JWT Token 校验装饰器
    
    使用方式：
    @app.get("/api/user/info")
    @check_token
    async def get_user_info(request):
        # 校验通过后，可以通过 request.ctx.user_payload 获取用户信息
        user_id = request.ctx.user_payload.get("user_id")
        return response.json({"user_id": user_id})
    """
    @wraps(f)
    async def wrapper(request, *args, **kwargs):
        # 从请求头获取 Token
        token = request.headers.get("Authorization")
        
        if not token:
            return response.json({"message": "无效Token", "code": 401}, status=401)
        
        try:
            # 去掉 Bearer 前缀（如果有的话）
            if token.startswith("Bearer "):
                token = token.split(" ")[1]

            # 从环境变量获取 JWT 密钥
            jwt_secret = os.getenv("JWT_SECRET_KEY", "550e8400-e29b-41d4-a716-446655440000")
            
            # 解码 JWT token
            payload = jwt.decode(token, key=jwt_secret, algorithms=["HS256"])
            
            # 检查 token 是否过期
            if "exp" in payload and datetime.utcfromtimestamp(payload["exp"]) < datetime.utcnow():
                return response.json({"message": "Token已过期", "code": 401}, status=401)

            # 将用户信息挂载到 request.ctx，方便后续使用
            request.ctx.user_payload = payload
            
        except jwt.ExpiredSignatureError as e:
            return response.json({"message": "Token已过期", "code": 401}, status=401)
        except Exception as e:
            return response.json({"message": "无效Token", "code": 401}, status=401)

        # 继续处理请求
        return await f(request, *args, **kwargs)

    return wrapper
```

**生成 Token 的方法**：

```python
import jwt
import os
from datetime import datetime, timedelta

def generate_jwt_token(user_id: int, username: str) -> str:
    """生成 JWT Token"""
    jwt_secret = os.getenv("JWT_SECRET_KEY", "550e8400-e29b-41d4-a716-446655440000")
    
    # 设置过期时间
    expire = datetime.utcnow() + timedelta(hours=24)
    
    payload = {
        "user_id": user_id,
        "username": username,
        "exp": expire
    }
    
    token = jwt.encode(payload, jwt_secret, algorithm="HS256")
    return token
```

**源码对照**：
- 完整实现：[common/token_decorator.py](file:///d:/PycharmProjects/Aix-DB/common/token_decorator.py)

---

### 第五步：创建通用响应封装

**目的**：统一的 API 响应格式

**统一响应格式的好处**：
- 前端好处理
- 方便统一做错误处理
- 便于日志记录和监控

**操作步骤**：

创建 `common/res_decorator.py`：

```python
import json
import logging
import traceback
from datetime import date, datetime
from decimal import Decimal
from functools import wraps

import numpy as np
from pydantic import BaseModel
from sanic import response

from common.exception import MyException
from constants.code_enum import SysCodeEnum


class CustomJSONEncoder(json.JSONEncoder):
    """
    自定义的 JSON 编码器，用于处理特殊类型
    
    支持：date, datetime, Decimal, bytes, numpy 数组, Pydantic 模型
    """

    def default(self, obj):
        if isinstance(obj, date):
            return obj.strftime("%Y-%m-%d")
        elif isinstance(obj, Decimal):
            return float(obj)
        elif isinstance(obj, datetime):
            return obj.strftime("%Y-%m-%d %H:%M:%S")
        elif isinstance(obj, bytes):
            try:
                return obj.decode('utf-8')
            except UnicodeDecodeError:
                try:
                    return obj.decode('latin-1')
                except:
                    return ""
        elif isinstance(obj, BaseModel):
            return obj.model_dump()
        elif isinstance(obj, (np.ndarray, np.generic)):
            # numpy 数组不返回给前端
            return None
        elif hasattr(obj, 'tolist'):
            return obj.tolist()
        return super().default(obj)


def async_json_resp(func):
    """
    异步 JSON 响应装饰器
    
    自动处理异常，返回统一的响应格式
    
    使用方式：
    @app.get("/api/user")
    @async_json_resp
    async def get_user(request):
        return {"data": {"id": 1, "name": "张三"}}
    """

    @wraps(func)
    async def http_res_wrapper(request, *args, **kwargs):
        try:
            # 调用原函数
            result = await func(request, *args, **kwargs)
            
            # 处理返回结果
            if result is None:
                return response.json({
                    "code": SysCodeEnum.SUCCESS.value[0],
                    "message": "success",
                    "data": None
                })
            
            # 如果是字典，直接返回
            if isinstance(result, dict):
                return response.json({
                    "code": result.get("code", SysCodeEnum.SUCCESS.value[0]),
                    "message": result.get("message", "success"),
                    "data": result.get("data")
                })
            
            # 其他类型直接返回
            return response.json(result)
            
        except MyException as e:
            # 处理自定义异常
            return response.json(e.to_dict(), status=400)
            
        except Exception as e:
            # 处理未知异常
            traceback.print_exception(e)
            return response.json({
                "code": SysCodeEnum.SYSTEM_ERROR.value[0],
                "message": str(e)
            }, status=500)

    return http_res_wrapper
```

**源码对照**：
- 完整实现：[common/res_decorator.py](file:///d:/PycharmProjects/Aix-DB/common/res_decorator.py)

---

### 第六步：创建 MySQL 工具类

**目的**：简化 MySQL 数据库操作

**操作步骤**：

创建 `common/mysql_util.py`：

```python
import os
import logging

import pymysql

logger = logging.getLogger(__name__)


class MysqlUtil:
    """
    MySQL 工具类
    
    提供常用的数据库操作方法
    """

    def _get_connect(self):
        """
        获取 MySQL 连接
        """
        host = os.getenv("MYSQL_HOST")
        port = int(os.getenv("MYSQL_PORT"))
        user = os.getenv("MYSQL_USER")
        password = os.getenv("MYSQL_PASSWORD")
        database = os.getenv("MYSQL_DATABASE")

        conn = pymysql.connect(
            host=host,
            port=port,
            user=user,
            password=password,
            database=database,
        )
        return conn

    def query(self, sql_query: str):
        """
        执行查询 SQL
        
        Args:
            sql_query: SQL 查询语句
            
        Returns:
            查询结果元组
        """
        conn = self._get_connect()
        cursor = conn.cursor()
        cursor.execute(sql_query)
        result = cursor.fetchall()
        cursor.close()
        conn.close()
        return result

    def execute(self, sql: str, params: tuple = None):
        """
        执行更新/删除 SQL
        
        Args:
            sql: SQL 语句
            params: 参数元组
            
        Returns:
            影响的行数
        """
        conn = self._get_connect()
        try:
            with conn.cursor() as cursor:
                if params:
                    result = cursor.execute(sql, params)
                else:
                    result = cursor.execute(sql)
                conn.commit()
                return result
        finally:
            conn.close()

    def execute_many(self, sql: str, params_list: list):
        """
        批量执行 SQL
        
        Args:
            sql: SQL 语句
            params_list: 参数列表
            
        Returns:
            影响的行数
        """
        conn = self._get_connect()
        try:
            with conn.cursor() as cursor:
                result = cursor.executemany(sql, params_list)
                conn.commit()
                return result
        finally:
            conn.close()
```

**源码对照**：
- 完整实现：[common/mysql_util.py](file:///d:/PycharmProjects/Aix-DB/common/mysql_util.py)

---

### 第七步：创建 MinIO 文件工具类

**目的**：处理文件上传和存储

**MinIO 是什么？**
- 一个兼容 S3 协议的对象存储服务
- 用于存储图片、PDF、Excel 等文件
- 类似阿里云 OSS、AWS S3

**操作步骤**：

创建 `common/minio_util.py`：

```python
import os
import json
import logging
from uuid import uuid4

from minio import Minio, S3Error

logger = logging.getLogger(__name__)


class MinioUtils:
    """
    MinIO 文件上传工具类
    """

    def __init__(self):
        # 初始化 MinIO 客户端
        self.client = self._build_client()

    @staticmethod
    def _build_client():
        """初始化 MinIO 客户端"""
        minio_endpoint = os.getenv("MINIO_ENDPOINT", "127.0.0.1:9000")
        access_key = os.getenv("MINIO_ACCESS_KEY", "admin")
        secret_key = os.getenv("MINIO_SECRET_KEY", "admin123")
        
        return Minio(
            endpoint=minio_endpoint,
            access_key=access_key,
            secret_key=secret_key,
            secure=False,  # 如果使用 HTTPS，改为 True
        )

    def ensure_bucket(self, bucket_name: str):
        """
        确保 bucket 存在，不存在则创建
        
        Args:
            bucket_name: bucket 名称
        """
        try:
            found = self.client.bucket_exists(bucket_name)
            if not found:
                self.client.make_bucket(bucket_name)
                logger.info(f"Bucket '{bucket_name}' created.")
            else:
                logger.info(f"Bucket '{bucket_name}' already exists.")
        except Exception as e:
            logger.error(f"Error ensuring bucket: {e}")
            raise

    def upload_file(self, bucket_name: str, file_data: bytes, file_name: str, content_type: str = "application/octet-stream"):
        """
        上传文件
        
        Args:
            bucket_name: bucket 名称
            file_data: 文件二进制数据
            file_name: 文件名
            content_type: 文件类型
            
        Returns:
            文件存储路径
        """
        # 生成唯一文件名
        object_name = f"{uuid4()}_{file_name}"
        
        try:
            self.client.put_object(
                bucket_name,
                object_name,
                file_data,
                length=len(file_data),
                content_type=content_type
            )
            return object_name
        except Exception as e:
            logger.error(f"Error uploading file: {e}")
            raise

    def download_file(self, bucket_name: str, object_name: str):
        """
        下载文件
        
        Args:
            bucket_name: bucket 名称
            object_name: 文件路径
            
        Returns:
            文件二进制数据
        """
        try:
            response = self.client.get_object(bucket_name, object_name)
            return response.read()
        except Exception as e:
            logger.error(f"Error downloading file: {e}")
            raise

    def delete_file(self, bucket_name: str, object_name: str):
        """
        删除文件
        """
        try:
            self.client.remove_object(bucket_name, object_name)
        except Exception as e:
            logger.error(f"Error deleting file: {e}")
            raise

    def get_file_url(self, bucket_name: str, object_name: str, expires: int = 3600):
        """
        获取文件访问 URL
        
        Args:
            bucket_name: bucket 名称
            object_name: 文件路径
            expires: 过期时间（秒）
            
        Returns:
            访问 URL
        """
        try:
            url = self.client.presigned_get_object(bucket_name, object_name, expires=expires)
            return url
        except Exception as e:
            logger.error(f"Error getting file URL: {e}")
            raise
```

**源码对照**：
- 完整实现：[common/minio_util.py](file:///d:/PycharmProjects/Aix-DB/common/minio_util.py)

---

### 第八步：创建 LLM 工具封装

**目的**：统一的大模型调用接口

**操作步骤**：

创建 `common/llm_util.py`：

```python
import os
from model.db_connection_pool import get_db_pool
from model.db_models import TAiModel

pool = get_db_pool()

# 默认超时时间: 30 分钟
DEFAULT_LLM_TIMEOUT = int(os.getenv("LLM_TIMEOUT", 30 * 60))


def get_llm(temperature=0.75, timeout=None):
    """
    获取 LLM 模型实例
    
    从数据库读取默认模型配置，返回对应的 LangChain LLM 实例
    
    Args:
        temperature: 温度参数，控制随机性
        timeout: 超时时间（秒）
        
    Returns:
        LangChain LLM 实例
    """
    with pool.get_session() as session:
        # 查询默认模型
        model = (
            session.query(TAiModel)
            .filter(TAiModel.default_model == True, TAiModel.model_type == 1)
            .first()
        )
        
        if not model:
            raise ValueError("No default AI model configured in database.")

        # 供应商映射
        # 1:OpenAI, 2:Azure, 3:Ollama, 4:vLLM, 5:DeepSeek, 6:Qwen, 7:Moonshot, 8:ZhipuAI, 9:Other
        supplier = model.supplier
        
        # 根据供应商确定模型类型
        if supplier == 3:
            model_type = "ollama"
        else:
            model_type = "openai"  # 默认使用 OpenAI 协议

        model_name = model.base_model
        model_api_key = model.api_key
        model_base_url = model.api_domain

        # 处理温度参数
        try:
            temperature = float(temperature)
        except ValueError:
            temperature = 0.75

        # 处理超时参数
        if timeout is None:
            timeout = DEFAULT_LLM_TIMEOUT
        else:
            try:
                timeout = int(timeout)
            except (ValueError, TypeError):
                timeout = DEFAULT_LLM_TIMEOUT

        # 根据模型类型创建实例
        def _get_openai():
            """获取 OpenAI 兼容 LLM"""
            from langchain_openai import Chat的OpenAI
            
            return ChatOpenAI(
                model=model_name,
                temperature=temperature,
                base_url=model_base_url,
                api_key=model_api_key,
                timeout=timeout,
                request_timeout=timeout,
            )

        def _get_ollama():
            """获取 Ollama LLM"""
            from langchain_community.chat_models import ChatOllama
            
            return ChatOllama(
                model=model_name,
                temperature=temperature,
            )

        # 根据类型返回对应的 LLM
        if model_type == "ollama":
            return _get_ollama()
        else:
            return _get_openai()
```

**源码对照**：
- 完整实现：[common/llm_util.py](file:///d:/PycharmProjects/Aix-DB/common/llm_util.py)

---

### 第九步：创建 common 模块的 __init__.py

**目的**：使 common 成为一个可导入的 Python 包

**操作步骤**：

创建 `common/__init__.py`：

```python
# common 包的初始化文件，使 common 成为一个可导入的 Python 包
# 工具类和函数按需导入，不在此处统一导出
```

**说明**：
- `__init__.py` 是 Python 包的标记文件，让 common 目录成为一个可导入的包
- 工具类和函数按需从各自的模块导入，不在此处统一导出
- 例如：`from common.exception import MyException` 或 `from common import exception`

**源码对照**：
- 完整实现：[common/__init__.py](file:///d:/PycharmProjects/Aix-DB/common/__init__.py)

---

## ✅ 阶段验收标准

完成本阶段后，你应该能够：

1. ✅ 所有工具模块正常工作
2. ✅ 能够使用 `@parse_params` 装饰器解析请求参数
3. ✅ 能够使用 `@check_token` 装饰器保护接口
4. ✅ 能够使用 `@async_json_resp` 装饰器统一响应格式
5. ✅ 能够使用 `MysqlUtil` 操作 MySQL 数据库
6. ✅ 能够使用 `MinioUtils` 上传/下载文件
7. ✅ 能够使用 `get_llm()` 获取 LLM 实例

---

## 🧪 测试验证

### 测试 1：验证异常处理

```python
from common.exception import MyException
from constants.code_enum import SysCodeEnum

try:
    raise MyException(SysCodeEnum.DATA_NOT_FOUND, "用户不存在")
except MyException as e:
    print(e.to_dict())  # {'code': 404, 'message': '用户不存在'}
```

### 测试 2：验证参数解析

```python
from sanic import Sanic
from common.param_parser import parse_params
from pydantic import BaseModel

class UserModel(BaseModel):
    name: str
    age: int

app = Sanic("Test")

@app.post("/test")
@parse_params
async def test_handler(request, user: UserModel):
    return {"name": user.name, "age": user.age}
```

### 测试 3：验证 Token 装饰器

```python
import jwt
from common.token_decorator import check_token

# 先生成 token
token = jwt.encode({"user_id": 1}, "secret", algorithm="HS256")

# 使用装饰器
@app.get("/protected")
@check_token
async def protected_route(request):
    return {"user_id": request.ctx.user_payload.get("user_id")}
```

---

## 📚 源码对照汇总表

| 功能模块 | 参考文件 | 行号 |
|----------|----------|------|
| 常量定义 | [constants/code_enum.py](file:///d:/PycharmProjects/Aix-DB/constants/code_enum.py) | 1-80 |
| 异常处理 | [common/exception.py](file:///d:/PycharmProjects/Aix-DB/common/exception.py) | 1-40 |
| 参数解析 | [common/param_parser.py](file:///d:/PycharmProjects/Aix-DB/common/param_parser.py) | 1-80 |
| Token 装饰器 | [common/token_decorator.py](file:///d:/PycharmProjects/Aix-DB/common/token_decorator.py) | 1-40 |
| 响应封装 | [common/res_decorator.py](file:///d:/PycharmProjects/Aix-DB/common/res_decorator.py) | 1-80 |
| MySQL 工具 | [common/mysql_util.py](file:///d:/PycharmProjects/Aix-DB/common/mysql_util.py) | 1-80 |
| MinIO 工具 | [common/minio_util.py](file:///d:/PycharmProjects/Aix-DB/common/minio_util.py) | 1-80 |
| LLM 工具 | [common/llm_util.py](file:///d:/PycharmProjects/Aix-DB/common/llm_util.py) | 1-80 |

---

## ⚠️ 常见问题

### Q1: 导入 pydantic 报错
**解决**：`pip install pydantic`

### Q2: 导入 jwt 报错
**解决**：`pip install pyjwt`

### Q3: 导入 minio 报错
**解决**：`pip install minio`

### Q4: Token 验证失败
**解决**：检查 JWT_SECRET_KEY 环境变量是否一致

---

## 🚀 下一步

完成 Phase 3 后，你将进入 **Phase 4：用户与认证系统**。

在下一阶段，我们将：
- 用户登录/注册 API
- JWT Token 生成与验证
- 用户信息管理
- 问答记录存储

---

**✅ Phase 3 开发指南完成！**
