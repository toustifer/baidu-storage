# Baidu Storage — Claude Code Skill

> 百度网盘 CLI 操作手册 — 适用于 [Claude Code](https://claude.ai/code) 的 AI 技能包。

基于开源项目 **BaiduPCS-Go** 封装，让 AI 助手能够通过自然语言指令操作百度网盘。

---

## 功能

- 文件上传/下载/管理
- 目录导航与搜索
- 分享与转存
- 离线下载（HTTP/BT/磁力链接）
- 回收站管理
- 多账号登录切换
- 文件直链获取

## 依赖

本技能依赖以下开源项目：

| 项目 | 仓库 | 说明 |
|------|------|------|
| **BaiduPCS-Go** | [qjfoidnh/BaiduPCS-Go](https://github.com/qjfoidnh/BaiduPCS-Go) | 百度网盘命令行客户端（v4.0.1） |

### 安装 BaiduPCS-Go

```bash
# Windows (x64)
curl -L -o /tmp/BaiduPCS-Go.zip "https://github.com/qjfoidnh/BaiduPCS-Go/releases/download/v4.0.1/BaiduPCS-Go-v4.0.1-windows-x64.zip"
unzip -o /tmp/BaiduPCS-Go.zip -d /tmp/BaiduPCS-Go/
mkdir -p ~/bin
cp /tmp/BaiduPCS-Go/BaiduPCS-Go-v4.0.1-windows-x64/BaiduPCS-Go.exe ~/bin/

# macOS / Linux
go install github.com/qjfoidnh/BaiduPCS-Go@latest
```

## 安装（Claude Code Skills）

```bash
# 将本项目克隆到 Claude Code skills 目录
git clone https://github.com/你的用户名/baidu-storage ~/.claude/skills/baidu-storage
```

然后在 Claude Code 中即可通过自然语言使用：

> *"帮我上传文件到百度网盘"*
> *"搜索网盘里的资料"*
> *"备份这个目录到百度网盘"*

## 使用

AI 助手会根据以下工作流自动操作：

1. 检查 BaiduPCS-Go 是否安装
2. 检查登录状态，未登录引导 Cookie 登录
3. 根据用户意图执行对应命令
4. 处理错误码和路径编码问题

详细命令参考 [SKILL.md](./SKILL.md)。

## 登录

支持多种登录方式（推荐 Cookie 登录）：

```bash
BaiduPCS-Go.exe login -cookies="BDUSS=xxx; STOKEN=yyy; BAIDUID=zzz;"
```

## 注意事项

- 路径必须以 `/` 开头表示网盘根目录
- Cookie 会过期，需重新登录
- API 有频率限制，避免短时间内大量并发操作
- 免费用户下载限速

## License

[MIT](./LICENSE)

## 致谢

- [qjfoidnh/BaiduPCS-Go](https://github.com/qjfoidnh/BaiduPCS-Go) — 本技能的核心依赖，提供百度网盘 CLI 能力
