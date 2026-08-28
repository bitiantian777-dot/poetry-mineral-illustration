# Poetry Mineral Illustration

一个面向 Codex 的原创诗意插画 Skill：把中文姓名、古典诗词或简短意象转译成具有明确视觉修辞的东方矿物色插画。

它关注的不是“堆叠古风元素”，而是让图像真正解释诗意：年轮可以化作芬芳长风，歌声可以折成纸鸢，纠缠的洪流可以被青玉梳疏成九条河流。

## 特点

- **诗性优先**：先确定情感、品性或哲思，再选择画面元素。
- **视觉修辞**：支持物质转化、同形异构、时间压缩、尺度反转、拟人与镜像递归。
- **矿物色体系**：青绿、孔雀蓝、群青、朱砂、珊瑚、粉紫、月金等分层组织，而不是统一灰绿滤镜。
- **东方空间**：偏向卷轴、屏风、壁画与绘本式的扁平或浅空间。
- **防跑偏检查**：主动识别古装写真、游戏立绘、电影概念图和“纹理贴纸式国风”。
- **原创边界**：不以在世艺术家的姓名作为生成捷径，而是使用可描述、可组合的高层艺术方法。

## 安装

克隆或下载本仓库后，将整个目录复制到 Codex skills 目录：

```bash
mkdir -p ~/.codex/skills
cp -R poetry-mineral-illustration ~/.codex/skills/
```

重新启动或刷新 Codex 后即可使用。

## 使用

显式调用示例：

```text
Use $poetry-mineral-illustration to create a 3:4 poetic portrait for the name “清岚”.
```

```text
使用 $poetry-mineral-illustration，把《山居秋暝》转译成一幅青绿矿物色绘本插画。
```

```text
使用 $poetry-mineral-illustration，修正这张过于写实的古风图；保留人物与构图，把空间压平并强化诗意视觉隐喻。
```

Skill 默认允许自动发现；当请求涉及中文姓名诗意画像、诗词图像化或矿物色插画修正时，也可被自动调用。

## 工作方式

1. 解析姓名、诗句或 brief 的物象、动作、情感和哲思。
2. 选择一个主视觉锚点。
3. 设计一次可读的视觉转化。
4. 用线描、扁平空间和矿物色建立画面。
5. 生成后检查诗意、层级、材质、人物事实和尺寸。
6. 每次只针对最严重的偏差迭代。

## 目录

```text
poetry-mineral-illustration/
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
└── references/
    ├── mineral-color.md
    ├── poetic-engine.md
    ├── prompt-template.md
    └── quality-checklist.md
```

## 设计原则

> Poetry is the engine; mineral color is the material language.

一张图即使拥有纸纹、岩彩颗粒、青绿色和古装人物，也不一定具有诗性。只有当画面的物质、时间、尺度或空间发生了有意义的转化，诗意才真正进入图像。
