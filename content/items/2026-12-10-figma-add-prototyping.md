---
date: '2026-12-10'
slug: figma-add-prototyping
category: ai
title: 'Figma 新增 Agent Skill：figma-add-prototyping，让 agent 接线原生原型交互'
author: 'Figma'
deck: 'coding agent 通过 use_figma 和 Interactivity API 创建、修改、删除原生原型交互；旧的 Reactions API 在这个运行时不可用。'
official: 'https://github.com/figma/mcp-server-guide/blob/main/skills/figma-add-prototyping/SKILL.md'
tag: 'coding agent 通过 use_figma 和 Interactivity API 创建、修改、删除原生原型交互；旧的 Reactions API 在这个运行时不可用。'
primaryLabel: 打开 skill 原文
preferStillHero: true
gallery: []
---

Figma 在 12 月 10 日 02:03（Asia/Shanghai）把 MCP 插件仓库的 skills 更新到 2.2.261，新增 figma-add-prototyping。它和 figma-use 一起用，让 agent 接线点击跳转、overlay、组件状态、变量和原型过渡。检查已有交互用 get_interaction_context；改完要读回交互数据，截图不能验证接线。
