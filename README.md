<div align="center">

# 🚀 AI IDE Pro

### 给每个开发者的本地 AI 编辑器

**不是插件，不是 Web，是一个真正装在你电脑上的桌面 IDE。**

Claude · GPT · Gemini · DeepSeek · 71 个内置工具 · 浏览器自动化 · 论文 LaTeX · 跨会话记忆 · 自主工作流

[![Windows](https://img.shields.io/badge/Windows-10%2B-0078D6?style=flat-square&logo=windows)](#-系统要求)
[![Model](https://img.shields.io/badge/Claude%20%7C%20GPT%20%7C%20Gemini%20%7C%20DeepSeek-%E5%85%BC%E5%AE%B9-blueviolet?style=flat-square)](#-支持的大模型)
[![License](https://img.shields.io/badge/License-Commercial-orange?style=flat-square)](#-许可)
[![Free Tier](https://img.shields.io/badge/%F0%9F%8E%81%20%E5%BD%93%E5%89%8D-%E5%85%8D%E8%B4%B9%E7%94%B3%E8%AF%B7-success?style=flat-square)](#-安装三步开始)

**[⬇ 立即下载](https://ai-ide-license.107449.xyz/download)** · **[🎁 申请激活码](https://ai-ide-buy.107449.xyz)** · **[📖 使用文档](#-71-个内置工具--13-类)** · **[💬 客服联系](https://ai-ide-buy.107449.xyz)**

</div>

---

## 🎯 它是什么

AI IDE Pro 是一个**装在本地的** AI 编程工具。长得像 VS Code，用起来像 Cursor / Claude Code，但**所有代码和对话都在你自己电脑上跑**——服务器只验证激活码，**不上传代码、不收集聊天**。

你带自己的 API Key（Claude / GPT / Gemini / DeepSeek 都行），AI 就能：

- 📝 **读写你项目里任何文件** — 带 diff 预览、一键回滚、Accept/Reject 单个 hunk
- 🔍 **语义搜索整个代码库** — "哪里处理登录的？" 不用记函数名
- 🌐 **真的开浏览器 + 点 + 看 Console** — 不是模拟，是 Edge WebView2 在跑
- 🧪 **跑 LaTeX 编译论文** / 📊 Jupyter 笔记本 / 📷 自己截图给自己看
- ⏰ **定时唤醒自己** — "10 分钟后回来检查这个跑得怎么样"
- 🧠 **跨会话记住你的习惯** — 你的缩进风格、项目术语、之前踩过的坑
- 🌳 **Git Worktree 隔离重构** — 大刀阔斧改代码不怕回不来
- 🤖 **派子 agent 深度搜索** — 开另一个 context 帮你研究整个代码库

跟市面上其它 AI 编辑器最大的不同：**更多自主工作流**（AI 能自己"去喝杯咖啡"再回来）、**更贴近中文开发者使用场景**（aipaibox 中转、论文 LaTeX、飞书 / 微信群转介绍申请激活码）、**可反编译防护**的商业级打包（Nuitka 编译成真 x86 机器码）。

---

## ✨ 几个让人眼前一亮的能力

### 🕰️ 自主工作流：AI 自己"去喝杯咖啡"

<table>
<tr><td>

```
你：跑完整套测试，失败率降到 0 之前别回复我

AI：好。
    [schedule_wakeup(after=1800)]
    [monitor(log='pytest.out', pattern='FAIL|ERROR')]
    
...30 分钟后，AI 自动醒来...

AI：回来了。
    发现 3 个 FAIL：tests/auth/*.py
    原因：pytest-xdist 7.4 和 pytest 8.0 不兼容。
    我已经把 pytest-xdist 降级到 7.0 并重跑 —— 全绿了。
```

</td></tr>
</table>

真实的 `schedule_wakeup` / `monitor` 工具让 AI 能**后台运行、主动唤醒**，不用你一直盯着。

---

### 🧩 Git Worktree 隔离：大胆重构不怕回不来

<table>
<tr><td>

```
你：把整个 auth 模块重构成 JWT，如果测试不过就回滚

AI：[worktree_create experiment/jwt-auth]  → 独立分支副本
    改了 15 个文件 · 加了 3 个新模块 · 跑了测试...
    → 通过 → 合并回 main
    
    或者 → 测试失败
    → [worktree_remove experiment/jwt-auth]
    → 你的主分支完全没动过
```

</td></tr>
</table>

不再需要你手动 `git stash` / 记 checkpoint / 怕污染 main。

---

### 🧠 跨会话持久记忆

<table>
<tr><td>

```
第一次：
  你 "这个项目用 4 空格缩进，没有 tab"
  AI  [memory_save("indentation: 4 spaces, no tabs")]

一周后，全新会话：
  你 "帮我加个新的路由"
  AI  [memory_read] → 注入到 system prompt
      ...所有生成的代码都自动用 4 空格缩进
```

</td></tr>
</table>

你的代码风格、项目术语、之前告诉过它的坑，**新会话自动记得**。

---

### 🔬 浏览器自动化 18 招

<table>
<tr><td>

```
browser_open('http://localhost:3000/login')
  → browser_click_text('登录')
  → browser_type('#password', 'xxx')
  → browser_wait_for('.dashboard')
  → browser_screenshot()  -- 对比 baseline
  → browser_visual_diff()  -- UI 回归
  → browser_logs() + browser_network()  -- 抓前端异常
```

</td></tr>
</table>

**真的在开 Edge WebView2 跑**，不是 Playwright 模拟。适合：E2E / UI 回归 / 前端调试。

---

### 🗂️ 多会话并行 + 自动压缩

一个窗口里开多个项目 tab，切换**不丢状态**；上下文接近 context window 时**自动摘要压缩**（用便宜模型做摘要，主模型留给推理），既保留前情提要又不会爆 token。

---

### 📄 LaTeX 论文 + 自动引用

<table>
<tr><td>

```
compile_latex('thesis.tex')
  → 自动跑 xelatex → bibtex → xelatex → xelatex
  → 处理交叉引用 / 章节编号 / 参考文献
  → thesis.pdf 产出

fetch_bibtex('Attention Is All You Need')
  → 从 arXiv / semanticscholar 拉标准 BibTeX
  → 追加到 references.bib
```

</td></tr>
</table>

写 SCI / 做 beamer 展示，再也不用切到 Overleaf。

---

## 🛠 71 个内置工具 · 13 类

所有类别都能在 ⚙ 设置 → 工具开关里**一键禁用**整类，或**单独关**某个工具。

| 分类 | 数量 | 代表工具 |
|---|---|---|
| 🔒 **核心**（锁定） | 12 | `read_file` · `edit_file` · `write_file` · `grep` · `find_symbol` · `run_command` |
| 💻 **Shell 扩展** | 5 | `execute_python` · `pip_install` · `background_service` |
| 🌐 **网络 / 搜索 / 论文** | 4 | `web_search` · `web_fetch` · `web_scholar`（学术搜索） |
| 🧭 **浏览器自动化** | 18 | `browser_open` · `click` · `type` · `screenshot` · `logs` · `network` · `visual_diff` |
| 🖥️ **本地环境 / 监控** | 8 | `port_check` · `notify` · `file_watch` · `sqlite_query` · `screenshot` |
| 🎨 **图像 / 文档 / 打包** | 3 | `generate_image` · `generate_document`（PDF/DOCX）· `build_exe` |
| 📝 **论文 / LaTeX** | 2 | `compile_latex` · `fetch_bibtex` |
| 🤖 **子 agent 派遣** | 1 | `task`（general / research / explorer / planner / code_reviewer） |
| 🌳 **Git Worktree 隔离** | 4 | `worktree_create` · `list` · `remove` · `status` |
| 📓 **Jupyter Notebook** | 4 | `notebook_read` · `edit` · `insert` · `delete` |
| ⏰ **自主工作流** | 5 | `schedule_wakeup` · `monitor` · `cron_*` · `push_notification` |
| 💾 **跨会话持久记忆** | 4 | `memory_save` · `read` · `list` · `delete` |
| 🔎 **语义代码检索（RAG）** | 1 | `rag_search`（sentence-transformers 本地嵌入） |

---

## 🧠 支持的大模型

全部走 **OpenAI 协议**（OpenAI-compatible endpoint），在 ⚙ 设置里一键切换：

| 厂商 | 推荐模型 | 典型角色 |
|---|---|---|
| **Anthropic Claude** | `claude-sonnet-4-6` · `claude-opus-4-6` | 主模型 · 视觉回退 · 推荐首选 |
| **OpenAI** | `gpt-5` · `gpt-4o` · `gpt-image-1` | 主模型 · 图像生成 |
| **Google Gemini** | `gemini-2.5-pro` · `gemini-3-flash` | 主模型 · 改写器 · 压缩模型 |
| **DeepSeek** | `deepseek-chat` · `deepseek-r1` | 主模型（便宜） |
| **本地 Ollama / vLLM** | Llama · Qwen · 任何 OpenAI 兼容模型 | 主模型（完全离线） |
| **图像生成专用** | FLUX.1-schnell（SiliconFlow / Together.ai） | 独立 `IMAGE_*` 配置 |
| **搜索 API** | Tavily · Serper · Brave | `web_search` 工具后端 |

**自动多模型编排**：
- 主模型是 Claude → 视觉任务直接用它（Claude 自带视觉）
- 主模型是 Gemini / DeepSeek（不支持看图）→ 自动调 `VISION_MODEL` 分析图片，把描述注入上下文
- 上下文要压缩 → 用便宜的 `COMPACT_MODEL`（比如 gemini-3-flash）做摘要，主模型算力留给推理

---

## 📦 安装三步开始

### Step 1 · 下载安装程序

**[⬇ Setup_AI_IDE.exe](https://ai-ide-license.107449.xyz/download)**

双击安装，大约 30 秒。会自动：
- 检测并静默安装 Edge WebView2 Runtime（Win 10 老版本需要）
- 创建桌面 / 开始菜单快捷方式
- 注册到「添加或删除程序」（方便以后卸载）

### Step 2 · 申请激活码

**[→ 打开申请页](https://ai-ide-buy.107449.xyz)**

> ⚠️ **当前阶段全程免费**。
> 注册邮箱 → 选时长（7 天 / 30 天 / 90 天 / 永久）→ 提交申请 → 管理员审核（通常 24 小时内）→ 激活码发到你注册邮箱。

### Step 3 · 激活 + 填 API Key

1. 首次打开 AI IDE → 粘激活码 → 激活
2. 进 ⚙ 设置 → 填你自己的 API Key（Claude / OpenAI / Gemini 都行）
3. 重启 → 开始聊天 🎉

**没有 API Key？** 推荐：
- [aipaibox 中转](https://api.aipaibox.com/register) — 国内稳定，**同一个 Key 用 Claude + GPT + Gemini**
- [DeepSeek 官方](https://platform.deepseek.com) — 国内便宜
- [Gemini 官方](https://aistudio.google.com/app/apikey) — 海外免费 Key

---

## 💻 系统要求

| 项 | 说明 |
|---|---|
| 操作系统 | **Windows 10 1809+（2018 年 10 月版）** 或 Windows 11 |
| 磁盘空间 | 约 **500 MB** |
| Edge WebView2 Runtime | Win 11 内置；Win 10 早期版本**安装程序自动静默装** |
| VC++ Redistributable | 几乎所有 Win 10/11 已自带 |
| Python | **❌ 不需要** — Python 解释器完整打包进 exe |
| Node / Chrome | **❌ 不需要** — 浏览器自动化走 WebView2 |

**暂不支持**：macOS / Linux 桌面版（若需求强烈会考虑）

---

## 🔐 隐私 · 安全 · 反盗版

### 你的代码不上传云端
所有文件读写、grep、执行命令都在**你本机**跑。服务端只存：
- 注册邮箱
- 订单号 / 激活码
- 机器指纹（SHA256 哈希，不可逆）—— 防盗版用

**我们看不到你的代码、对话、API Key 或任何项目内容**。

### 一码一机绑定
激活码永久绑定**一台电脑**；换机需联系客服解绑（防转售）。离线 3 天内仍可用（有心跳宽限期）。

### 反编译保护
通过 [Nuitka](https://nuitka.net/) 把整个 Python 项目翻译成 **x86 机器码**，产物里**没有 `.pyc` 字节码可反编译**。`pyinstxtractor` 等 PyInstaller 剥壳工具直接被拒绝。破解门槛从"会 Python 30 分钟搞定"提升到"需要 IDA Pro + 汇编级逆向"。

### 激活状态文件
```
Windows:  %APPDATA%\ai-ide\license.json
Mac/Linux: ~/.ai-ide/license.json
```

---

## ❓ 常见问题

<details>
<summary><b>我没有 API Key，怎么办？</b></summary>

软件本身不提供 LLM API Key。推荐：
- **aipaibox**（国内稳定中转）—— [api.aipaibox.com/register](https://api.aipaibox.com/register)，一个 Key 用 Claude + GPT + Gemini
- **DeepSeek 官方**（国内便宜）—— [platform.deepseek.com](https://platform.deepseek.com)
- **Gemini 官方**（海外免费 Key）—— [aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey)

</details>

<details>
<summary><b>激活失败 / 换电脑了怎么办？</b></summary>

联系客服（购买页最下方「客服联系方式」），提供激活码 + 新机器信息，通常 24 小时内帮你解绑 / 重新激活。**防转售策略**：一把码每月最多解绑 2 次。

</details>

<details>
<summary><b>启动后窗口空白 / 白屏？</b></summary>

99% 是 **Edge WebView2 Runtime** 没装（常见于较老的 Win 10）。手动装：
```
https://go.microsoft.com/fwlink/p/?LinkId=2124703
```
装完重开 AI IDE 即可。

</details>

<details>
<summary><b>我想同时开多个项目，行吗？</b></summary>

行。AI IDE 支持**多会话并行**——每个项目一个会话 tab，切换不丢状态；也可以 Ctrl+Shift+N 直接开一个新窗口指向另一个 workspace。

</details>

<details>
<summary><b>AI 生成的代码 / 文档有 bug，谁负责？</b></summary>

**用户自己**。大模型会产生幻觉，所有 AI 生成的内容**投入生产前需自行审核测试**。我们对 AI 生成内容造成的任何损失（数据丢失、业务中断、代码缺陷等）**不负责**。

</details>

<details>
<summary><b>会开源吗？</b></summary>

本项目为**商业闭源软件**。GitHub 仓库仅提供 README、下载链接、反馈渠道。源代码**不开源**。

</details>

<details>
<summary><b>会改成收费 / 订阅制吗？</b></summary>

当前阶段**全程免费申请**。未来可能开放计费。**已发放且未到期**的激活码不受影响。

</details>

<details>
<summary><b>会支持 Mac / Linux 吗？</b></summary>

桌面版目前仅 Windows。如需求大会考虑 macOS。核心架构是 FastAPI + pywebview，移植理论可行。

</details>

---

## 🗓️ 路线图

### ✅ 已落地

- Windows 桌面版（Nuitka 机器码编译）
- 71 个内置工具（代码 / 浏览器 / 论文 / 笔记本 / 记忆 / 自主工作流）
- 激活码 + 机器绑定 + 离线宽限
- 反编译保护（Nuitka + 防动态注入）
- 多会话并行 + 自动上下文压缩
- Accept / Reject 单个 hunk（文件级 diff 细粒度）
- 跨会话持久记忆
- Git Worktree 隔离
- 免费申请 + 管理员审核发货流程

### 🔄 进行中

- MCP（Model Context Protocol）外部工具动态接入
- macOS 桌面版
- IDE 启动时自动检查新版本
- 用户密码找回流程

### 💡 长期

- 移动端查看模式
- 协同编辑 / 多人共享 session

---

## 📮 反馈与联系

| 渠道 | 用途 |
|---|---|
| **[客服联系方式](https://ai-ide-buy.107449.xyz)**（购买页最下方） | 激活问题 · 退款 · Bug 反馈 · 功能建议 |
| **GitHub Issues** | Bug 报告 · RFC · 路线图讨论 |
| **邮件** | 见购买页 |

反馈 Bug 时请附上：
- 具体操作步骤（哪一步触发）
- 报错截图 / 浏览器 F12 Console 红字
- `server_crash.log`（位于安装目录）尾部 30 行

---

## 📜 许可

**Commercial / Proprietary**. All rights reserved © 2026 AI IDE Pro.

本项目为**商业闭源软件**。通过激活码使用的用户拥有个人 / 团队范围内使用的权利。**禁止**：
- 反编译 / 反向工程
- 二次分发 / 转售激活码
- 移除或修改授权验证机制

注册本站或使用本软件即视为已阅读并同意 [用户须知与免责声明](https://ai-ide-buy.107449.xyz)。

---

<div align="center">

### 现在就试

**[⬇ 下载](https://ai-ide-license.107449.xyz/download)** · **[🎁 申请激活码](https://ai-ide-buy.107449.xyz)**

<sub>用 🤖 + ❤️ 打造，给每一个中文开发者</sub>

</div>
