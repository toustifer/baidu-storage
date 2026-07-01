---
name: baidu-storage
description: Use when the user wants to operate Baidu Netdisk (百度网盘) via CLI — upload, download, search, manage files, share, offline download, or any BaiduPCS-Go operations. Triggers on keywords like 百度网盘, 网盘上传, 网盘下载, baidupcs, BaiduPCS-Go.
---

# Baidu Storage — 百度网盘 CLI 操作手册

基于 **BaiduPCS-Go v4.0.1**（[GitHub](https://github.com/qjfoidnh/BaiduPCS-Go)），仿 Linux shell 的百度网盘命令行客户端。

---

## Workflow（AI 必读）

1. **检查安装**：用 `which ~/bin/BaiduPCS-Go.exe 2>/dev/null || echo "NOT_FOUND"` 判断（**禁止**使用 Glob/Search 工具搜文件，会被卡死）
2. **检查登录**：执行 `~/bin/BaiduPCS-Go.exe who` 看是否已登录
3. **未登录**：引导用户从浏览器取 Cookie，执行 `login -cookies="..."` 登录
4. **未安装**：按下方安装引导下载解压到 `~/bin/`
5. **执行操作**：用户要做什么就执行对应的命令，优先用绝对路径（避免中文路径 31062 错误）

---

## 一、安装引导

### Windows

```bash
# 1. 下载最新 Windows x64 版
curl -L -o /tmp/BaiduPCS-Go.zip "https://github.com/qjfoidnh/BaiduPCS-Go/releases/download/v4.0.1/BaiduPCS-Go-v4.0.1-windows-x64.zip"

# 2. 解压
unzip -o /tmp/BaiduPCS-Go.zip -d /tmp/BaiduPCS-Go/

# 3. 安装到用户目录
mkdir -p ~/bin
cp /tmp/BaiduPCS-Go/BaiduPCS-Go-v4.0.1-windows-x64/BaiduPCS-Go.exe ~/bin/

# 4. 验证
~/bin/BaiduPCS-Go.exe help
```

> 也可以从 [Releases 页面](https://github.com/qjfoidnh/BaiduPCS-Go/releases) 手动下载。

### macOS / Linux

```bash
# 下载对应平台的压缩包，解压后放到 PATH 下即可
# 或通过 Go 安装：
go install github.com/qjfoidnh/BaiduPCS-Go@latest
```

---

## 二、登录方式

### 方式 A：Cookie 登录（推荐，最稳定）

在 Chrome 登录 `https://pan.baidu.com`，F12 → Application → Cookies → `https://pan.baidu.com`，复制关键值。然后：

```bash
~/bin/BaiduPCS-Go.exe login -cookies="BDUSS=xxx; STOKEN=yyy; BAIDUID=zzz;"
```

| Cookie | 必须 | 说明 |
|--------|------|------|
| `BDUSS` | ✅ | 登录凭证，最重要 |
| `STOKEN` | ✅ | 分享/转存功能需要 |
| `BAIDUID` | ✅ | 设备标识 |

### 方式 B：BDUSS + STOKEN

```bash
~/bin/BaiduPCS-Go.exe login -bduss=BDUSS值 -stoken=STOKEN值
```

### 方式 C：用户名密码（可能触发验证码）

```bash
~/bin/BaiduPCS-Go.exe login -username=手机号/邮箱 -password=密码
# 或纯交互模式（会要求输入用户名和密码）
~/bin/BaiduPCS-Go.exe login
```

> ⚠️ 百度对命令行密码登录风控较严，可能返回 `50052: 系统繁忙` 错误，此时请换用 Cookie 方式。

### 方式 D：直接设置 Access Token

```bash
~/bin/BaiduPCS-Go.exe setastoken YOUR_ACCESS_TOKEN
```

> Access Token 可从 [百度网盘开放平台](https://pan.baidu.com/union/) 获取（个人开发者限时体验通道）。

---

## 三、账号管理

```bash
# 查看当前登录账号
~/bin/BaiduPCS-Go.exe who

# 列出所有已登录账号
~/bin/BaiduPCS-Go.exe loglist

# 切换账号
~/bin/BaiduPCS-Go.exe su

# 退出当前账号
~/bin/BaiduPCS-Go.exe logout

# 查看网盘空间配额
~/bin/BaiduPCS-Go.exe quota
# 输出示例: 用户名: xxx, 总空间: 2TB, 已用空间: 1.23TB, 比率: 61.4%
```

---

## 四、文件导航

```bash
# 查看当前路径
~/bin/BaiduPCS-Go.exe pwd

# 列出目录内容（简洁）
~/bin/BaiduPCS-Go.exe ls /路径

# 列出目录内容（详细，含修改时间、文件大小）
~/bin/BaiduPCS-Go.exe ll /路径

# 输出目录树形图
~/bin/BaiduPCS-Go.exe tree /路径

# 切换工作目录
~/bin/BaiduPCS-Go.exe cd /目标目录

# 获取文件/目录的元信息
~/bin/BaiduPCS-Go.exe meta /文件路径
```

---

## 五、文件操作（CRUD）

```bash
# 创建目录（支持多级）
~/bin/BaiduPCS-Go.exe mkdir /新建文件夹

# 复制文件/目录
~/bin/BaiduPCS-Go.exe cp /源路径 /目标路径

# 移动 / 重命名
~/bin/BaiduPCS-Go.exe mv /源路径 /目标路径

# 删除文件/目录（会进回收站）
~/bin/BaiduPCS-Go.exe rm /文件路径

# 删除多个文件/目录
~/bin/BaiduPCS-Go.exe rm /文件1 /文件2 /文件夹3/

# 搜索文件（支持通配符）
~/bin/BaiduPCS-Go.exe search 关键词

# 测试通配符匹配
~/bin/BaiduPCS-Go.exe match "*.pdf"
```

---

## 六、上传文件 ⭐

```bash
# 上传单个文件
~/bin/BaiduPCS-Go.exe upload /本地/文件.zip /网盘/目标目录/

# 上传整个目录
~/bin/BaiduPCS-Go.exe upload /本地/文件夹 /网盘/目标目录/

# 上传多个文件
~/bin/BaiduPCS-Go.exe upload /本地/文件1.zip /本地/文件2.pdf /网盘/目标目录/

# 上传到当前网盘工作目录
~/bin/BaiduPCS-Go.exe upload /本地/文件.zip

# 带重试的上传（自动处理网络波动）
~/bin/BaiduPCS-Go.exe upload -retry=3 /本地/文件.zip /网盘/目标/
```

### 上传行为说明

| 场景 | 行为 |
|------|------|
| 目标文件已存在 | 默认提示，可使用 `-overwrite` 覆盖或先 `rm` |
| 大文件（>2GB） | 自动分片上传（Precreate → 分片 → CreateFile） |
| 目录上传 | 递归上传全部子文件和子目录 |
| 网络中断 | 使用 `-retry=N` 自动重试 N 次 |

---

## 七、下载文件 ⭐

```bash
# 下载单个文件到当前目录
~/bin/BaiduPCS-Go.exe download /网盘/文件.zip

# 下载到指定目录
~/bin/BaiduPCS-Go.exe download /网盘/文件.zip -savedir "D:/Downloads"

# 下载整个目录
~/bin/BaiduPCS-Go.exe download /网盘/文件夹 -savedir "D:/Downloads"

# 下载多个文件/目录
~/bin/BaiduPCS-Go.exe download /网盘/文件1.zip /网盘/文件2.pdf -savedir "D:/"

# 断点续传（自动支持，同名文件会续传）
~/bin/BaiduPCS-Go.exe download /网盘/大文件.zip -savedir "D:/"
```

### 下载特性

- **断点续传**：自动支持，中断后重跑同一命令继续下载
- **并发下载**：默认多线程高速下载
- **目录下载**：递归下载整个目录树
- **过滤下载**：可配合 `match` 确定文件列表后再下载

---

## 八、获取下载直链

```bash
# 获取文件下载直链（有效期约30分钟）
~/bin/BaiduPCS-Go.exe locate /网盘/文件.zip

# 获取多个文件直链
~/bin/BaiduPCS-Go.exe locate /文件1 /文件2
```

直链可用于：
- 配合 `aria2c` / `wget` / `curl` 等工具下载
- 分享给他人直接下载（注意有效期）
- 在服务器端拉取文件

---

## 九、分享与转存

```bash
# 创建分享链接
~/bin/BaiduPCS-Go.exe share /文件路径

# 列出已创建的分享
~/bin/BaiduPCS-Go.exe share list

# 取消分享
~/bin/BaiduPCS-Go.exe share cancel SHARE_ID

# 转存他人分享的文件（需要分享链接和提取码）
~/bin/BaiduPCS-Go.exe transfer 分享链接 提取码

# 示例
~/bin/BaiduPCS-Go.exe transfer https://pan.baidu.com/s/1xxx abcd
```

---

## 十、离线下载

```bash
# HTTP/HTTPS 离线下载
~/bin/BaiduPCS-Go.exe offlinedl add http://example.com/file.zip /网盘/目标目录/

# BT / 磁力链接离线下载
~/bin/BaiduPCS-Go.exe offlinedl add magnet:?xt=urn:btih:xxx /网盘/目标目录/

# 电驴链接
~/bin/BaiduPCS-Go.exe offlinedl add ed2k://xxx /网盘/目标目录/

# 查看离线下载任务列表
~/bin/BaiduPCS-Go.exe offlinedl list

# 查询离线下载任务状态
~/bin/BaiduPCS-Go.exe offlinedl query TASK_ID

# 删除离线下载任务
~/bin/BaiduPCS-Go.exe offlinedl delete TASK_ID
```

---

## 十一、回收站管理

```bash
# 查看回收站
~/bin/BaiduPCS-Go.exe recycle

# 从回收站恢复文件
~/bin/BaiduPCS-Go.exe recycle restore /原路径/文件

# 清空回收站
~/bin/BaiduPCS-Go.exe recycle delete

# 列出回收站文件
~/bin/BaiduPCS-Go.exe recycle ls
```

---

## 十二、配置项

```bash
# 查看当前配置
~/bin/BaiduPCS-Go.exe config

# 设置下载目录
~/bin/BaiduPCS-Go.exe config set -savedir "D:/百度网盘下载"

# 设置最大下载并发数
~/bin/BaiduPCS-Go.exe config set -max_download_parallel=5

# 设置最大上传并发数
~/bin/BaiduPCS-Go.exe config set -max_upload_parallel=3

# 设置下载缓存大小（单位: KB）
~/bin/BaiduPCS-Go.exe config set -cache_size=65536

# 启用/禁用调试模式
~/bin/BaiduPCS-Go.exe config set -verbose=true
~/bin/BaiduPCS-Go.exe config set -verbose=false

# 设置代理
~/bin/BaiduPCS-Go.exe config set -proxy="http://127.0.0.1:7890"

# 恢复默认配置
~/bin/BaiduPCS-Go.exe config reset
```

### 常用配置项一览

| 配置项 | 默认值 | 说明 |
|--------|--------|------|
| `savedir` | 当前目录 | 下载文件的默认保存路径 |
| `max_parallel` | 1 | ⚠️ 非 SVIP 不可 > 1，免费用户只能单线程下载 |
| `max_download_load` | 1 | 同时进行下载文件的最大数量 |
| `max_upload_parallel` | 2 | 最大同时上传文件数 |
| `cache_size` | 65536 (64MB) | 下载缓存大小（KB） |
| `verbose` | false | 调试模式 |
| `proxy` | 空 | HTTP 代理地址 |

---

## 十三、实用工具

```bash
# 获取本地文件的秒传信息（当前秒传功能已失效）
~/bin/BaiduPCS-Go.exe sumfile /本地/文件.zip

# 检测程序更新
~/bin/BaiduPCS-Go.exe update

# 显示程序环境变量
~/bin/BaiduPCS-Go.exe env

# 清屏
~/bin/BaiduPCS-Go.exe clear

# 执行系统命令（不退出程序）
~/bin/BaiduPCS-Go.exe run 系统命令

# 导出文件/目录信息
~/bin/BaiduPCS-Go.exe export /文件路径
```

---

## 十四、完整工作流示例

### 场景 A：日常备份文件到百度网盘

```bash
# 1. 登录
~/bin/BaiduPCS-Go.exe login -cookies="BDUSS=xxx; STOKEN=yyy; BAIDUID=zzz;"

# 2. 查看配额
~/bin/BaiduPCS-Go.exe quota

# 3. 创建备份目录
~/bin/BaiduPCS-Go.exe mkdir /我的备份/2026-07

# 4. 上传文件
~/bin/BaiduPCS-Go.exe upload "C:/重要文档.docx" "C:/照片合集.zip" /我的备份/2026-07/

# 5. 验证
~/bin/BaiduPCS-Go.exe ls /我的备份/2026-07/
```

### 场景 B：从网盘下载资料到本地

```bash
# 1. 先搜索要找的文件
~/bin/BaiduPCS-Go.exe search 雅思

# 2. 设置下载目录
~/bin/BaiduPCS-Go.exe config set -savedir "D:/学习资料"

# 3. 下载找到的文件
~/bin/BaiduPCS-Go.exe download /2026/雅思/顾家北手把手教你雅思写作.pdf

# 4. 获取直链用其他工具下载（适合大文件）
~/bin/BaiduPCS-Go.exe locate /2026/雅思/顾家北手把手教你雅思写作.pdf
```

### 场景 C：转存他人分享的资源

```bash
# 假设拿到一个分享链接
~/bin/BaiduPCS-Go.exe transfer https://pan.baidu.com/s/1xxx 提取码
# 文件会被转存到网盘根目录 /我的资源/ 下
```

### 场景 D：磁力链接离线下载到网盘

```bash
~/bin/BaiduPCS-Go.exe offlinedl add "magnet:?xt=urn:btih:xxx" /资源/
~/bin/BaiduPCS-Go.exe offlinedl list   # 查看进度
```

---

## 十五、错误码与排查

| 错误码 | 含义 | 解决方法 |
|--------|------|---------|
| `50052` | 系统繁忙，风控拦截 | 换 Cookie 登录，或稍后再试 |
| `31062` | 文件名无效 / 路径编码问题 | 确认路径名无特殊字符，用 `/` 开头 |
| `31326` | 文件不存在 | 检查路径是否正确 |
| `31328` | 文件已存在 | 先 `rm` 或用 `-overwrite` |
| `9029` | Access Token 过期 | 重新登录或刷新 token |
| `31045` | 操作过于频繁 | 降低操作频率，等待 1-2 分钟 |
| `31062` | 路径编码问题（Windows Git Bash 下 `cd` 中文目录名报此错） | 改用绝对路径操作：直接用 `ls /目录名/` 替代先 `cd` 再 `ls` |

### Windows Git Bash 已知问题

Git Bash 下对含中文的路径执行 `cd`、`meta`、`tree`、`ll` 可能报 `31062` 错误。**解决方法：始终用绝对路径**。

```bash
# ❌ 不工作（Git Bash）
~/bin/BaiduPCS-Go.exe cd /学习资料
~/bin/BaiduPCS-Go.exe ls

# ✅ 正常工作
~/bin/BaiduPCS-Go.exe ls /学习资料/
~/bin/BaiduPCS-Go.exe search 关键词
~/bin/BaiduPCS-Go.exe upload /本地/文件.zip /网盘/目录/
~/bin/BaiduPCS-Go.exe download /网盘/目录/文件.zip -savedir "D:/"
```

---

## 十六、注意事项

- **路径必须以 `/` 开头**，表示网盘根目录
- **Cookie 会过期**，过期后需重新登录
- **API 有频率限制**，不要短时间内大量并发操作
- **免费用户下载限速**，API 同样受百度限速策略影响
- **禁止行为**：百度禁止用个人网盘搭建图床、网盘迁移工具或企业建站
- **上传路径限制**：旧版 API 仅限 `/apps/` 目录，新版 xpan API 支持任意目录
