# Phase 2：数据库模型与数据层建设

> 构建数据持久化基础设施

---

## 📌 阶段目标

本阶段的目标是定义完整的数据库表结构，实现 ORM 模型和数据库初始化。具体需要完成：

1. **设计并创建核心数据表** - 用户模型、权限、、问答记录、AI术语等
2. **实现 SQLAlchemy ORM 模型类** - Python 面向对象的数据库操作
3. **实现数据库连接池管理** - 统一的数据库连接管理
4. **实现数据库初始化脚本** - 自动创建表结构和初始数据

---

## 🧠 为什么要先做数据层？

**数据是应用的核心**，在企业级开发中，数据层的设计至关重要：

1. **数据结构是业务的基石** - 先定义清楚要存储什么数据
2. **ORM 简化数据库操作** - 用 Python 类操作数据库，不用写原始 SQL
3. **连接池提高性能** - 避免频繁创建销毁数据库连接
4. **初始化脚本保证一致性** - 团队成员一键创建相同的数据库结构

---

## 🛠️ 详细实操步骤

### 第一步：理解核心数据表设计

**目的**：了解需要创建哪些数据表，每个表的作用

在 Aix-DB 项目中，核心数据表包括：

| 表名 | 作用 | 关键字段 |
|------|------|----------|
| **t_user** | 用户表 | 用户名、密码、角色 |
| **t_user_qa_record** | 问答记录表 | 用户问题、LLM 答案、SQL 语句 |
| **t_ai_model** | AI 模型配置 | 供应商、模型名称、API 配置 |
| **t_datasource** | 数据源配置 | 连接信息、数据库类型 |
| **t_datasource_table** | 数据源表信息 | 表名、表结构 |
| **t_datasource_field** | 数据源字段信息 | 字段名、字段类型 |
| **t_ds_rules** | 权限规则组 | 规则名称、权限列表 |
| **t_ds_permission** | 数据权限详情 | 行级/列级权限配置 |
| **t_terminology** | 术语配置表 | 术语名称、向量数据 |
| **t_data_training** | 数据训练表 | 问题、示例 SQL、向量 |

**为什么需要这么多表？**
- 一个真实的业务系统需要存储各种数据
- 用户需要登录、问答需要记录、权限需要控制
- 后续的 Text2SQL 功能需要知道有哪些数据源

---

### 第二步：安装数据库相关依赖

**目的**：安装连接数据库和 ORM 所需的 Python 包

**依赖说明**：

| 依赖包 | 作用 |
|--------|------|
| **sqlalchemy** | ORM 框架 |
| **psycopg2-binary** | PostgreSQL 驱动 |
| **pymysql** | MySQL 驱动 |
| **pgvector** | PostgreSQL 向量扩展支持 |

**安装命令**：

```powershell
# 安装数据库相关依赖
pip install sqlalchemy psycopg2-binary pymysql pgvector

# 如果使用 uv
uv add sqlalchemy psycopg2-binary pymysql pgvector
```

---

### 第三步：创建数据库连接池和 Base 类

**目的**：统一管理数据库连接，这是所有 ORM 操作的基础

**为什么要用单例模式？**
- 数据库连接池只需要一个实例
- 全局共享，避免重复创建

**操作步骤**：

1. 创建 `model/db_connection_pool.py`：

```python
"""
基于 SQLAlchemy ORM 框架数据库连接池
"""

import logging
import os
import traceback
from contextlib import contextmanager
from typing import Generator

from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker, DeclarativeBase, Session

logger = logging.getLogger(__name__)


class Base(DeclarativeBase):
    """
    所有 ORM 模型类的基类
    继承自 DeclarativeBase，自动绑定到连接池
    """
    pass


class DBConnectionPool:
    """
    数据库连接池 (单例模式)
    
    单例模式的好处：
    - 全局只有一个连接池实例
    - 避免重复创建连接池
    - 节省资源
    """

    _instance = None
    _initialized = False

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super(DBConnectionPool, cls).__new__(cls)
        return cls._instance

    def __init__(self):
        try:
            if DBConnectionPool._initialized:
                return

            # 从环境变量获取数据库连接 URI
            # 格式：postgresql+psycopg2://用户名:密码@主机:端口/数据库名
            database_uri = os.getenv(
                "SQLALCHEMY_DATABASE_URI",
                "postgresql+psycopg2://postgres:postgres@127.0.0.1:5432/chat_db"
            )

            # 创建数据库引擎（带连接池）
            self.engine = create_engine(
                database_uri,
                pool_size=10,           # 最小连接数
                max_overflow=20,        # 最大额外连接数
                pool_recycle=3600,      # 连接回收时间（秒）
                pool_timeout=30,        # 等待超时时间
                pool_pre_ping=True,    # 使用前测试连接是否有效
                echo=False,            # 调试时可改为 True 打印 SQL
            )

            # 创建会话工厂
            self.SessionLocal = sessionmaker(bind=self.engine)
            self.Base = Base
            
            DBConnectionPool._initialized = True
            logger.info("Database connection pool initialized.")
            
        except Exception as e:
            traceback.print_exception(e)
            logger.error(f"Error initializing database connection pool: {e}")

    @contextmanager
    def get_session(self) -> Generator[Session, None, None]:
        """
        获取数据库会话的上下文管理器
        
        用法：
        with db_pool.get_session() as session:
            session.query(User).all()
        
        好处：
        - 自动提交（commit）
        - 自动回滚（rollback）
        - 自动关闭连接
        """
        session: Session = self.SessionLocal()
        try:
            yield session
            session.commit()
        except Exception as e:
            traceback.print_exception(e)
            session.rollback()
            raise
        finally:
            session.close()

    def get_engine(self):
        """获取数据库引擎"""
        return self.engine


# 全局单例实例
_pool = DBConnectionPool()


def get_db_pool():
    """获取数据库连接池实例的函数"""
    return _pool
```

**源码对照**：
- 完整实现：[model/db_connection_pool.py](file:///d:/PycharmProjects/Aix-DB/model/db_connection_pool.py)（第 1-80 行）

---

### 第四步：定义 ORM 模型类

**目的**：用 Python 类来描述数据库表结构

**为什么要用 ORM？**
- **面向对象**：用 Python 类操作数据库，不需要写 SQL
- **类型安全**：Python 编译器会检查类型
- **数据库无关**：切换数据库只需要改配置，不需要改代码

**操作步骤**：

创建 `model/db_models.py`：

```python
import datetime
from typing import Optional

from sqlalchemy import (
    BigInteger,
    Boolean,
    Integer,
    String,
    TIMESTAMP,
    Text,
    text,
)
from sqlalchemy.orm import Mapped, mapped_column

# 导入 Base 类
from model.db_connection_pool import Base


class TUser(Base):
    """用户表"""
    __tablename__ = "t_user"

    id: Mapped[int] = mapped_column(Integer, primary_key=True)
    userName: Mapped[Optional[str]] = mapped_column(String(200), comment="用户名称")
    password: Mapped[Optional[str]] = mapped_column(String(300), comment="密码")
    mobile: Mapped[Optional[str]] = mapped_column(String(100), comment="手机号")
    role: Mapped[Optional[str]] = mapped_column(String(20), default="user", comment="角色: admin/user")
    createTime: Mapped[Optional[datetime.datetime]] = mapped_column(TIMESTAMP, comment="创建时间")
    updateTime: Mapped[Optional[datetime.datetime]] = mapped_column(TIMESTAMP, comment="修改时间")


class TUserQaRecord(Base):
    """问答记录表"""
    __tablename__ = "t_user_qa_record"
    __table_args__ = {"comment": "问答记录表"}

    id: Mapped[int] = mapped_column(BigInteger, primary_key=True)
    user_id: Mapped[Optional[int]] = mapped_column(Integer, comment="用户id")
    uuid: Mapped[Optional[str]] = mapped_column(String(200), comment="自定义id")
    conversation_id: Mapped[Optional[str]] = mapped_column(String(100), comment="对话id")
    message_id: Mapped[Optional[str]] = mapped_column(String(100), comment="消息id")
    task_id: Mapped[Optional[str]] = mapped_column(String(100), comment="任务id")
    chat_id: Mapped[Optional[str]] = mapped_column(String(100), comment="对话id")
    question: Mapped[Optional[str]] = mapped_column(Text, comment="用户问题")
    to2_answer: Mapped[Optional[str]] = mapped_column(Text, comment="大模型答案")
    to4_answer: Mapped[Optional[str]] = mapped_column(Text, comment="业务数据")
    qa_type: Mapped[Optional[str]] = mapped_column(String(100), comment="问答类型")
    datasource_id: Mapped[Optional[int]] = mapped_column(BigInteger, comment="数据源ID")
    file_key: Mapped[Optional[str]] = mapped_column(String(100), comment="文件minio/key")
    sql_statement: Mapped[Optional[str]] = mapped_column(Text, comment="SQL语句")
    create_time: Mapped[Optional[datetime.datetime]] = mapped_column(
        TIMESTAMP, server_default=text("CURRENT_TIMESTAMP"), comment="创建时间"
    )


class TAiModel(Base):
    """AI模型表"""
    __tablename__ = "t_ai_model"
    __table_args__ = {"comment": "AI模型表"}

    id: Mapped[int] = mapped_column(BigInteger, primary_key=True)
    supplier: Mapped[int] = mapped_column(
        Integer,
        nullable=False,
        comment="供应商: 1:OpenAI, 2:Azure, 3:Ollama, 4:vLLM, 5:DeepSeek, 6:Qwen, 7:Moonshot, 8:ZhipuAI, 9:Other",
    )
    name: Mapped[str] = mapped_column(String(255), nullable=False, comment="模型名称")
    model_type: Mapped[int] = mapped_column(Integer, nullable=False, comment="模型类型: 1:LLM, 2:Embedding, 3:Rerank")
    base_model: Mapped[str] = mapped_column(String(255), nullable=False, comment="基础模型")
    default_model: Mapped[bool] = mapped_column(Boolean, default=False, nullable=False, comment="是否默认")
    api_key: Mapped[Optional[str]] = mapped_column(String(255), nullable=True, comment="API Key")
    api_domain: Mapped[str] = mapped_column(String(255), nullable=False, comment="API Domain")
    protocol: Mapped[int] = mapped_column(Integer, default=1, nullable=False, comment="协议: 1:OpenAI, 2:Ollama")
    config: Mapped[Optional[str]] = mapped_column(Text, comment="配置JSON")
    status: Mapped[int] = mapped_column(Integer, default=1, nullable=False, comment="状态: 1:正常")
    create_time: Mapped[int] = mapped_column(BigInteger, default=0, comment="创建时间")


class TDatasource(Base):
    """数据源表"""
    __tablename__ = "t_datasource"
    __table_args__ = {"comment": "数据源表"}

    id: Mapped[int] = mapped_column(BigInteger, primary_key=True)
    name: Mapped[str] = mapped_column(Text, nullable=False, comment="数据源名称")
    description: Mapped[Optional[str]] = mapped_column(Text, comment="描述")
    type: Mapped[str] = mapped_column(Text, nullable=False, comment="数据源类型")
    type_name: Mapped[Optional[str]] = mapped_column(Text, comment="类型名称")
    configuration: Mapped[str] = mapped_column(Text, nullable=False, comment="配置信息")
    create_time: Mapped[Optional[datetime.datetime]] = mapped_column(TIMESTAMP, comment="创建时间")
    create_by: Mapped[Optional[int]] = mapped_column(BigInteger, comment="创建人ID")
    status: Mapped[Optional[str]] = mapped_column(Text, comment="状态")
    num: Mapped[Optional[str]] = mapped_column(Text, comment="表数量统计")
    table_relation: Mapped[Optional[str]] = mapped_column(Text, comment="表关系")


class TDatasourceTable(Base):
    """数据源表信息"""
    __tablename__ = "t_datasource_table"
    __table_args__ = {"comment": "数据源表信息"}

    id: Mapped[int] = mapped_column(BigInteger, primary_key=True)
    ds_id: Mapped[int] = mapped_column(BigInteger, nullable=False, comment="数据源ID")
    checked: Mapped[Optional[bool]] = mapped_column(Boolean, default=True, comment="是否选中")
    table_name: Mapped[str] = mapped_column(Text, nullable=False, comment="表名")
    table_comment: Mapped[Optional[str]] = mapped_column(Text, comment="表注释")
    custom_comment: Mapped[Optional[str]] = mapped_column(Text, comment="自定义注释")
    embedding: Mapped[Optional[str]] = mapped_column(Text, comment="表结构embedding")


class TDatasourceField(Base):
    """数据源字段信息"""
    __tablename__ = "t_datasource_field"
    __table_args__ = {"comment": "数据源字段信息"}

    id: Mapped[int] = mapped_column(BigInteger, primary_key=True)
    ds_id: Mapped[int] = mapped_column(BigInteger, nullable=False, comment="数据源ID")
    table_id: Mapped[int] = mapped_column(BigInteger, nullable=False, comment="表ID")
    checked: Mapped[Optional[bool]] = mapped_column(Boolean, default=True, comment="是否选中")
    field_name: Mapped[str] = mapped_column(Text, nullable=False, comment="字段名")
    field_type: Mapped[Optional[str]] = mapped_column(Text, comment="字段类型")
    field_comment: Mapped[Optional[str]] = mapped_column(Text, comment="字段注释")
    custom_comment: Mapped[Optional[str]] = mapped_column(Text, comment="自定义注释")
    field_index: Mapped[Optional[int]] = mapped_column(BigInteger, comment="字段顺序")


class TDsRules(Base):
    """权限规则组"""
    __tablename__ = "t_ds_rules"
    __table_args__ = {"comment": "权限规则组"}

    id: Mapped[int] = mapped_column(BigInteger, primary_key=True)
    name: Mapped[str] = mapped_column(String(128), nullable=False, comment="规则名称")
    description: Mapped[Optional[str]] = mapped_column(String(512), comment="描述")
    permission_list: Mapped[Optional[str]] = mapped_column(Text, comment="权限ID列表")
    user_list: Mapped[Optional[str]] = mapped_column(Text, comment="用户ID列表")
    white_list_user: Mapped[Optional[str]] = mapped_column(Text, comment="白名单用户")
    enable: Mapped[Optional[bool]] = mapped_column(Boolean, default=True, comment="是否启用")
    create_time: Mapped[Optional[datetime.datetime]] = mapped_column(
        TIMESTAMP, server_default=text("CURRENT_TIMESTAMP"), comment="创建时间"
    )
    oid: Mapped[Optional[int]] = mapped_column(BigInteger, comment="OID")


class TDsPermission(Base):
    """数据权限详情"""
    __tablename__ = "t_ds_permission"
    __table_args__ = {"comment": "数据权限详情"}

    id: Mapped[int] = mapped_column(BigInteger, primary_key=True)
    name: Mapped[Optional[str]] = mapped_column(String(128), comment="权限名称")
    type: Mapped[str] = mapped_column(String(64), nullable=False, comment="权限类型: row, column")
    ds_id: Mapped[Optional[int]] = mapped_column(BigInteger, comment="数据源ID")
    table_id: Mapped[Optional[int]] = mapped_column(BigInteger, comment="表ID")
    expression_tree: Mapped[Optional[str]] = mapped_column(Text, comment="行权限表达式树")
    permissions: Mapped[Optional[str]] = mapped_column(Text, comment="列权限配置")
    white_list_user: Mapped[Optional[str]] = mapped_column(Text, comment="白名单用户")
    enable: Mapped[Optional[bool]] = mapped_column(Boolean, default=True, comment="是否启用")
    create_time: Mapped[Optional[datetime.datetime]] = mapped_column(
        TIMESTAMP, server_default=text("CURRENT_TIMESTAMP"), comment="创建时间"
    )
    auth_target_type: Mapped[Optional[str]] = mapped_column(String(128), comment="授权目标类型")
    auth_target_id: Mapped[Optional[int]] = mapped_column(BigInteger, comment="授权目标ID")
```

**源码对照**：
- 完整实现：[model/db_models.py](file:///d:/PycharmProjects/Aix-DB/model/db_models.py)

---

### 第五步：创建数据库初始化 SQL 脚本

**目的**：通过 SQL 脚本自动创建数据库表结构

**为什么要用 SQL 脚本？**
- 团队成员可以一键创建相同的数据库结构
- 方便版本控制和审查
- 清晰的表结构注释

**操作步骤**：

1. 创建 `docker/init_sql.sql`（或者单独的 SQL 文件）：

```sql
-- PostgreSQL 初始化脚本
-- 创建核心业务表

-- 启用向量扩展（支持向量搜索）
CREATE EXTENSION IF NOT EXISTS vector;

-- t_datasource 数据源表
DROP TABLE IF EXISTS t_datasource CASCADE;
CREATE TABLE t_datasource (
    id BIGSERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    description TEXT,
    type TEXT NOT NULL,
    type_name TEXT,
    configuration TEXT NOT NULL,
    create_time TIMESTAMP,
    create_by BIGINT,
    status TEXT,
    num TEXT,
    table_relation JSONB
);

COMMENT ON TABLE t_datasource IS '数据源表';
COMMENT ON COLUMN t_datasource.name IS '数据源名称';
COMMENT ON COLUMN t_datasource.type IS '数据源类型: mysql, postgresql, oracle, sqlserver等';
COMMENT ON COLUMN t_datasource.configuration IS '配置信息(加密)';

-- t_datasource_table 数据源表信息
DROP TABLE IF EXISTS t_datasource_table CASCADE;
CREATE TABLE t_datasource_table (
    id BIGSERIAL PRIMARY KEY,
    ds_id BIGINT NOT NULL,
    checked BOOLEAN DEFAULT TRUE,
    table_name TEXT NOT NULL,
    table_comment TEXT,
    custom_comment TEXT,
    embedding TEXT
);

COMMENT ON TABLE t_datasource_table IS '数据源表信息';
COMMENT ON COLUMN t_datasource_table.ds_id IS '数据源ID';
COMMENT ON COLUMN t_datasource_table.table_name IS '表名';

-- t_datasource_field 数据源字段信息
DROP TABLE IF EXISTS t_datasource_field CASCADE;
CREATE TABLE t_datasource_field (
    id BIGSERIAL PRIMARY KEY,
    ds_id BIGINT NOT NULL,
    table_id BIGINT NOT NULL,
    checked BOOLEAN DEFAULT TRUE,
    field_name TEXT NOT NULL,
    field_type TEXT,
    field_comment TEXT,
    custom_comment TEXT,
    field_index BIGINT
);

COMMENT ON TABLE t_datasource_field IS '数据源字段信息';
COMMENT ON COLUMN t_datasource_field.ds_id IS '数据源ID';
COMMENT ON COLUMN t_datasource_field.table_id IS '表ID';
COMMENT ON COLUMN t_datasource_field.field_name IS '字段名';

-- t_user 用户表
DROP TABLE IF EXISTS t_user CASCADE;
CREATE TABLE t_user (
    id SERIAL PRIMARY KEY,
    "userName" VARCHAR(200),
    password VARCHAR(300),
    mobile VARCHAR(100),
    role VARCHAR(20) DEFAULT 'user',
    "createTime" TIMESTAMP,
    "updateTime" TIMESTAMP
);

COMMENT ON TABLE t_user IS '用户表';
COMMENT ON COLUMN t_user."userName" IS '用户名称';
COMMENT ON COLUMN t_user.role IS '角色: admin/user';

-- 插入默认管理员用户（密码: admin123）
INSERT INTO t_user (id, "userName", password, mobile, role, "createTime", "updateTime")
VALUES (1, 'admin', '$2b$12$rmnFss1KlnSgcRKCv/Q8e.cSeK2OpV9qPg.7TFc7QyCAxdJEnEfDK', NULL, 'admin', '2024-01-15 15:30:00', '2024-01-15 15:30:00');

-- t_user_qa_record 问答记录表
DROP TABLE IF EXISTS t_user_qa_record CASCADE;
CREATE TABLE t_user_qa_record (
    id BIGSERIAL PRIMARY KEY,
    user_id INTEGER,
    uuid VARCHAR(200),
    conversation_id VARCHAR(100),
    message_id VARCHAR(100),
    task_id VARCHAR(100),
    chat_id VARCHAR(100),
    question TEXT,
    to2_answer TEXT,
    to4_answer TEXT,
    qa_type VARCHAR(100),
    datasource_id BIGINT,
    file_key TEXT,
    sql_statement TEXT,
    create_time TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

COMMENT ON TABLE t_user_qa_record IS '问答记录表';
COMMENT ON COLUMN t_user_qa_record.question IS '用户问题';
COMMENT ON COLUMN t_user_qa_record.to2_answer IS '大模型答案';
COMMENT ON COLUMN t_user_qa_record.sql_statement IS 'SQL语句';

-- t_ai_model AI模型表
DROP TABLE IF EXISTS t_ai_model CASCADE;
CREATE TABLE t_ai_model (
    id BIGSERIAL PRIMARY KEY,
    supplier INTEGER NOT NULL,
    name VARCHAR(255) NOT NULL,
    model_type INTEGER NOT NULL,
    base_model VARCHAR(255) NOT NULL,
    default_model BOOLEAN DEFAULT FALSE NOT NULL,
    api_key VARCHAR(255),
    api_domain VARCHAR(255) NOT NULL,
    protocol INTEGER DEFAULT 1,
    config TEXT,
    status INTEGER DEFAULT 1,
    create_time BIGINT DEFAULT 0
);

COMMENT ON TABLE t_ai_model IS 'AI模型表';
COMMENT ON COLUMN t_ai_model.supplier IS '供应商: 1:OpenAI, 2:Azure, 3:Ollama等';
COMMENT ON COLUMN t_ai_model.model_type IS '模型类型: 1:LLM, 2:Embedding, 3:Rerank';

-- 更多表...
```

**源码对照**：
- 完整 SQL 脚本：[docker/init_sql.sql](file:///d:/PycharmProjects/Aix-DB/docker/init_sql.sql)

---

### 第六步：创建数据库初始化脚本

**目的**：用 Python 程序执行 SQL 脚本

**操作步骤**：

创建 `common/initialize_postgres.py`：

```python
"""
PostgreSQL 初始化脚本工具类
使用 SQLAlchemy 执行 SQL 文件
"""

import os
import sys
from pathlib import Path

from sqlalchemy import text
from sqlalchemy.exc import SQLAlchemyError

# 添加项目根目录到 Python 路径
project_root = Path(__file__).parent.parent
sys.path.insert(0, str(project_root))

from model.db_connection_pool import get_db_pool


def execute_sql_file(file_path: str):
    """
    使用 SQLAlchemy 执行 SQL 文件
    
    参数：
        file_path: SQL 文件路径
    """
    try:
        # 获取数据库连接池
        db_pool = get_db_pool()
        engine = db_pool.get_engine()

        print(f"Initializing PostgreSQL with {file_path}...")

        # 读取 SQL 文件
        with open(file_path, "r", encoding="utf-8") as file:
            sql_script = file.read()

        # 使用 SQLAlchemy 连接执行 SQL
        with engine.begin() as connection:
            # 分割 SQL 命令（PostgreSQL 使用分号分隔）
            commands = sql_script.split(";")
            for command in commands:
                command = command.strip()
                # 忽略空命令和注释
                if command and not command.startswith("--"):
                    try:
                        # 使用 text() 包装 SQL 语句
                        connection.execute(text(command))
                    except SQLAlchemyError as e:
                        # 某些命令可能已经存在，继续执行
                        error_msg = str(e.orig) if hasattr(e, 'orig') else str(e)
                        if "does not exist" in error_msg or "already exists" in error_msg:
                            print(f"Warning: {error_msg}")
                            continue
                        else:
                            print(f"Warning executing command: {error_msg}")
                            continue

        print("PostgreSQL initialization completed successfully.")
        
    except Exception as e:
        print(f"Error: {e}")
        raise


if __name__ == "__main__":
    # SQL 文件路径
    sql_file = os.path.join(project_root, "docker", "init_sql.sql")
    execute_sql_file(sql_file)
```

**源码对照**：
- 完整实现：[common/initialize_postgres.py](file:///d:/PycharmProjects/Aix-DB/common/initialize_postgres.py)

---

### 第七步：创建 model 层的 __init__.py

**目的**：统一导出所有模型类

**操作步骤**：

创建 `model/__init__.py`：

```python
"""
数据库模型模块
导入所有模型以确保 SQLAlchemy 能够识别它们
"""
from model.db_connection_pool import Base, DBConnectionPool, get_db_pool
from model.db_models import *  # noqa: F401, F403
from model.datasource_models import (  # noqa: F401
    Datasource,
    DatasourceTable,
    DatasourceField,
    DatasourceAuth,
)

__all__ = [
    "Base",
    "DBConnectionPool",
    "get_db_pool",
    "Datasource",
    "DatasourceTable",
    "DatasourceField",
    "DatasourceAuth",
]
```

**说明**：
- `__init__.py` 用于统一导出模型层的内容
- 导入所有模型类以确保 SQLAlchemy 能够识别它们
- 使用 `__all__` 明确导出的接口，避免导出不必要的内部实现

**源码对照**：
- 完整实现：[model/__init__.py](file:///d:/PycharmProjects/Aix-DB/model/__init__.py)

---

## ✅ 阶段验收标准

完成本阶段后，你应该能够：

1. ✅ 数据库连接池正常工作
2. ✅ 所有 ORM 模型类定义完成
3. ✅ 执行 `python common/initialize_postgres.py` 成功创建所有表
4. ✅ 可以通过 ORM 查询数据

---

## 🧪 测试验证

### 测试 1：验证数据库连接

```python
from model.db_connection_pool import get_db_pool

db_pool = get_db_pool()
with db_pool.get_session() as session:
    result = session.execute("SELECT 1")
    print(result.fetchone())
```

### 测试 2：验证 ORM 模型

```python
from model.db_models import TUser
from model.db_connection_pool import get_db_pool

db_pool = get_db_pool()
with db_pool.get_session() as session:
    # 查询所有用户
    users = session.query(TUser).all()
    for user in users:
        print(f"User: {user.userName}, Role: {user.role}")
```

### 测试 3：初始化数据库

```powershell
# 确保 PostgreSQL 已启动，然后执行
python common/initialize_postgres.py
```

---

## 📚 源码对照汇总表

| 功能模块 | 参考文件 | 行号 |
|----------|----------|------|
| 数据库连接池 | [model/db_connection_pool.py](file:///d:/PycharmProjects/Aix-DB/model/db_connection_pool.py) | 1-80 |
| ORM 模型定义 | [model/db_models.py](file:///d:/PycharmProjects/Aix-DB/model/db_models.py) | 1-160 |
| 初始化 SQL | [docker/init_sql.sql](file:///d:/PycharmProjects/Aix-DB/docker/init_sql.sql) | 1-150 |
| 初始化脚本 | [common/initialize_postgres.py](file:///d:/PycharmProjects/Aix-DB/common/initialize_postgres.py) | 1-80 |

---

## ⚠️ 常见问题

### Q1: 报错 "database 'chat_db' does not exist"
**解决**：需要先在 PostgreSQL 中创建数据库

```sql
CREATE DATABASE chat_db;
```

### Q2: 报错 "permission denied for database chat_db"
**解决**：给用户授权

```sql
GRANT ALL PRIVILEGES ON DATABASE chat_db TO postgres;
```

### Q3: 报错 "relation "xxx" already exists"
**解决**：SQL 脚本中的 `DROP TABLE IF EXISTS` 会处理这种情况，这是正常警告

---

## 🚀 下一步

完成 Phase 2 后，你将进入 **Phase 3：通用工具层与基础设施**。

在下一阶段，我们将：
- 异常处理封装
- 参数解析工具
- JWT 认证与 Token 装饰器
- 通用响应封装
- 数据库工具（MySQL、PostgreSQL）
- 文件处理工具（MinIO、PDF、Word）
- LLM 调用工具封装

---

**✅ Phase 2 开发指南完成！**
