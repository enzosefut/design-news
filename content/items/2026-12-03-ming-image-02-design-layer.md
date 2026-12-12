---
date: '2026-12-03'
slug: ming-image-02-design-layer
category: ai
title: '蚂蚁百灵开源 Ming-Image-0.2-Design-Layer：把平面图拆成可编辑的 RGBA 图层，并支持角色绑定和框选提取'
author: '蚂蚁百灵'
deck: '可拆图层的 0.2-Design-Layer 以 MIT 许可证放出，能按角色绑定拆层，也能按框提取前景。'
tweet: 'https://x.com/i/status/2128099860029259904'
official: 'https://huggingface.co/inclusionAI/Ming-Image-0.2-Design-Layer'
tweetId: '2128099860029259904'
tag: '可拆图层的 0.2-Design-Layer 以 MIT 许可证放出，能按角色绑定拆层，也能按框提取前景。'
primaryLabel: 打开模型卡
preferStillHero: true
gallery:
  - 2128099860029259904-poster.jpg
  - extra-ming-image-02-design-layer-hero.png
  - extra-ming-image-02-design-layer-off1.webp
  - extra-ming-image-02-design-layer-off2.webp
  - extra-ming-image-02-design-layer-off3.webp
---

此前日报写过：Ming-Image-0.2-Design 已有权重和浏览器 Demo，但可拆图层的 Layer 版本一直未开源。12 月 2 日 20:11（Asia/Shanghai），官方账号 @AntLingAGI 宣布：Ming-Image-0.2-Design-Layer 以 MIT 许可证开源。这是 6B 的 DiT 模型，把一张平面图拆成可独立编辑的透明 RGBA 图层。相比 0.1-Layer，官方写明新增两项能力：一是面向 2D 绑定和动画的角色分解，按前后遮挡顺序拆出帽子、头发、五官、四肢、服装和背景；二是按归一化 `xyxy` 框（0–999，对应 1000×1000 坐标系）直接提取指定前景物体，不必再改写提示词。官方预览里，一张角色插画被拆成 35 个子图层，再叠回原图。
