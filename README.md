# Codex Prism · Project Organizer

这不是额度监控插件，而是 **Codex 原生项目分组整理插件**。它通过桌面端提供的项目与侧栏工具，将现有项目归类到命名分组中，不替换 Codex 客户端 UI。

## 能实现的结构

```text
📂 工作（原生自定义分组）
   ├─ 项目 A
   │  ├─ 会话 1
   │  └─ 会话 2
   └─ 项目 B
📂 学习（原生自定义分组）
   └─ 项目 C
```

- 自动查找、创建或复用自定义分组
- 将已有项目移入指定分组
- 先预览分类建议，只有明确指定的项目才移动
- 校验移动结果，保留原项目路径、Git 仓库、聊天记录，不合并项目权限
- 不依赖账号 Token、客户端注入、修改 ASAR 或非公开私有存储

**限制：** 官方原生分组目前只允许「自定义分组 → 项目 → 会话」，不能创建「工作 → 客户 → 子客户 → 项目」这样的任意嵌套分组。此插件不会伪装成任意多级侧栏扩展。桌面端需要提供项目和侧栏管理工具；不支持这些工具的客户端只能阅读指引。参见 [官方嵌套项目需求](https://github.com/openai/codex/issues/33304)、[官方嵌套分组需求](https://github.com/openai/codex/issues/54852) 和 [插件文档](https://developers.openai.com/plugins/build/plugins)。

## 安装

在支持 Codex 插件市场的客户端中添加 GitHub Marketplace：

```bash
codex plugin marketplace add yangshd66/codex-prism-suite
codex plugin add project-organizer@codex-prism-suite
```

也可克隆仓库后从本地 Marketplace 安装：

```bash
git clone https://github.com/yangshd66/codex-prism-suite.git
cd codex-prism-suite
codex plugin marketplace add .
codex plugin add project-organizer@codex-prism-suite
```

在 ChatGPT/Codex 桌面端重启后进入 Plugins，选择相应来源并安装 Project Organizer。新建 Codex 会话，输入：

> @Project Organizer 帮我创建工作分组，将项目 A 和项目 B 移进去；其他项目保持不变。

还可以先让它预览分类建议。不会因为安装插件自动移动项目。

## 实现

`plugins/project-organizer/skills/project-organizer/SKILL.md` 中是工作流。插件只调用宿主提供的项目与侧栏管理能力。如果宿主工具不可用，插件会说明限制，不会修改本地配置文件。不需要额外的 MCP 服务。

灵感来自 Agy Prism Suite 的项目组织思路；本实现未复制其代码或资源。
