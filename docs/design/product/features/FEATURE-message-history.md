# 消息历史存储 - Feature PRD

> 更新日期：2026-01-07 | 版本：1.0
> 依赖：私信聚合查看

---

## 1. 功能概述

消息历史存储功能将聊天记录保存到本地数据库，便于回溯查看、搜索和导出分析。系统自动同步新消息，支持全文搜索和数据导出。

## 2. 用户故事

| 角色 | 故事 | 验收标准 |
|------|------|----------|
| 运营者 | 我想保存所有聊天记录，防止丢失 | 自动存储，断网也能查看历史 |
| 运营者 | 我想搜索以前的聊天内容 | 支持关键词搜索 |
| 运营者 | 我想导出聊天记录做分析 | 支持 CSV/JSON 导出 |
| 运营者 | 我想清理过期的聊天记录 | 支持按时间清理 |
| 运营者 | 我想知道存储了多少数据 | 显示存储统计 |

## 3. 核心流程

### 3.1 消息存储流程

```
┌─────────────────────────────────────────────────────────────────┐
│                      消息存储流程                                 │
└─────────────────────────────────────────────────────────────────┘

              新消息到达
                  │
                  ▼
         ┌─────────────────┐
         │  解析消息结构    │
         └────────┬────────┘
                  │
                  ▼
         ┌─────────────────┐
         │  检查是否已存储  │
         │  (去重 by msg_id)│
         └────────┬────────┘
                  │
           ┌──────┴──────┐
           ▼             ▼
       [已存在]       [不存在]
           │             │
           ▼             ▼
        跳过          存储到 SQLite
                         │
                         ▼
                    更新索引
                    (全文搜索)
```

### 3.2 搜索流程

```
┌─────────────────────────────────────────────────────────────────┐
│                      搜索流程                                    │
└─────────────────────────────────────────────────────────────────┘

用户输入关键词
      │
      ▼
┌─────────────────┐
│  解析搜索条件    │
│  - 关键词        │
│  - 时间范围      │
│  - 账号/用户     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  构建 SQL 查询   │
│  (FTS5 全文搜索) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   执行查询       │
│   分页返回       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  高亮关键词      │
│  返回结果        │
└─────────────────┘
```

## 4. 详细功能规格

### 4.1 自动存储

| 项目 | 规格 |
|------|------|
| 触发时机 | 收到新消息、发送消息成功 |
| 存储内容 | 消息 ID、内容、类型、时间、发送者、所属会话 |
| 去重方式 | 基于 msg_id 去重 |
| 存储位置 | 本地 SQLite 数据库 |

### 4.2 历史浏览

| 项目 | 规格 |
|------|------|
| 排序方式 | 按时间倒序 |
| 分页加载 | 每页 50 条 |
| 加载方式 | 向上滚动加载更多 |
| 时间分隔 | 每天显示日期分隔线 |

### 4.3 搜索功能

| 项目 | 规格 |
|------|------|
| 搜索方式 | 全文搜索 (FTS5) |
| 搜索范围 | 消息内容 |
| 筛选条件 | 账号、用户、时间范围 |
| 结果高亮 | 关键词高亮显示 |
| 结果排序 | 按时间倒序 |

### 4.4 导出功能

| 格式 | 说明 |
|------|------|
| CSV | 表格格式，Excel 可打开 |
| JSON | 结构化数据，便于程序处理 |
| TXT | 纯文本，便于阅读 |

**导出字段**：

| 字段 | 说明 |
|------|------|
| 时间 | 消息发送时间 |
| 账号 | 使用的抖音账号 |
| 对方 | 对方昵称 |
| 方向 | 收到/发出 |
| 类型 | 文本/图片/视频 |
| 内容 | 消息内容 |

### 4.5 清理功能

| 清理选项 | 说明 |
|----------|------|
| 按时间 | 删除 N 天前的记录 |
| 按账号 | 删除指定账号的记录 |
| 按用户 | 删除与指定用户的记录 |
| 全部清空 | 清空所有记录（需二次确认）|

### 4.6 存储统计

| 统计项 | 说明 |
|--------|------|
| 总消息数 | 存储的消息总数 |
| 数据库大小 | SQLite 文件大小 |
| 各账号消息数 | 按账号统计 |
| 时间分布 | 按月统计趋势 |

## 5. 数据库设计

### 5.1 表结构

```sql
-- 消息表
CREATE TABLE messages (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    msg_id TEXT UNIQUE NOT NULL,          -- 抖音消息 ID
    conversation_id TEXT NOT NULL,         -- 会话 ID
    account_id TEXT NOT NULL,              -- 所属账号 ID
    sender_id TEXT NOT NULL,               -- 发送者 ID
    sender_nickname TEXT,                  -- 发送者昵称
    is_self INTEGER DEFAULT 0,             -- 是否自己发送
    content TEXT,                          -- 消息内容
    msg_type INTEGER DEFAULT 1,            -- 消息类型
    media_url TEXT,                        -- 媒体 URL（图片/视频）
    create_time INTEGER NOT NULL,          -- 创建时间（时间戳）
    stored_at INTEGER DEFAULT (strftime('%s', 'now'))  -- 存储时间
);

-- 索引
CREATE INDEX idx_messages_conversation ON messages(conversation_id);
CREATE INDEX idx_messages_account ON messages(account_id);
CREATE INDEX idx_messages_time ON messages(create_time DESC);
CREATE INDEX idx_messages_sender ON messages(sender_id);

-- 全文搜索虚拟表
CREATE VIRTUAL TABLE messages_fts USING fts5(
    content,
    content='messages',
    content_rowid='id'
);

-- 触发器：同步全文索引
CREATE TRIGGER messages_ai AFTER INSERT ON messages BEGIN
    INSERT INTO messages_fts(rowid, content) VALUES (new.id, new.content);
END;

CREATE TRIGGER messages_ad AFTER DELETE ON messages BEGIN
    INSERT INTO messages_fts(messages_fts, rowid, content) VALUES('delete', old.id, old.content);
END;
```

### 5.2 会话缓存表

```sql
-- 会话缓存（提高查询性能）
CREATE TABLE conversation_cache (
    conversation_id TEXT PRIMARY KEY,
    account_id TEXT NOT NULL,
    user_id TEXT NOT NULL,
    user_nickname TEXT,
    user_avatar_url TEXT,
    last_message_id TEXT,
    last_message_time INTEGER,
    message_count INTEGER DEFAULT 0,
    updated_at INTEGER DEFAULT (strftime('%s', 'now'))
);

CREATE INDEX idx_conversation_account ON conversation_cache(account_id);
CREATE INDEX idx_conversation_time ON conversation_cache(last_message_time DESC);
```

## 6. 数据结构

```python
@dataclass
class StoredMessage:
    id: int                         # 本地 ID
    msg_id: str                     # 抖音消息 ID
    conversation_id: str            # 会话 ID
    account_id: str                 # 账号 ID
    sender_id: str                  # 发送者 ID
    sender_nickname: str            # 发送者昵称
    is_self: bool                   # 是否自己发送
    content: str                    # 消息内容
    msg_type: MessageType           # 消息类型
    media_url: Optional[str]        # 媒体 URL
    create_time: datetime           # 创建时间
    stored_at: datetime             # 存储时间

@dataclass
class SearchResult:
    messages: List[StoredMessage]   # 搜索结果
    total_count: int                # 总匹配数
    page: int                       # 当前页
    page_size: int                  # 每页数量
    keyword: str                    # 搜索关键词

@dataclass
class StorageStatistics:
    total_messages: int             # 总消息数
    database_size_bytes: int        # 数据库大小
    accounts_count: int             # 账号数
    conversations_count: int        # 会话数
    date_range: Tuple[datetime, datetime]  # 时间范围
```

## 7. 接口设计

```python
class MessageHistoryStorage:
    """消息历史存储"""

    async def store_message(self, message: Message) -> None:
        """存储消息"""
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
        account_id: Optional[str] = None,
        start_time: Optional[datetime] = None,
        end_time: Optional[datetime] = None,
        output_path: str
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

## 8. UI 设计

### 8.1 搜索界面

```
┌─────────────────────────────────────────────────────────────────┐
│  消息历史搜索                                                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────┐       │
│  │ 🔍 搜索关键词...                                     │ 搜索 │
│  └─────────────────────────────────────────────────────┘       │
│                                                                 │
│  筛选: [全部账号 ▾] [全部用户 ▾] [时间范围 ▾]                    │
│                                                                 │
│  搜索结果: 共 23 条                                              │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ 用户A → 张三 (账号)                         2026-01-05 │   │
│  │ ...请问这个【商品】还有吗？                              │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ 张三 (账号) → 用户A                         2026-01-05 │   │
│  │ 有的，这个【商品】现在有活动...                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ 用户B → 李四 (账号)                         2026-01-03 │   │
│  │ 这个【商品】怎么样？                                     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│                        [ 1 ] [ 2 ] [ 3 ] ... [ 加载更多 ]       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 8.2 存储管理界面

```
┌─────────────────────────────────────────────────────────────────┐
│  消息存储管理                                                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  存储统计                                                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                                                         │   │
│  │  📊 总消息数: 12,345 条                                  │   │
│  │  💾 数据库大小: 45.6 MB                                  │   │
│  │  📅 时间范围: 2025-10-01 ~ 2026-01-07                   │   │
│  │                                                         │   │
│  │  按账号统计:                                             │   │
│  │  ├─ 张三: 5,432 条                                      │   │
│  │  ├─ 李四: 4,213 条                                      │   │
│  │  └─ 王五: 2,700 条                                      │   │
│  │                                                         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  数据操作                                                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                                                         │   │
│  │  [ 导出全部 ]  [ 导出选中账号 ]  [ 导出时间范围 ]          │   │
│  │                                                         │   │
│  │  导出格式: ○ CSV  ○ JSON  ○ TXT                         │   │
│  │                                                         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  清理数据                                                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                                                         │   │
│  │  删除 [ 30 ] 天前的消息          [ 预览 ] [ 执行删除 ]    │   │
│  │                                                         │   │
│  │  ⚠️ 删除后无法恢复，请谨慎操作                            │   │
│  │                                                         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## 9. 性能优化

### 9.1 数据库优化

| 优化项 | 方式 |
|--------|------|
| 批量插入 | 使用事务批量插入 |
| 索引优化 | 为常用查询字段建索引 |
| 分页查询 | 使用 LIMIT OFFSET |
| 全文搜索 | 使用 FTS5 扩展 |

### 9.2 存储策略

| 策略 | 说明 |
|------|------|
| 增量同步 | 只同步新消息 |
| 去重检查 | 基于 msg_id 去重 |
| 定期 VACUUM | 每周清理碎片 |

## 10. 验收标准

| 测试场景 | 预期结果 | 优先级 |
|----------|----------|--------|
| 新消息自动存储 | 收到消息后立即存储 | P0 |
| 消息去重 | 相同 msg_id 不重复存储 | P0 |
| 历史记录浏览 | 分页加载，按时间排序 | P0 |
| 关键词搜索 | 100ms 内返回结果 | P0 |
| 搜索结果高亮 | 关键词正确高亮 | P1 |
| 导出 CSV | 正确导出，Excel 可打开 | P0 |
| 导出 JSON | 格式正确，可解析 | P0 |
| 按时间清理 | 正确删除指定时间前记录 | P0 |
| 存储 10 万条消息 | 搜索响应 < 500ms | P1 |
| 断网后查看历史 | 正常显示本地缓存 | P0 |

---

*文档结束*
