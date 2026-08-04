# 🖥️ HTMLOS · 网页操作系统

<div align="center">

![版本](https://img.shields.io/badge/版本-v4.5.2-0a84ff?style=flat-square)
![许可](https://img.shields.io/badge/许可-MIT-30d158?style=flat-square)
![技术栈](https://img.shields.io/badge/技术栈-HTML%2FCSS%2FJS-ffb900?style=flat-square)
![PWA](https://img.shields.io/badge/PWA-支持-5e5ce6?style=flat-square)

**一个完全运行在浏览器中的 Web 桌面操作系统 · Windows 8.1 磁贴风格 · 支持离线使用**

[🌐 在线体验](https://jia-sbg.github.io/HtmlOS) ·
[📦 Cloudflare 镜像](https://htmlos.pages.dev) ·
[⭐ Star 支持](https://github.com/jia-sbg/HtmlOS)

</div>

---

## ✨ 特性亮点

| 类别 | 功能 |
|------|------|
| 🎨 **桌面体验** | Windows 8.1 风格磁贴（5 种尺寸）、多页面桌面、实时搜索高亮、滑动翻页、页面指示器 |
| 📱 **应用管理** | HTML 文件安装、**拖拽安装**、批量/文件夹导入、应用隐藏/锁定、图标/颜色/大小自定义、应用信息全屏查看 |
| 📁 **数据持久化** | IndexedDB 存储引擎、一键备份/恢复（支持合并导入）、应用使用统计 |
| 🔧 **系统设置** | 背景壁纸（预设+本地上传，**支持一键清除地址**）、三套主题（直角/玻璃/暗黑）、列数调节、启动动画、触摸震动 |
| 🚀 **开发者功能** | FPS 监控（**自适应屏幕刷新率上限**）、基础/高级内存自动回收、系统日志导出/清空、沙箱控制、DOMGuard 界面防护 |
| 📱 **移动优化** | 触摸手势、长按菜单、滑动翻页、震动反馈、PWA 支持、安全区域适配、双击顶部返回、**拖拽安装** |
| 🌐 **离线能力** | PWA 离线缓存、离线提示、断网可用 |
| 🛡️ **安全防护** | DOMGuard 界面防护系统（**防移除/防隐藏/防 head 注入/防主题篡改/核心函数防篡改/背景防篡改**）、紧急退出机制（Esc/F12）、应用沙箱隔离（**关闭后仍保留最小防护**）、密码保护（AES-GCM 加密存储）、**应用防伪装校验**、**高危操作黑名单拦截**、**iframe 彻底重建机制**、**CSP 策略收紧（v4.5.1）** |
| 📢 **通知系统** | Toast 通知（限流队列）、通知中心（分类过滤、持久化、**渲染限量**）、通知声音；玻璃主题下通知面板支持毛玻璃效果 |
| 👤 **用户系统** | 自定义用户名、Emoji 头像选择（**支持本地上传图片头像**）、系统密码管理（AES-GCM 加密存储） |
| 🔋 **硬件集成** | 电池状态实时显示、摄像头/麦克风/震动硬件检测（安全中心） |

---

## 📝 更新日志

### v4.5.1（当前版本）

#### 🔴 安全修复

- **CSP 策略收紧**：移除 `script-src https:` 和 `connect-src *`，新增 `frame-src 'self'`，杜绝外部脚本注入
- **XSS 防护增强**：`showAppInfo` 中所有 `onclick` 改用 `data-fk` 属性 + `escapeHtml()` 转义，消除模板注入风险

#### 🟠 Bug 修复

- **saveApps 数据丢失**：Promise 队列替代 pending 标志，杜绝并发写入时数据被丢弃
- **rebuildAppFrame 竞态**：新增 `_rebuildingFrame` 防重入锁，消除与 DOMGuard 巡检的竞态条件
- **通知清空竞态**：`clearAllNotifications` 立即写入 IndexedDB，不再走 debounce，防止刷新后旧通知残留

#### 🟡 性能优化

- **openSettings 并行 IO**：`Promise.all` 并行读取 4 项设置 + try-catch 兜底，打开速度提升 3-4 倍
- **updateDateTime 节流**：缓存比较时间字符串，仅在变化时写入 DOM
- **sortApps 大小缓存**：安装/更新时记录 `fileSize`，排序时优先使用缓存，避免全量读取内容
- **saveSystemSettings 批量事务**：10 次串行 `dbPut` → 单事务批量写入，保存速度提升 5-8 倍
- **DOMGuard 巡检降频**：2 秒 → 5 秒，应用运行时自动跳过
- **CSS 合成层瘦身**：移除 4 处静态元素不必要的 `translateZ(0)`，减少 GPU 内存占用
- **通知渲染限量**：最多渲染 20 条通知，避免 DOM 节点爆炸

#### 🔵 代码质量

- 安装/更新时自动记录 `fileSize` 字段
- 版本号统一更新为 v4.5.1

### v4.5.0

- DOMGuard 增强版界面防护系统（6 重防护）
- 安全中心内置化（不可卸载）
- 沙箱关闭后仍保留最小防护
- 应用防伪装校验 + 高危操作黑名单拦截
- iframe 彻底重建机制
- 系统密码 AES-GCM 加密存储
- 拖拽安装支持
- 玻璃主题性能优化（预模糊壁纸 + 最小化实时模糊层）
- FPS 自适应屏幕刷新率上限

---

## 🎯 快速开始

### 在线体验

直接访问：[https://jia-sbg.github.io/HtmlOS](https://jia-sbg.github.io/HtmlOS)

### 本地运行

```bash
# 克隆仓库
git clone https://github.com/jia-sbg/HtmlOS.git

# 使用任意 HTTP 服务器启动（如 Python）
python -m http.server 8080

# 或使用 VS Code Live Server
```

### 安装为 PWA 应用

1. 使用 Chrome/Edge 访问在线地址
2. 点击地址栏右侧的「安装」图标
3. 即可像原生 App 一样离线使用

---

## 🏗️ 技术架构

```
┌─────────────────────────────────────────────────┐
│              HTMLOS v4.5.1 主页面                 │
├─────────────────────────────────────────────────┤
│  IndexedDB ── 应用存储 / 设置 / 统计 / 通知       │
│  Service Worker ── 离线缓存 / PWA 支持            │
│  postMessage ── 主页面 ↔ 应用通信（限流防刷）      │
│  DOMGuard ── 界面防护 / 防恶意篡改 / 背景防篡改    │
│  iframe 沙箱 ── 应用隔离运行（可开关，关闭保留基础防护）│
├─────────────────────────────────────────────────┤
│           应用运行容器 (iframe 沙箱)                │
│  ┌───────────────────────────────────────────┐  │
│  │  用户安装的 .html 应用                      │  │
│  │  (可调用系统 API：通知/存储/震动/标题等)    │  │
│  └───────────────────────────────────────────┘  │
└─────────────────────────────────────────────────┘
```

### 核心技术栈

| 技术 | 用途 |
|------|------|
| IndexedDB | 应用代码持久化、用户数据存储、设置、统计、通知 |
| iframe + sandbox | 应用隔离运行、安全执行（支持关闭沙箱的开发者选项，**关闭后仍保留最小防护**） |
| postMessage | 系统与应用双向通信（限流：每秒最多 30 条，防消息洪水；**数据体积限制：防超大 payload 滥用**） |
| Service Worker | 离线缓存、PWA 支持 |
| MutationObserver | DOMGuard 界面防护系统（防移除、防隐藏、防 head 注入、防主题篡改、核心函数防篡改、背景防篡改） |
| Web Crypto API | 系统密码 AES-GCM 加密存储 |
| Battery Status API | 电量实时显示 |
| Vibration API | 触摸反馈 |
| File System Access / Drag & Drop | 批量/文件夹/**拖拽**应用安装 |
| Intl.DateTimeFormat | 高性能日期时间格式化（缓存复用） |
| requestAnimationFrame | 渲染合帧优化、屏幕刷新率实测 |
| Promise 队列 | saveApps 并发安全写入（v4.5.1 新增） |

---

## 📦 应用开发

任何 HTML 文件都可以作为应用安装，并可通过 `postMessage` 与系统交互。

### 最小示例

```html
<!DOCTYPE html>
<html>
<head><meta charset="UTF-8"></head>
<body>
  <h1>我的 HTMLOS 应用</h1>
  <button onclick="sendMessage()">发送通知</button>
  <script>
    function sendMessage() {
      if (window.parent !== window) {
        window.parent.postMessage({
          from: 'htmlos-app',
          type: 'message',
          action: 'toast',
          data: { message: 'Hello HTMLOS!', type: 'success' }
        }, '*');
      }
    }
  </script>
</body>
</html>
```

### 可用 API 列表

| 动作 | 说明 |
|------|------|
| `getSystemInfo` | 获取系统信息（版本/主题/应用数/在线状态/沙箱状态/DOMGuard 状态） |
| `setTitle` | 修改应用标题栏显示文字 |
| `toast` | 发送系统 Toast 通知（支持类型、时长） |
| `vibrate` | 触发震动反馈（需用户在设置中开启） |
| `saveData` / `getData` | 存储/读取持久化数据（按应用隔离） |
| `close` | 关闭应用返回桌面 |
| `openUrl` | 请求打开外部链接（需用户确认） |

> ⚠️ **安全限制**：以下高危操作会被系统强制拦截：`eval`、`execScript`、`setPassword`、`disableSandbox`、`toggleSandbox`、`grantPermission`、`elevate`、`navigateTop`、`setAsSystem` 等。

---

## 🛠️ 高级功能

### 开发者模式（隐藏彩蛋）

**激活方式**：在「系统设置 → 关于」中连续点击版本号 7 次

**解锁功能**：

- FPS 实时监控（自适应屏幕刷新率上限，显示当前/上限帧率）
- 高级内存优化（自动清理缓存、旧数据）
- 沙箱开关控制（危险操作，需密码+知情确认+输入确认短语三重验证）
- 系统日志导出/清空
- 强制刷新所有应用、修复磁贴布局

### 安全中心（系统核心组件）

**入口**：设置 → 系统 → 系统安全

**功能**：

- 实时查看沙箱隔离状态、DOMGuard 运行状态
- 摄像头/麦克风/震动硬件检测（验证应用硬件调用权限）

**特性**：内置于系统代码，无法卸载、无法隐藏、无法篡改、无法重命名

### 数据管理

| 功能 | 说明 |
|------|------|
| 导出备份 | 保存所有应用代码、设置、统计、通知到 JSON 文件 |
| 导入备份 | 支持「合并」（保留现有数据）和「覆盖」两种模式；**系统核心应用不通过备份导入** |
| 恢复默认 | 输入系统密码确认后重置所有设置（保留应用数据） |
| 格式化系统 | 输入系统密码确认后清空所有数据（不可逆） |

### 主题系统

| 主题 | 特点 |
|------|------|
| 直角无动画 | 经典 Windows 8 风格，零动画开销，极致性能 |
| 玻璃质感 | 毛玻璃效果、大圆角、丝滑动画、阴影层次；**通知中心与 Toast 支持 backdrop-filter 实时模糊**；**性能优化：预模糊壁纸+最小化实时模糊层** |
| 纯黑夜间 | 深色模式、护眼、低功耗、OLED 友好 |

### 磁贴尺寸

支持 5 种磁贴尺寸，自由搭配布局：

> 小 (1×1) · 中 (2×1) · 大 (2×2) · 宽 (3×1) · 超大 (3×2)

---

## 📁 项目结构

```
HtmlOS/
├── index.html              # 单文件完整系统（v4.5.1）
├── README.md               # 项目说明
└── .github/                # GitHub 配置
```

> **单文件设计**：所有功能（UI、逻辑、样式、PWA、IndexedDB 封装、DOMGuard、安全中心、密码加密、拖拽安装、防篡改机制）集成在一个 HTML 文件中，无需构建工具，直接部署。

---

## 🛡️ 安全机制详解

| 机制 | 说明 |
|------|------|
| 沙箱隔离 | iframe `sandbox` 属性隔离应用，**彻底移除** `allow-same-origin`，切断应用越权访问父页面的路径 |
| 最小防护 | 即使关闭沙箱，仍保留 `sandbox` 属性（至少 `allow-scripts allow-forms allow-popups allow-modals allow-downloads allow-popups-to-escape-sandbox`），绝不完全移除 |
| DOMGuard | 6 重防护：①关键元素防移除 ②关键元素防隐藏 ③head 注入拦截 ④主题类防篡改 ⑤核心函数防篡改 ⑥背景 CSS 变量防篡改 |
| 消息鉴权 | postMessage 白名单机制 + 高危操作黑名单拦截 + 每秒 30 条限流 + 单条 8000 字符数据体积限制 |
| 密码加密 | Web Crypto API AES-GCM 加密存储，PBKDF2 派生密钥，失败安全回退 |
| 应用防伪装 | ①来源字段强制归一化（仅安全中心可为 `system`）②禁止用户应用使用系统保留名称（如「安全中心」） |
| iframe 重建 | 应用关闭时彻底重建 iframe（清空 srcdoc、移除旧节点、创建新节点），消除残留风险 |
| 紧急退出 | Esc / F12 快捷键强制返回桌面（绕过关闭确认） |
| CSP 策略 | **v4.5.1 新增**：移除外部脚本源、限制连接域、新增 `frame-src` 约束 |
| XSS 防护 | **v4.5.1 新增**：应用信息面板使用 data 属性 + HTML 转义，杜绝模板注入 |
| 并发安全 | **v4.5.1 新增**：saveApps 使用 Promise 队列，杜绝并发写入数据丢失 |

---

## 🤝 参与贡献

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 提交 Pull Request

---

## 📜 声明

- **AI 辅助开发**：本项目由多个 AI（DeepSeek、Claude、Kimi、豆包等）协助完成
- **原创声明**：GitHub 上存在同名项目，但本项目的代码和设计均为独立原创，绝非抄袭
- **开源许可**：MIT License

---

## 👤 作者

- GitHub：[jia-sbg](https://github.com/jia-sbg)
- B站：[GoYi-1](https://space.bilibili.com/3546866897651966)（欢迎关注！）

---

## 🙏 致谢

感谢所有 Star 和支持这个项目的朋友！如果觉得不错，别忘了点个 ⭐ Star

🔗 [GitHub 仓库](https://github.com/jia-sbg/HtmlOS) ·
🎬 [B站主页](https://space.bilibili.com/3546866897651966)
```
