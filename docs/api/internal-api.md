# 抖音聚合私信系统 - 内部 API 设计

> 更新日期：2026-01-07 | 版本：1.0

---

## 1. 概述

本文档定义了抖音聚合私信系统各模块之间的内部接口规范。这是一个桌面应用，API 指的是模块间的 Python 接口定义。

---

## 2. 核心接口定义

### 2.1 Cookie 提取器 (CookieExtractor)

```python
from dataclasses import dataclass
from datetime import datetime
from typing import Dict, Optional, Callable
from enum import Enum


class ExtractorState(Enum):
    IDLE = "idle"
    LAUNCHING = "launching"
    WAITING_SCAN = "waiting_scan"
    EXTRACTING = "extracting"
    VALIDATING = "validating"
    COMPLETED = "completed"
    FAILED = "failed"


@dataclass
class UserInfo:
    user_id: str
    nickname: str
    avatar_url: str
    douyin_id: Optional[str] = None


@dataclass
class ExtractionResult:
    success: bool
    cookies: Dict[str, str]
    cookie_string: str
    user_info: Optional[UserInfo]
    extracted_at: datetime
    error_message: Optional[str] = None


class CookieExtractor:
    """Cookie 提取器接口"""

    async def start(self) -> None:
        """
        启动提取流程

        副作用:
            - 启动 Playwright 浏览器
            - 导航到抖音登录页

        异常:
            - BrowserLaunchError: 浏览器启动失败
            - NetworkError: 网络连接失败
        """
        pass

    async def wait_for_login(self, timeout: int = 120) -> bool:
        """
        等待用户扫码登录

        参数:
            timeout: 超时时间（秒），默认 120 秒

        返回:
            bool: 登录成功返回 True，超时返回 False
        """
        pass

    async def extract_cookies(self) -> Dict[str, str]:
        """
        提取 Cookie

        返回:
            Dict[str, str]: Cookie 键值对

        异常:
            - ExtractionError: 提取失败
        """
        pass

    async def validate_cookies(self, cookies: Dict[str, str]) -> UserInfo:
        """
        验证 Cookie 有效性

        参数:
            cookies: Cookie 键值对

        返回:
            UserInfo: 用户信息

        异常:
            - ValidationError: Cookie 无效
        """
        pass

    def format_cookie_string(self, cookies: Dict[str, str]) -> str:
        """
        格式化 Cookie 为字符串

        参数:
            cookies: Cookie 键值对

        返回:
            str: 格式化后的 Cookie 字符串
        """
        pass

    async def close(self) -> None:
        """关闭浏览器，释放资源"""
        pass

    @property
    def state(self) -> ExtractorState:
        """当前状态"""
        pass

    def on_state_change(self, callback: Callable[[ExtractorState], None]) -> None:
        """注册状态变化回调"""
        pass
```

---

### 2.2 账号管理器 (AccountManager)

```python
from dataclasses import dataclass
from datetime import datetime
from typing import List, Optional
from enum import Enum


class AccountStatus(Enum):
    ACTIVE = "active"
    EXPIRED = "expired"
    CHECKING = "checking"
    ERROR = "error"


@dataclass
class Account:
    id: str
    user_id: str
    nickname: str
    avatar_url: str
    douyin_id: Optional[str]
    status: AccountStatus
    created_at: datetime
    last_active_at: Optional[datetime]
    last_check_at: Optional[datetime]
    unread_count: int = 0


class AccountManager:
    """账号管理器接口"""

    async def add_account(
        self,
        cookies: Dict[str, str],
        user_info: Optional[UserInfo] = None
    ) -> Account:
        """
        添加账号

        参数:
            cookies: Cookie 键值对
            user_info: 可选的用户信息（如已验证）

        返回:
            Account: 创建的账号对象

        异常:
            - AccountExistsError: 账号已存在
            - InvalidCookieError: Cookie 无效
        """
        pass

    async def remove_account(
        self,
        account_id: str,
        keep_history: bool = True
    ) -> None:
        """
        删除账号

        参数:
            account_id: 账号 ID
            keep_history: 是否保留聊天记录

        异常:
            - AccountNotFoundError: 账号不存在
        """
        pass

    async def get_all_accounts(self) -> List[Account]:
        """
        获取所有账号

        返回:
            List[Account]: 账号列表
        """
        pass

    async def get_account(self, account_id: str) -> Optional[Account]:
        """
        获取单个账号

        参数:
            account_id: 账号 ID

        返回:
            Optional[Account]: 账号对象，不存在返回 None
        """
        pass

    async def get_current_account(self) -> Optional[Account]:
        """获取当前选中的账号"""
        pass

    async def switch_account(self, account_id: str) -> None:
        """
        切换当前账号

        参数:
            account_id: 目标账号 ID

        异常:
            - AccountNotFoundError: 账号不存在
        """
        pass

    async def validate_cookie(self, account_id: str) -> bool:
        """
        验证账号 Cookie 有效性

        参数:
            account_id: 账号 ID

        返回:
            bool: 有效返回 True
        """
        pass

    async def refresh_cookie(
        self,
        account_id: str,
        new_cookies: Dict[str, str]
    ) -> None:
        """
        更新账号 Cookie

        参数:
            account_id: 账号 ID
            new_cookies: 新的 Cookie
        """
        pass

    async def start_auto_check(self, interval_minutes: int = 30) -> None:
        """
        启动自动检测

        参数:
            interval_minutes: 检测间隔（分钟）
        """
        pass

    async def stop_auto_check(self) -> None:
        """停止自动检测"""
        pass

    def on_account_expired(
        self,
        callback: Callable[[Account], None]
    ) -> None:
        """注册账号过期回调"""
        pass
```

---

### 2.3 消息聚合器 (MessageAggregator)

```python
from dataclasses import dataclass
from datetime import datetime
from typing import List, Optional, Callable
from enum import Enum


class MessageType(Enum):
    TEXT = 1
    IMAGE = 2
    VIDEO = 3
    SYSTEM = 99


@dataclass
class UserProfile:
    user_id: str
    nickname: str
    avatar_url: str
    douyin_id: Optional[str] = None


@dataclass
class Message:
    msg_id: str
    conversation_id: str
    content: str
    msg_type: MessageType
    create_time: datetime
    is_self: bool
    media_url: Optional[str] = None


@dataclass
class Conversation:
    conversation_id: str
    account_id: str
    user: UserProfile
    last_message: Optional[Message]
    unread_count: int
    updated_at: datetime


class MessageAggregator:
    """消息聚合器接口"""

    async def fetch_conversations(
        self,
        account_id: Optional[str] = None,
        cursor: int = 0,
        count: int = 20
    ) -> List[Conversation]:
        """
        获取会话列表

        参数:
            account_id: 可选的账号 ID，为空则获取所有账号
            cursor: 分页游标
            count: 每页数量

        返回:
            List[Conversation]: 会话列表
        """
        pass

    async def fetch_messages(
        self,
        conversation_id: str,
        account_id: str,
        cursor: int = 0,
        count: int = 50
    ) -> List[Message]:
        """
        获取消息列表

        参数:
            conversation_id: 会话 ID
            account_id: 账号 ID
            cursor: 分页游标
            count: 每页数量

        返回:
            List[Message]: 消息列表
        """
        pass

    async def start_polling(self, interval_seconds: int = 60) -> None:
        """
        启动轮询

        参数:
            interval_seconds: 轮询间隔（秒）
        """
        pass

    async def stop_polling(self) -> None:
        """停止轮询"""
        pass

    def on_new_message(
        self,
        callback: Callable[[Conversation, Message], None]
    ) -> None:
        """注册新消息回调"""
        pass

    def on_conversation_update(
        self,
        callback: Callable[[Conversation], None]
    ) -> None:
        """注册会话更新回调"""
        pass
```

---

### 2.4 消息发送器 (MessageSender)

```python
from dataclasses import dataclass
from datetime import datetime
from typing import Optional
from enum import Enum


class SendStatus(Enum):
    PENDING = "pending"
    SENDING = "sending"
    SENT = "sent"
    FAILED = "failed"


@dataclass
class SendResult:
    success: bool
    msg_id: Optional[str]
    create_time: Optional[datetime]
    error_code: Optional[int] = None
    error_message: Optional[str] = None


class MessageSender:
    """消息发送器接口"""

    async def send_text(
        self,
        account_id: str,
        conversation_id: str,
        content: str
    ) -> SendResult:
        """
        发送文本消息

        参数:
            account_id: 账号 ID
            conversation_id: 会话 ID
            content: 消息内容

        返回:
            SendResult: 发送结果
        """
        pass

    async def send_image(
        self,
        account_id: str,
        conversation_id: str,
        image_path: str
    ) -> SendResult:
        """
        发送图片消息

        参数:
            account_id: 账号 ID
            conversation_id: 会话 ID
            image_path: 图片文件路径

        返回:
            SendResult: 发送结果
        """
        pass

    async def send_video(
        self,
        account_id: str,
        conversation_id: str,
        video_path: str
    ) -> SendResult:
        """
        发送视频消息

        参数:
            account_id: 账号 ID
            conversation_id: 会话 ID
            video_path: 视频文件路径

        返回:
            SendResult: 发送结果
        """
        pass

    async def retry(self, message_id: str) -> SendResult:
        """
        重发消息

        参数:
            message_id: 本地消息 ID

        返回:
            SendResult: 发送结果
        """
        pass

    def get_status(self, message_id: str) -> SendStatus:
        """获取消息发送状态"""
        pass
```

---

### 2.5 批量发送器 (BatchSender)

```python
from dataclasses import dataclass
from datetime import datetime
from typing import List, Optional, Callable
from enum import Enum


class BatchTaskStatus(Enum):
    PENDING = "pending"
    RUNNING = "running"
    PAUSED = "paused"
    COMPLETED = "completed"
    CANCELLED = "cancelled"


class TargetStatus(Enum):
    PENDING = "pending"
    SENDING = "sending"
    SUCCESS = "success"
    FAILED = "failed"
    SKIPPED = "skipped"


@dataclass
class BatchTarget:
    conversation_id: str
    account_id: str
    user_nickname: str
    status: TargetStatus = TargetStatus.PENDING
    sent_at: Optional[datetime] = None
    error_message: Optional[str] = None


@dataclass
class BatchStatistics:
    total: int
    sent: int
    success: int
    failed: int
    pending: int


@dataclass
class BatchTask:
    task_id: str
    content: str
    targets: List[BatchTarget]
    status: BatchTaskStatus
    statistics: BatchStatistics
    created_at: datetime
    started_at: Optional[datetime] = None
    finished_at: Optional[datetime] = None


class BatchSender:
    """批量发送器接口"""

    async def create_task(
        self,
        content: str,
        targets: List[dict]
    ) -> BatchTask:
        """
        创建批量发送任务

        参数:
            content: 消息内容（支持模板变量）
            targets: 目标列表 [{conversation_id, account_id, user_nickname}]

        返回:
            BatchTask: 任务对象
        """
        pass

    async def start_task(self, task_id: str) -> None:
        """开始执行任务"""
        pass

    async def pause_task(self, task_id: str) -> None:
        """暂停任务"""
        pass

    async def resume_task(self, task_id: str) -> None:
        """恢复任务"""
        pass

    async def cancel_task(self, task_id: str) -> None:
        """取消任务"""
        pass

    def get_task(self, task_id: str) -> Optional[BatchTask]:
        """获取任务详情"""
        pass

    def on_progress(
        self,
        callback: Callable[[str, BatchStatistics], None]
    ) -> None:
        """
        注册进度回调

        参数:
            callback: 回调函数 (task_id, statistics)
        """
        pass

    def on_complete(
        self,
        callback: Callable[[str, BatchTask], None]
    ) -> None:
        """注册完成回调"""
        pass
```

---

### 2.6 自动回复服务 (AutoReplyService)

```python
from dataclasses import dataclass
from datetime import datetime
from typing import List, Optional
from enum import Enum


class MatchType(Enum):
    EXACT = "exact"
    CONTAINS = "contains"
    REGEX = "regex"


@dataclass
class AutoReplyRule:
    id: str
    name: str
    enabled: bool
    priority: int
    match_type: MatchType
    keywords: List[str]
    replies: List[str]
    cooldown_minutes: int
    accounts: List[str]  # 空=全部账号
    created_at: datetime
    updated_at: datetime


@dataclass
class TriggerLog:
    id: str
    rule_id: str
    rule_name: str
    account_id: str
    user_id: str
    user_nickname: str
    original_message: str
    reply_content: str
    send_status: str
    triggered_at: datetime


class AutoReplyService:
    """自动回复服务接口"""

    # 规则管理
    async def create_rule(self, rule: AutoReplyRule) -> str:
        """创建规则，返回规则 ID"""
        pass

    async def update_rule(self, rule_id: str, rule: AutoReplyRule) -> None:
        """更新规则"""
        pass

    async def delete_rule(self, rule_id: str) -> None:
        """删除规则"""
        pass

    async def get_rules(self) -> List[AutoReplyRule]:
        """获取所有规则"""
        pass

    async def enable_rule(self, rule_id: str, enabled: bool) -> None:
        """启用/禁用规则"""
        pass

    async def reorder_rules(self, rule_ids: List[str]) -> None:
        """重新排序规则"""
        pass

    # 消息处理
    async def process_message(
        self,
        account_id: str,
        user_id: str,
        user_nickname: str,
        message: str
    ) -> Optional[str]:
        """
        处理消息，返回回复内容（如果匹配）

        参数:
            account_id: 账号 ID
            user_id: 发送者 ID
            user_nickname: 发送者昵称
            message: 消息内容

        返回:
            Optional[str]: 匹配则返回回复内容，否则返回 None
        """
        pass

    # 日志查询
    async def get_trigger_logs(
        self,
        rule_id: Optional[str] = None,
        account_id: Optional[str] = None,
        start_time: Optional[datetime] = None,
        end_time: Optional[datetime] = None,
        page: int = 1,
        page_size: int = 50
    ) -> List[TriggerLog]:
        """查询触发日志"""
        pass

    async def get_statistics(self) -> dict:
        """获取统计数据"""
        pass

    # 全局开关
    async def set_global_enabled(self, enabled: bool) -> None:
        """设置全局开关"""
        pass

    async def is_global_enabled(self) -> bool:
        """获取全局开关状态"""
        pass
```

---

### 2.7 频率限制器 (RateLimiter)

```python
class RateLimiter:
    """频率限制器接口"""

    def __init__(
        self,
        max_requests: int = 10,
        window_seconds: int = 60,
        min_interval: float = 3.0,
        max_interval: float = 8.0
    ):
        """
        初始化频率限制器

        参数:
            max_requests: 窗口内最大请求数
            window_seconds: 时间窗口（秒）
            min_interval: 最小间隔（秒）
            max_interval: 最大间隔（秒）
        """
        pass

    async def acquire(self, account_id: str) -> None:
        """
        获取发送许可

        参数:
            account_id: 账号 ID

        说明:
            - 如果未超限，添加随机延迟后返回
            - 如果已超限，等待直到可以发送
        """
        pass

    def get_wait_time(self, account_id: str) -> float:
        """
        获取需要等待的时间

        参数:
            account_id: 账号 ID

        返回:
            float: 需要等待的秒数，0 表示可立即发送
        """
        pass

    def get_remaining_quota(self, account_id: str) -> int:
        """
        获取剩余配额

        参数:
            account_id: 账号 ID

        返回:
            int: 当前窗口内剩余可发送数量
        """
        pass

    def reset(self, account_id: str) -> None:
        """重置账号的限制计数"""
        pass
```

---

### 2.8 消息历史存储 (MessageHistoryStorage)

```python
from dataclasses import dataclass
from datetime import datetime
from typing import List, Optional, Tuple
from enum import Enum


class ExportFormat(Enum):
    CSV = "csv"
    JSON = "json"
    TXT = "txt"


@dataclass
class StoredMessage:
    id: int
    msg_id: str
    conversation_id: str
    account_id: str
    sender_id: str
    sender_nickname: str
    is_self: bool
    content: str
    msg_type: MessageType
    media_url: Optional[str]
    create_time: datetime
    stored_at: datetime


@dataclass
class SearchResult:
    messages: List[StoredMessage]
    total_count: int
    page: int
    page_size: int
    keyword: str


@dataclass
class StorageStatistics:
    total_messages: int
    database_size_bytes: int
    accounts_count: int
    conversations_count: int
    date_range: Tuple[datetime, datetime]


class MessageHistoryStorage:
    """消息历史存储接口"""

    async def store_message(self, message: Message) -> None:
        """存储单条消息"""
        pass

    async def store_messages_batch(self, messages: List[Message]) -> None:
        """批量存储消息"""
        pass

    async def get_conversation_history(
        self,
        conversation_id: str,
        page: int = 1,
        page_size: int = 50
    ) -> List[StoredMessage]:
        """获取会话历史"""
        pass

    async def search_messages(
        self,
        keyword: str,
        account_id: Optional[str] = None,
        user_id: Optional[str] = None,
        start_time: Optional[datetime] = None,
        end_time: Optional[datetime] = None,
        page: int = 1,
        page_size: int = 50
    ) -> SearchResult:
        """搜索消息"""
        pass

    async def export_messages(
        self,
        format: ExportFormat,
        output_path: str,
        account_id: Optional[str] = None,
        start_time: Optional[datetime] = None,
        end_time: Optional[datetime] = None
    ) -> None:
        """导出消息"""
        pass

    async def cleanup_messages(
        self,
        before_date: Optional[datetime] = None,
        account_id: Optional[str] = None,
        user_id: Optional[str] = None
    ) -> int:
        """清理消息，返回删除数量"""
        pass

    async def get_statistics(self) -> StorageStatistics:
        """获取存储统计"""
        pass
```

---

### 2.9 签名服务 (SignatureService)

```python
class SignatureService:
    """签名服务接口 - RPC 调用浏览器执行签名"""

    async def init(self) -> None:
        """
        初始化签名服务

        说明:
            - 启动后台浏览器
            - 加载抖音页面以获取签名函数
        """
        pass

    async def get_signature(
        self,
        url: str,
        params: dict,
        user_agent: str
    ) -> dict:
        """
        获取签名参数

        参数:
            url: 请求 URL
            params: 请求参数
            user_agent: User-Agent

        返回:
            dict: 包含 X-Bogus, a_bogus 等签名参数
        """
        pass

    async def refresh(self) -> None:
        """刷新签名环境（Cookie 更新后调用）"""
        pass

    async def close(self) -> None:
        """关闭服务"""
        pass

    @property
    def is_ready(self) -> bool:
        """签名服务是否就绪"""
        pass
```

---

## 3. 错误码定义

```python
class ErrorCode(Enum):
    """系统错误码"""

    # 通用错误 (1xxx)
    UNKNOWN_ERROR = 1000
    NETWORK_ERROR = 1001
    TIMEOUT_ERROR = 1002

    # Cookie/账号错误 (2xxx)
    INVALID_COOKIE = 2001
    COOKIE_EXPIRED = 2002
    ACCOUNT_NOT_FOUND = 2003
    ACCOUNT_EXISTS = 2004

    # 消息发送错误 (3xxx)
    SEND_FAILED = 3001
    RATE_LIMITED = 3002
    CONTENT_BLOCKED = 3003
    USER_RESTRICTED = 3004

    # 签名错误 (4xxx)
    SIGNATURE_FAILED = 4001
    SIGNATURE_EXPIRED = 4002

    # 存储错误 (5xxx)
    DATABASE_ERROR = 5001
    ENCRYPTION_ERROR = 5002
```

---

## 4. 事件定义

```python
class EventType(Enum):
    """系统事件类型"""

    # 账号事件
    ACCOUNT_ADDED = "account.added"
    ACCOUNT_REMOVED = "account.removed"
    ACCOUNT_EXPIRED = "account.expired"
    ACCOUNT_SWITCHED = "account.switched"

    # 消息事件
    MESSAGE_RECEIVED = "message.received"
    MESSAGE_SENT = "message.sent"
    MESSAGE_FAILED = "message.failed"

    # 批量任务事件
    BATCH_STARTED = "batch.started"
    BATCH_PROGRESS = "batch.progress"
    BATCH_COMPLETED = "batch.completed"
    BATCH_CANCELLED = "batch.cancelled"

    # 自动回复事件
    AUTO_REPLY_TRIGGERED = "auto_reply.triggered"
    AUTO_REPLY_SENT = "auto_reply.sent"
    AUTO_REPLY_FAILED = "auto_reply.failed"


@dataclass
class Event:
    type: EventType
    data: dict
    timestamp: datetime
```

---

*文档结束*
