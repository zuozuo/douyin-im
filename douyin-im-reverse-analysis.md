# 抖音聚合私信系统 - 逆向分析报告

> **分析日期**: 2026-01-07
> **目标文件**: `/Users/yonghuizuo/Downloads/抖音聚合私信系统/`
> **分析目的**: 理解系统实现原理，为自主开发提供参考

---

## 目录

1. [系统概述](#1-系统概述)
2. [文件结构分析](#2-文件结构分析)
3. [Cookie 提取工具逆向](#3-cookie-提取工具逆向)
4. [聚合私信主程序逆向](#4-聚合私信主程序逆向)
5. [抖音 API 端点分析](#5-抖音-api-端点分析)
6. [技术实现方案](#6-技术实现方案)
7. [安全与风控分析](#7-安全与风控分析)

---

## 1. 系统概述

### 1.1 功能简介

抖音聚合私信系统是一个第三方工具，主要功能：

- **多账号管理**: 同时管理多个抖音账号
- **Cookie 提取**: 通过扫码登录获取账号凭证
- **私信聚合**: 统一界面收发多账号私信
- **批量操作**: 支持批量发送消息

### 1.2 系统架构

```
┌────────────────────────────────────────────────────────────────────┐
│                        整体架构                                     │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  ┌─────────────────────────┐    ┌─────────────────────────────┐   │
│  │   CK 提取工具 (Go)      │    │   聚合私信主程序 (Python)    │   │
│  │                         │    │                             │   │
│  │  ┌───────────────────┐  │    │  ┌───────────────────────┐  │   │
│  │  │  Wails + WebView2 │  │    │  │   Nuitka 编译        │  │   │
│  │  └───────────────────┘  │    │  └───────────────────────┘  │   │
│  │           │             │    │             │               │   │
│  │  ┌───────────────────┐  │    │  ┌───────────────────────┐  │   │
│  │  │     chromedp      │  │    │  │  requests/aiohttp    │  │   │
│  │  │  (CDP Protocol)   │  │    │  │  (HTTP 客户端)        │  │   │
│  │  └───────────────────┘  │    │  └───────────────────────┘  │   │
│  │           │             │    │             │               │   │
│  │           ▼             │    │             ▼               │   │
│  │  ┌───────────────────┐  │    │  ┌───────────────────────┐  │   │
│  │  │  提取登录 Cookie  │──┼────┼─▶│  调用抖音私信 API     │  │   │
│  │  └───────────────────┘  │    │  └───────────────────────┘  │   │
│  │                         │    │                             │   │
│  └─────────────────────────┘    └─────────────────────────────┘   │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

### 1.3 工作流程

```
用户操作流程:

1. Cookie 提取
   ├─ 启动 CK 提取工具
   ├─ 内嵌浏览器加载抖音登录页
   ├─ 用户扫码登录
   ├─ 工具拦截并提取 Cookie
   └─ 导出凭证字符串

2. 导入账号
   ├─ 打开聚合私信主程序
   ├─ 进入账号管理
   ├─ 粘贴 Cookie 字符串
   └─ 保存账号信息

3. 使用私信功能
   ├─ 选择账号
   ├─ 查看会话列表
   ├─ 收发私信消息
   └─ 批量操作（可选）
```

---

## 2. 文件结构分析

### 2.1 目录结构

```
抖音聚合私信系统/
├── 使用教程.txt                    # 使用说明
├── 聚合私信1.06.exe                # 主程序 (22MB, Nuitka 打包的 Python)
├── follow_errors.log               # 错误日志
├── decoded_images/                 # 解码图片目录
└── 第1步：Cookie提取工具/
    ├── CK提取标准版版（推荐使用！！！）.exe   # 推荐工具 (12MB, Go + Wails)
    ├── CK提取pay版（非必要禁止打开）.exe     # 备用工具 (有掉号风险)
    └── browser/                              # 内嵌 Chromium 浏览器
        ├── chrome.exe                        # Chromium 主程序
        ├── chrome_proxy.exe                  # 代理程序
        ├── 133.0.6943.127/                   # Chromium 版本目录
        └── Dictionaries/                     # 字典文件
```

### 2.2 文件类型识别

| 文件 | 类型 | 大小 | 打包工具 | 原始语言 |
|------|------|------|----------|----------|
| 聚合私信1.06.exe | PE32+ (64-bit GUI) | 22 MB | Nuitka Onefile | Python |
| CK提取标准版.exe | PE32+ (64-bit GUI) | 12 MB | Go 编译 | Go + Wails |
| browser/chrome.exe | PE32+ (64-bit) | 3.1 MB | - | Chromium 133 |

---

## 3. Cookie 提取工具逆向

### 3.1 技术栈识别

通过 `strings` 命令分析二进制文件，发现以下关键信息：

**框架和库:**

```
github.com/wailsapp/go-webview2     # Wails v2 桌面框架
github.com/chromedp/chromedp        # Chrome DevTools Protocol 客户端
github.com/chromedp/cdproto         # CDP 协议定义
github.com/gobwas/ws                # WebSocket 库
github.com/google/uuid              # UUID 生成
github.com/go-ole/go-ole            # Windows COM 接口
```

**技术栈总结:**

| 项目 | 技术 |
|------|------|
| 语言 | Go |
| UI 框架 | Wails v2 |
| 浏览器内核 | WebView2 (Edge Chromium) |
| 浏览器控制 | chromedp (CDP Protocol) |
| 数据格式 | JSON |

### 3.2 发现的抖音 URL

从二进制中提取的抖音相关 URL：

```
https://douyin.com                                    # 主站
https://www.douyin.com                                # 主站 (www)
https://t.douyin.com                                  # 短链跳转服务
https://sso.douyin.com                                # SSO 单点登录
https://www.douyin.com/pay                            # 支付页面
https://www.douyin.com/user/self                      # 当前用户信息
https://creator.douyin.com                            # 创作者平台
https://creator.douyin.com/aweme/v1/creator/user/info/ # 创作者 API
```

### 3.3 Cookie 字段

发现的关键 Cookie 字段名：

```
douyin_unique_id          # 用户唯一标识
douyin_user_verify_info   # 用户验证信息
```

### 3.4 工作原理

```
┌─────────────────────────────────────────────────────────────────┐
│                    CK 提取工具工作原理                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. 启动阶段                                                    │
│     ├─ Wails 初始化 WebView2 组件                               │
│     ├─ 加载内嵌 Chromium (browser/chrome.exe)                   │
│     └─ 建立 CDP (Chrome DevTools Protocol) 连接                 │
│                                                                 │
│  2. 登录阶段                                                    │
│     ├─ 导航到 https://www.douyin.com 或 SSO 页面                │
│     ├─ 显示登录二维码                                           │
│     ├─ 用户使用抖音 App 扫码                                    │
│     └─ 等待页面跳转（登录成功标志）                              │
│                                                                 │
│  3. 提取阶段                                                    │
│     ├─ 通过 CDP Network.getCookies() 获取所有 Cookie            │
│     ├─ 筛选关键 Cookie (sessionid, ttwid, msToken 等)           │
│     ├─ 格式化为字符串                                           │
│     └─ 显示给用户复制                                           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 3.5 CDP 协议调用示例

根据发现的 `cdproto` 包引用，推测使用了以下 CDP 命令：

```go
// 获取 Cookie
Network.getCookies()

// 监听网络请求
Network.enable()
Network.requestWillBeSent
Network.responseReceived

// 页面导航
Page.navigate()
Page.loadEventFired

// 执行 JavaScript
Runtime.evaluate()
```

---

## 4. 聚合私信主程序逆向

### 4.1 技术栈识别

**打包工具特征:**

```
NUITKA_ONEFILE_PARENT
NUITKA_ONEFILE_START
NUITKA_ONEFILE_DIRECTORY
NUITKA_ORIGINAL_ARGV0
```

**技术栈总结:**

| 项目 | 技术 |
|------|------|
| 语言 | Python |
| 打包工具 | Nuitka Onefile |
| 编译方式 | Python → C → 机器码 |

### 4.2 Nuitka 逆向难度分析

```
┌─────────────────────────────────────────────────────────────────┐
│                    逆向难度: ⭐⭐⭐⭐ (困难)                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Nuitka 特点:                                                   │
│  • Python 源码编译为 C 代码，再编译为机器码                       │
│  • 不保留 .pyc 字节码（无法用 uncompyle6 反编译）                 │
│  • 变量名/函数名在编译过程中可能被优化掉                          │
│  • Onefile 模式将所有依赖打包成单一可执行文件                     │
│                                                                 │
│  与其他打包工具对比:                                             │
│  ┌────────────────┬──────────────┬─────────────┬─────────────┐ │
│  │    打包工具    │   逆向难度   │   可恢复性  │   常用工具  │ │
│  ├────────────────┼──────────────┼─────────────┼─────────────┤ │
│  │  PyInstaller   │     低       │  完整 .pyc  │ pyinstxtrac │ │
│  │  py2exe        │     低       │  完整 .pyc  │ unpy2exe    │ │
│  │  cx_Freeze     │     低       │  完整 .pyc  │ -           │ │
│  │  Nuitka        │     高       │  仅机器码   │ IDA/Ghidra  │ │
│  └────────────────┴──────────────┴─────────────┴─────────────┘ │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 4.3 Nuitka Onefile 解包

Nuitka Onefile 运行时会解压到临时目录：

```
Windows 临时目录:
%TEMP%\onefile_<pid>_<随机数>\

解压后可能包含:
├── 主程序.exe          # 编译后的 C 代码
├── python3xx.dll       # Python 运行时
├── *.pyd               # Python 扩展模块
└── 资源文件
```

### 4.4 推测的功能模块

基于功能分析，主程序可能包含以下模块：

```python
# 推测的模块结构
聚合私信/
├── main.py                 # 主入口
├── ui/                     # UI 界面
│   ├── main_window.py      # 主窗口
│   ├── account_manager.py  # 账号管理
│   └── chat_view.py        # 聊天界面
├── api/                    # API 调用
│   ├── douyin_client.py    # 抖音 API 客户端
│   ├── auth.py             # 认证相关
│   └── message.py          # 私信接口
├── utils/                  # 工具函数
│   ├── sign.py             # 签名算法
│   └── crypto.py           # 加密解密
└── data/                   # 数据存储
    ├── accounts.db         # 账号数据库
    └── config.json         # 配置文件
```

---

## 5. 抖音 API 端点分析

### 5.1 API 架构

```
┌──────────────────────────────────────────────────────────────────┐
│                    抖音私信 API 架构                              │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  客户端                API Gateway              后端服务          │
│  ┌─────┐    HTTPS    ┌─────────────┐         ┌─────────────┐    │
│  │ App │ ──────────▶ │  签名验证   │ ──────▶ │  IM 服务    │    │
│  └─────┘             │  风控检测   │         └─────────────┘    │
│                      │  频率限制   │                             │
│                      └─────────────┘                             │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### 5.2 推测的 API 端点

基于抖音 Web 端分析，私信相关 API 可能包括：

| 接口 | 路径 | 方法 | 说明 |
|------|------|------|------|
| 会话列表 | `/aweme/v1/im/conversation/list/` | GET | 获取私信会话列表 |
| 消息列表 | `/aweme/v1/im/message/list/` | GET | 获取指定会话的消息 |
| 发送消息 | `/aweme/v1/im/message/send/` | POST | 发送私信消息 |
| 用户信息 | `/aweme/v1/user/profile/other/` | GET | 获取用户资料 |
| 关注列表 | `/aweme/v1/user/following/list/` | GET | 获取关注列表 |

### 5.3 关键 Cookie 字段

| Cookie 名 | 用途 | 重要性 |
|-----------|------|--------|
| `sessionid` | 用户会话标识 | ⭐⭐⭐⭐⭐ 最重要 |
| `sessionid_ss` | 会话标识（备用） | ⭐⭐⭐⭐ |
| `passport_csrf_token` | CSRF 防护 token | ⭐⭐⭐⭐ |
| `ttwid` | 设备/浏览器指纹 | ⭐⭐⭐⭐ |
| `msToken` | 请求签名用 | ⭐⭐⭐ |
| `odin_tt` | 设备标识 | ⭐⭐⭐ |
| `s_v_web_id` | 访客 ID | ⭐⭐ |

### 5.4 请求签名机制

抖音 API 使用多重签名机制防止爬虫：

```
┌─────────────────────────────────────────────────────────────────┐
│                    签名参数说明                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  X-Bogus                                                        │
│  ├─ 位置: URL 参数 或 请求头                                    │
│  ├─ 算法: WASM 加密，输入包括 URL、User-Agent、时间戳等          │
│  └─ 难度: ⭐⭐⭐⭐⭐ (需要逆向 WASM 或 RPC 调用)                  │
│                                                                 │
│  a_bogus                                                        │
│  ├─ 位置: URL 参数                                              │
│  ├─ 算法: 新版签名，基于 msToken 计算                            │
│  └─ 难度: ⭐⭐⭐⭐⭐                                              │
│                                                                 │
│  _signature                                                     │
│  ├─ 位置: URL 参数                                              │
│  ├─ 算法: 旧版签名，部分接口仍在使用                             │
│  └─ 难度: ⭐⭐⭐                                                 │
│                                                                 │
│  msToken                                                        │
│  ├─ 位置: Cookie / URL 参数                                     │
│  ├─ 来源: 服务端下发                                            │
│  └─ 用途: 参与签名计算                                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 5.5 签名算法伪代码

```javascript
// 签名计算流程（伪代码）
function signRequest(url, params, userAgent) {
    const timestamp = Date.now();
    const nonce = generateNonce();

    // 1. 计算 X-Bogus (WASM 加密)
    const xBogus = wasmCalculateXBogus({
        url: url,
        params: params,
        userAgent: userAgent,
        timestamp: timestamp
    });

    // 2. 计算 a_bogus (基于 msToken)
    const aBogus = calculateABogus({
        params: params,
        msToken: getCookie('msToken'),
        timestamp: timestamp
    });

    return {
        'X-Bogus': xBogus,
        'a_bogus': aBogus,
        'msToken': msToken,
        '_signature': signature  // 旧版，可能已废弃
    };
}
```

---

## 6. 技术实现方案

### 6.1 方案对比

| 方案 | Cookie 提取 | 私信功能 | 开发难度 | 风控风险 | 跨平台 |
|------|-------------|----------|----------|----------|--------|
| Python + Playwright | ✅ 简单 | ⚠️ 需逆向签名 | 中 | 高 | ✅ |
| Go + Wails + chromedp | ✅ 原生 | ⚠️ 需逆向签名 | 中 | 高 | ⚠️ Win |
| Electron + Puppeteer | ✅ 简单 | ⚠️ 需逆向签名 | 中 | 高 | ✅ |
| 浏览器扩展 | ✅ 最简单 | ✅ 复用页面上下文 | 低 | 最低 | ✅ |
| Hook 官方 App | ⚠️ 复杂 | ✅ 完整能力 | 高 | 中 | ❌ |

### 6.2 方案一: Python + Playwright

**推荐场景**: 快速原型开发、脚本工具

**Cookie 提取器:**

```python
# cookie_extractor.py
from playwright.sync_api import sync_playwright
import json

def extract_douyin_cookies():
    """提取抖音登录 Cookie"""
    with sync_playwright() as p:
        # 启动浏览器（可见模式，方便扫码）
        browser = p.chromium.launch(
            headless=False,
            args=['--disable-blink-features=AutomationControlled']
        )
        context = browser.new_context(
            user_agent='Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36'
        )
        page = context.new_page()

        # 打开抖音
        page.goto("https://www.douyin.com")

        print("请扫码登录抖音...")
        print("登录成功后会自动提取 Cookie")

        # 等待登录成功（检测用户头像元素出现）
        try:
            page.wait_for_selector('[data-e2e="user-info"]', timeout=120000)
        except:
            # 备用检测方式
            page.wait_for_url("**/user/**", timeout=120000)

        print("登录成功！正在提取 Cookie...")

        # 获取所有 Cookie
        cookies = context.cookies()

        # 筛选关键 Cookie
        key_names = [
            'sessionid', 'sessionid_ss', 'sid_tt', 'uid_tt',
            'passport_csrf_token', 'ttwid', 'msToken',
            'odin_tt', 's_v_web_id', 'douyin_unique_id'
        ]

        key_cookies = {}
        for cookie in cookies:
            if cookie['name'] in key_names:
                key_cookies[cookie['name']] = cookie['value']

        browser.close()
        return key_cookies


def format_cookie_string(cookies: dict) -> str:
    """格式化为 Cookie 字符串"""
    return '; '.join([f"{k}={v}" for k, v in cookies.items()])


if __name__ == "__main__":
    cookies = extract_douyin_cookies()

    print("\n" + "=" * 50)
    print("提取到的 Cookie:")
    print("=" * 50)

    for name, value in cookies.items():
        # 截断显示
        display_value = value[:30] + "..." if len(value) > 30 else value
        print(f"  {name}: {display_value}")

    print("\n" + "=" * 50)
    print("Cookie 字符串 (可直接复制):")
    print("=" * 50)
    print(format_cookie_string(cookies))

    # 保存到文件
    with open('douyin_cookies.json', 'w') as f:
        json.dump(cookies, f, indent=2)
    print("\n已保存到 douyin_cookies.json")
```

**私信客户端:**

```python
# douyin_im_client.py
import requests
import json
from typing import Optional, List, Dict

class DouyinIMClient:
    """抖音私信客户端"""

    BASE_URL = "https://www.douyin.com"

    def __init__(self, cookies: dict):
        self.session = requests.Session()
        self.session.cookies.update(cookies)
        self.session.headers.update({
            "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36",
            "Referer": "https://www.douyin.com/",
            "Accept": "application/json, text/plain, */*",
        })

    def _add_sign_params(self, url: str, params: dict) -> dict:
        """
        添加签名参数
        注意: 这里需要实现 X-Bogus/a_bogus 签名算法
        可以通过以下方式获取:
        1. 逆向 WASM 算法
        2. 使用 RPC 调用浏览器执行
        3. 使用第三方签名服务
        """
        # TODO: 实现签名算法
        # params['X-Bogus'] = calculate_x_bogus(url, params)
        # params['a_bogus'] = calculate_a_bogus(params)
        return params

    def get_conversations(self, cursor: int = 0, count: int = 20) -> dict:
        """获取会话列表"""
        url = f"{self.BASE_URL}/aweme/v1/im/conversation/list/"
        params = {
            "cursor": cursor,
            "count": count,
        }
        params = self._add_sign_params(url, params)

        response = self.session.get(url, params=params)
        return response.json()

    def get_messages(self, conversation_id: str, cursor: int = 0, count: int = 20) -> dict:
        """获取消息列表"""
        url = f"{self.BASE_URL}/aweme/v1/im/message/list/"
        params = {
            "conversation_id": conversation_id,
            "cursor": cursor,
            "count": count,
        }
        params = self._add_sign_params(url, params)

        response = self.session.get(url, params=params)
        return response.json()

    def send_message(self, conversation_id: str, content: str, content_type: str = "text") -> dict:
        """发送私信"""
        url = f"{self.BASE_URL}/aweme/v1/im/message/send/"
        data = {
            "conversation_id": conversation_id,
            "content": content,
            "content_type": content_type,
        }
        # POST 请求也需要签名

        response = self.session.post(url, json=data)
        return response.json()

    def get_user_info(self, user_id: str) -> dict:
        """获取用户信息"""
        url = f"{self.BASE_URL}/aweme/v1/user/profile/other/"
        params = {
            "user_id": user_id,
        }
        params = self._add_sign_params(url, params)

        response = self.session.get(url, params=params)
        return response.json()


# 使用示例
if __name__ == "__main__":
    # 加载 Cookie
    with open('douyin_cookies.json', 'r') as f:
        cookies = json.load(f)

    # 创建客户端
    client = DouyinIMClient(cookies)

    # 获取会话列表
    conversations = client.get_conversations()
    print(json.dumps(conversations, indent=2, ensure_ascii=False))
```

### 6.3 方案二: Go + Wails（模仿原程序）

**推荐场景**: 需要发布桌面应用

**项目结构:**

```
douyin-im/
├── main.go
├── app.go
├── frontend/
│   ├── index.html
│   ├── src/
│   │   ├── App.vue
│   │   └── components/
│   └── wailsjs/
├── internal/
│   ├── douyin/
│   │   ├── client.go
│   │   ├── auth.go
│   │   └── message.go
│   └── browser/
│       └── cookie.go
└── go.mod
```

**Cookie 提取器 (Go):**

```go
// internal/browser/cookie.go
package browser

import (
    "context"
    "time"

    "github.com/chromedp/cdproto/network"
    "github.com/chromedp/chromedp"
)

type Cookie struct {
    Name  string `json:"name"`
    Value string `json:"value"`
}

func ExtractDouyinCookies() ([]Cookie, error) {
    // 创建浏览器上下文
    opts := append(chromedp.DefaultExecAllocatorOptions[:],
        chromedp.Flag("headless", false),
        chromedp.Flag("disable-blink-features", "AutomationControlled"),
        chromedp.UserDataDir("./user_data"),
    )

    allocCtx, cancel := chromedp.NewExecAllocator(context.Background(), opts...)
    defer cancel()

    ctx, cancel := chromedp.NewContext(allocCtx)
    defer cancel()

    // 设置超时
    ctx, cancel = context.WithTimeout(ctx, 2*time.Minute)
    defer cancel()

    var cookies []*network.Cookie

    err := chromedp.Run(ctx,
        // 打开抖音
        chromedp.Navigate("https://www.douyin.com"),

        // 等待登录成功（用户头像出现）
        chromedp.WaitVisible(`[data-e2e="user-info"]`, chromedp.ByQuery),

        // 获取 Cookie
        chromedp.ActionFunc(func(ctx context.Context) error {
            var err error
            cookies, err = network.GetCookies().Do(ctx)
            return err
        }),
    )

    if err != nil {
        return nil, err
    }

    // 筛选关键 Cookie
    keyNames := map[string]bool{
        "sessionid": true, "sessionid_ss": true,
        "passport_csrf_token": true, "ttwid": true,
        "msToken": true, "odin_tt": true,
    }

    var result []Cookie
    for _, c := range cookies {
        if keyNames[c.Name] {
            result = append(result, Cookie{
                Name:  c.Name,
                Value: c.Value,
            })
        }
    }

    return result, nil
}
```

### 6.4 方案三: 浏览器扩展

**推荐场景**: 个人使用、最低风险

**manifest.json:**

```json
{
  "manifest_version": 3,
  "name": "抖音 Cookie 提取器",
  "version": "1.0",
  "description": "提取抖音登录 Cookie",
  "permissions": ["cookies", "activeTab"],
  "host_permissions": ["*://*.douyin.com/*"],
  "action": {
    "default_popup": "popup.html",
    "default_icon": "icon.png"
  }
}
```

**popup.html:**

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <style>
    body { width: 400px; padding: 15px; font-family: sans-serif; }
    .cookie-item { margin: 5px 0; padding: 5px; background: #f5f5f5; border-radius: 4px; }
    .cookie-name { font-weight: bold; color: #333; }
    .cookie-value { word-break: break-all; font-size: 12px; color: #666; }
    button { width: 100%; padding: 10px; margin-top: 10px; cursor: pointer; }
    #output { margin-top: 10px; padding: 10px; background: #e8f5e9; border-radius: 4px; }
  </style>
</head>
<body>
  <h3>抖音 Cookie 提取器</h3>
  <div id="cookies"></div>
  <button id="extract">提取 Cookie</button>
  <button id="copy">复制为字符串</button>
  <div id="output"></div>
  <script src="popup.js"></script>
</body>
</html>
```

**popup.js:**

```javascript
const KEY_COOKIES = [
  'sessionid', 'sessionid_ss', 'sid_tt', 'uid_tt',
  'passport_csrf_token', 'ttwid', 'msToken',
  'odin_tt', 's_v_web_id', 'douyin_unique_id'
];

let extractedCookies = [];

document.getElementById('extract').addEventListener('click', async () => {
  const cookies = await chrome.cookies.getAll({ domain: ".douyin.com" });
  extractedCookies = cookies.filter(c => KEY_COOKIES.includes(c.name));

  const container = document.getElementById('cookies');
  container.innerHTML = '';

  extractedCookies.forEach(cookie => {
    const div = document.createElement('div');
    div.className = 'cookie-item';
    div.innerHTML = `
      <div class="cookie-name">${cookie.name}</div>
      <div class="cookie-value">${cookie.value.substring(0, 50)}...</div>
    `;
    container.appendChild(div);
  });

  document.getElementById('output').textContent = `找到 ${extractedCookies.length} 个关键 Cookie`;
});

document.getElementById('copy').addEventListener('click', () => {
  const cookieStr = extractedCookies
    .map(c => `${c.name}=${c.value}`)
    .join('; ');

  navigator.clipboard.writeText(cookieStr).then(() => {
    document.getElementById('output').textContent = '已复制到剪贴板！';
  });
});
```

---

## 7. 安全与风控分析

### 7.1 抖音风控机制

```
┌─────────────────────────────────────────────────────────────────┐
│                    抖音风控体系                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. 设备指纹检测                                                 │
│     ├─ Canvas 指纹                                              │
│     ├─ WebGL 指纹                                               │
│     ├─ AudioContext 指纹                                        │
│     ├─ 字体列表                                                 │
│     └─ 屏幕分辨率、时区等                                        │
│                                                                 │
│  2. 行为检测                                                    │
│     ├─ 鼠标轨迹分析                                             │
│     ├─ 点击频率                                                 │
│     ├─ 页面停留时间                                             │
│     └─ 操作间隔规律                                             │
│                                                                 │
│  3. 请求签名验证                                                 │
│     ├─ X-Bogus 签名                                             │
│     ├─ a_bogus 签名                                             │
│     └─ msToken 时效性                                           │
│                                                                 │
│  4. IP 风控                                                     │
│     ├─ 请求频率限制                                             │
│     ├─ IP 信誉评分                                              │
│     └─ 代理检测                                                 │
│                                                                 │
│  5. 账号风控                                                    │
│     ├─ 异常登录检测                                             │
│     ├─ 多设备登录限制                                           │
│     └─ 敏感操作二次验证                                         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 7.2 规避建议

| 风险点 | 规避方法 |
|--------|----------|
| 设备指纹 | 使用真实浏览器，避免 headless 模式 |
| 行为检测 | 添加随机延迟，模拟真实操作 |
| 签名验证 | 使用 RPC 调用浏览器执行签名，或逆向 WASM |
| IP 风控 | 使用住宅代理，控制请求频率 |
| 账号风控 | 单账号单 IP，避免频繁切换设备 |

### 7.3 法律风险提示

> ⚠️ **重要提示**
>
> 1. 本分析仅供技术研究和学习目的
> 2. 使用第三方工具操作抖音账号可能违反抖音用户协议
> 3. 大规模爬取或自动化操作可能触犯相关法律法规
> 4. 请在合法合规的前提下使用相关技术

---

## 附录

### A. 分析命令记录

```bash
# 1. 文件类型识别
file "聚合私信1.06.exe"
# PE32+ executable (GUI) x86-64, for MS Windows

# 2. 查找打包工具特征
strings "聚合私信1.06.exe" | grep -iE "nuitka|pyinstaller"
# NUITKA_ONEFILE_PARENT
# NUITKA_ONEFILE_START

# 3. 查找框架特征 (CK 提取工具)
strings "CK提取标准版.exe" | grep -iE "wails|chromedp"
# github.com/wailsapp/go-webview2
# github.com/chromedp/chromedp

# 4. 提取 URL
strings "CK提取标准版.exe" | grep -iE "douyin"
# https://www.douyin.com
# https://sso.douyin.com
```

### B. 参考资源

- [Wails 官方文档](https://wails.io/)
- [chromedp 项目](https://github.com/chromedp/chromedp)
- [Nuitka 文档](https://nuitka.net/)
- [Playwright Python](https://playwright.dev/python/)
- [Chrome DevTools Protocol](https://chromedevtools.github.io/devtools-protocol/)

---

*文档结束*
