# Cookie 提取 - Feature PRD

> 更新日期：2026-01-07 | 版本：1.0
> 依赖：无（基础功能）
> 被依赖：多账号管理

---

## 1. 功能概述

Cookie 提取是整个系统的基础功能，通过 Playwright 控制浏览器，让用户扫码登录抖音，自动提取登录后的 Cookie 凭证，供后续 API 调用使用。

## 2. 用户故事

| 角色 | 故事 | 验收标准 |
|------|------|----------|
| 运营者 | 我想通过扫码快速获取抖音账号的登录凭证 | 扫码后 10 秒内自动提取 Cookie |
| 运营者 | 我想看到提取进度，知道当前状态 | 显示"等待扫码"、"登录成功"、"提取完成"状态 |
| 运营者 | 我想复制 Cookie 字符串用于导入 | 提供一键复制功能 |

## 3. 核心流程

```
┌─────────────────────────────────────────────────────────────────┐
│                      Cookie 提取流程                             │
└─────────────────────────────────────────────────────────────────┘

用户                    系统                         抖音
 │                       │                            │
 │  1. 点击"提取Cookie"   │                            │
 │ ─────────────────────>│                            │
 │                       │                            │
 │                       │  2. 启动 Playwright 浏览器  │
 │                       │ ──────────────────────────>│
 │                       │                            │
 │                       │  3. 加载抖音登录页           │
 │                       │ ──────────────────────────>│
 │                       │                            │
 │  4. 显示二维码         │<─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─│
 │<─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─│                            │
 │                       │                            │
 │  5. 使用抖音App扫码    │                            │
 │ ═══════════════════════════════════════════════════>│
 │                       │                            │
 │                       │  6. 检测登录成功（页面跳转） │
 │                       │<─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─│
 │                       │                            │
 │                       │  7. 提取所有 Cookie         │
 │                       │ ──────────────────────────>│
 │                       │                            │
 │                       │  8. 筛选关键 Cookie         │
 │                       │<─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─│
 │                       │                            │
 │  9. 显示提取结果       │                            │
 │<─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─│                            │
 │                       │                            │
 │  10. 验证 Cookie 有效性│                            │
 │ ─────────────────────>│ ──────────────────────────>│
 │                       │                            │
 │  11. 显示验证结果      │<─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─│
 │<─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─│                            │
 │                       │                            │
```

## 4. 详细功能规格

### 4.1 启动浏览器

| 项目 | 规格 |
|------|------|
| 浏览器 | Chromium (Playwright 内置) |
| 模式 | 非无头模式 (headless=False)，用户需看到二维码 |
| 反检测 | 禁用 AutomationControlled 标志 |
| User-Agent | 模拟真实 Windows Chrome |
| 窗口大小 | 1280 × 800 |

### 4.2 加载登录页

| 项目 | 规格 |
|------|------|
| 目标 URL | `https://www.douyin.com` |
| 超时时间 | 30 秒 |
| 重试策略 | 失败后自动重试 3 次 |

### 4.3 等待扫码登录

| 项目 | 规格 |
|------|------|
| 检测方式 | 等待用户头像元素出现 `[data-e2e="user-info"]` |
| 超时时间 | 120 秒（2 分钟） |
| 状态提示 | 实时显示剩余时间 |

### 4.4 提取 Cookie

**关键 Cookie 字段：**

| Cookie 名 | 用途 | 必需 |
|-----------|------|------|
| `sessionid` | 用户会话标识 | ✅ 必需 |
| `sessionid_ss` | 会话标识（备用） | ✅ 必需 |
| `passport_csrf_token` | CSRF 防护 token | ✅ 必需 |
| `ttwid` | 设备/浏览器指纹 | ✅ 必需 |
| `msToken` | 请求签名用 | ⚠️ 可选 |
| `odin_tt` | 设备标识 | ⚠️ 可选 |
| `s_v_web_id` | 访客 ID | ⚠️ 可选 |
| `sid_tt` | 会话 ID | ⚠️ 可选 |
| `uid_tt` | 用户 ID | ⚠️ 可选 |

### 4.5 格式化输出

**输出格式：**

```json
{
  "cookies": {
    "sessionid": "xxx",
    "sessionid_ss": "xxx",
    "passport_csrf_token": "xxx",
    "ttwid": "xxx",
    "msToken": "xxx"
  },
  "cookie_string": "sessionid=xxx; sessionid_ss=xxx; ...",
  "extracted_at": "2026-01-07T12:00:00Z",
  "expires_hint": "Cookie 有效期约 7-30 天"
}
```

### 4.6 验证 Cookie 有效性

| 项目 | 规格 |
|------|------|
| 验证 API | `https://www.douyin.com/aweme/v1/web/user/profile/self/` |
| 验证标准 | 返回用户信息则有效 |
| 提取信息 | 用户昵称、头像、抖音号 |

## 5. 接口设计

### 5.1 内部模块接口

```python
class CookieExtractor:
    """Cookie 提取器"""

    async def start_extraction(self) -> None:
        """启动提取流程"""
        pass

    async def wait_for_login(self, timeout: int = 120) -> bool:
        """等待用户扫码登录"""
        pass

    async def extract_cookies(self) -> Dict[str, str]:
        """提取 Cookie"""
        pass

    async def validate_cookies(self, cookies: Dict[str, str]) -> UserInfo:
        """验证 Cookie 有效性并返回用户信息"""
        pass

    def format_cookie_string(self, cookies: Dict[str, str]) -> str:
        """格式化为 Cookie 字符串"""
        pass

    async def close(self) -> None:
        """关闭浏览器"""
        pass
```

### 5.2 事件回调

```python
class ExtractorCallback:
    """提取器回调接口"""

    def on_browser_started(self) -> None:
        """浏览器启动"""
        pass

    def on_qrcode_ready(self) -> None:
        """二维码已显示，等待扫码"""
        pass

    def on_login_success(self) -> None:
        """登录成功"""
        pass

    def on_extraction_complete(self, result: ExtractionResult) -> None:
        """提取完成"""
        pass

    def on_error(self, error: Exception) -> None:
        """发生错误"""
        pass
```

## 6. 数据结构

### 6.1 提取结果

```python
@dataclass
class ExtractionResult:
    success: bool                    # 是否成功
    cookies: Dict[str, str]          # Cookie 键值对
    cookie_string: str               # Cookie 字符串
    user_info: Optional[UserInfo]    # 用户信息（验证成功时）
    extracted_at: datetime           # 提取时间
    error_message: Optional[str]     # 错误信息（失败时）

@dataclass
class UserInfo:
    user_id: str                     # 用户 ID
    nickname: str                    # 昵称
    avatar_url: str                  # 头像 URL
    douyin_id: str                   # 抖音号
```

## 7. 异常处理

| 异常场景 | 处理方式 | 用户提示 |
|----------|----------|----------|
| 浏览器启动失败 | 检查依赖，重试 | "浏览器启动失败，请检查系统环境" |
| 页面加载超时 | 重试 3 次 | "网络连接超时，请检查网络" |
| 扫码超时 | 提供重新开始选项 | "扫码超时，请点击重新开始" |
| 登录检测失败 | 使用备用检测方式 | - |
| Cookie 提取失败 | 显示错误详情 | "Cookie 提取失败：{具体原因}" |
| Cookie 验证失败 | 允许继续但标记 | "Cookie 可能已失效，建议重新提取" |

## 8. UI 交互

### 8.1 界面状态

```
┌─────────────────────────────────────────────────────────────┐
│                    Cookie 提取工具                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  状态：🟢 等待扫码                                           │
│                                                             │
│  ┌─────────────────────────────────────┐                   │
│  │                                     │                   │
│  │         [抖音登录二维码]              │                   │
│  │                                     │                   │
│  │         (浏览器窗口预览)              │                   │
│  │                                     │                   │
│  └─────────────────────────────────────┘                   │
│                                                             │
│  剩余时间：1:45                                              │
│                                                             │
│  提示：请使用抖音 App 扫描二维码登录                           │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│  [ 取消 ]                              [ 重新开始 ]          │
└─────────────────────────────────────────────────────────────┘
```

### 8.2 提取成功状态

```
┌─────────────────────────────────────────────────────────────┐
│                    Cookie 提取工具                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  状态：✅ 提取成功                                           │
│                                                             │
│  用户信息：                                                  │
│  ┌──────┐                                                  │
│  │ 头像 │  昵称：张三                                        │
│  └──────┘  抖音号：zhangsan123                              │
│                                                             │
│  Cookie 预览：                                               │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ sessionid: abc123...                                 │   │
│  │ ttwid: def456...                                     │   │
│  │ passport_csrf_token: ghi789...                       │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│  [ 复制 Cookie ]    [ 导入到账号管理 ]    [ 重新提取 ]         │
└─────────────────────────────────────────────────────────────┘
```

## 9. 验收标准

| 测试场景 | 预期结果 | 优先级 |
|----------|----------|--------|
| 正常扫码登录 | 60 秒内完成提取，显示用户信息 | P0 |
| 扫码超时 | 120 秒后显示超时提示，可重新开始 | P0 |
| 网络中断 | 显示网络错误提示，可重试 | P0 |
| 用户取消 | 正确关闭浏览器，返回初始状态 | P1 |
| Cookie 验证成功 | 显示用户昵称和头像 | P1 |
| Cookie 验证失败 | 显示警告但允许继续 | P1 |
| 复制 Cookie | 正确复制到剪贴板 | P0 |
| 导入账号管理 | 跳转到账号管理并预填充 | P1 |

## 10. 技术实现要点

### 10.1 反检测配置

```python
# Playwright 启动配置
browser = await playwright.chromium.launch(
    headless=False,
    args=[
        '--disable-blink-features=AutomationControlled',
        '--disable-infobars',
        '--no-sandbox',
    ]
)

context = await browser.new_context(
    user_agent='Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36',
    viewport={'width': 1280, 'height': 800},
    locale='zh-CN',
)
```

### 10.2 登录检测方式

```python
# 主要检测方式
await page.wait_for_selector('[data-e2e="user-info"]', timeout=120000)

# 备用检测方式
await page.wait_for_url('**/user/**', timeout=120000)
# 或检测 Cookie 变化
```

---

*文档结束*
