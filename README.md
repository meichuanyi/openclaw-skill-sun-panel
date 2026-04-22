# OpenClaw Skill: Sun-Panel

Sun-Panel 导航面板操作技能，帮助 AI Agent 通过 API 操作 Sun-Panel。

## 功能

- ✅ 添加网站/快捷方式
- ✅ 创建和管理分组
- ✅ 智能图标推荐
- ✅ 自动获取网站 Favicon
- ✅ 批量添加图标

## 安装

```bash
openclaw skills install sun-panel
```

## 配置

首次使用时，AI Agent 会引导你创建配置文件 `~/.openclaw/skills/sun-panel/config.json`：

```json
{
  "url": "http://your-sunpanel-host:3002",
  "username": "your_username",
  "password": "your_password"
}
```

## 使用示例

告诉 AI Agent：

- "帮我添加 GitHub 网站"
- "创建一个 AI工具 分组"
- "添加 ChatGPT、Claude、Gemini 到 AI工具分组"
- "帮我整理导航面板"

## 支持的图标

使用 Iconify 图标库（推荐 Material Design Icons）：

- `mdi:github` - GitHub
- `mdi:robot` - AI/机器人
- `mdi:video` - 视频
- `mdi:cloud` - 云服务
- 更多图标搜索: https://icon-sets.iconify.design/

## 作者

OpenClaw Community

## 许可证

MIT