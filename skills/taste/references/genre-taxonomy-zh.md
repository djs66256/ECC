# 视觉流派分类法 (Visual-Genre Taxonomy)

从参考语料库（一次大型生成视觉风格库的浏览，外加一组收藏的 angelcore/hyperpop 短视频）中提炼出的命名流派目录。每个名称实际上都是一个**完整的 prompt + 等级预设**：选择其一，即将其调色板、纹理、光照和主题作为一个整体继承。

将其用作挑选器。选择**一个主要**流派和**至多一个点缀**。主文档 `SKILL.md` 将这些流派归入家族，并映射到当前的音乐视频项目中。

## 家族与成员

### Ethereal / divine（空灵 / 神圣）— *失重、圣洁、发光、柔和*
- **spiritualism** — 宗教图像、光环、上帝之光、虔敬
- **glacial folk** — 冷蓝 + 骨白、水晶质感、极简、宁静
- **beacons** — 黑暗中的单一光源、信号、希望
- **zen core** — 留白、静止、平衡、柔和
- **fairy tale** — 故事书风格、插画感、柔和的魔法
- **cozy blanket** — 温暖、触感、柔焦的舒适感

### Hyperpop / Y2K-cyber（超流行 / Y2K 赛博）— *光泽、铬色、霓虹、可爱赛博*
- **cyberdelia** — 迷幻赛博、高饱和、融化的数字感
- **acid house** — 锐舞图形、笑脸、高饱和酸性色彩
- **acid nora** — 酸性色调的绘画感、扭曲
- **neo aggressano** — 攻击性极繁超流行、撞色
- **new liquid** — 湿铬、液态金属、镜面反射
- **8-bit / pixel** — 复古游戏像素、抖动、低保真数字感

### Dark / occult（黑暗 / 神秘）— *高对比、不祥、颗粒感*
- **dark academia** — 忧郁书卷气、棕褐色、烛光、哥特风格
- **smoke nostalgia** — 朦胧、烟雾缭绕、褪色的记忆
- **communist core** — 红星、宣传海报、醒目的红/黑
- **abstract tech** — 示意图、冷感、技术抽象
- **microzoathic** — 奇异的有机黑暗微观形态

### Retro / print（复古 / 印刷）— *平面、图形化、半色调、怀旧*
- **retro surfers** — 60–70 年代冲浪风、阳光褪色、海滩感
- **art deco** — 几何金色、1920 年代优雅、对称
- **adventure pulp** — 低俗漫画封面、戏剧化、复古
- **classic advertising** — 世纪中叶广告插画
- **magazine collage** — 剪纸、编辑拼贴、层次感
- **bumper stickers** — 贴纸轰炸、俗气、多层贴花
- **retro print / riso** — 有限色印刷、半色调、套印不准
- **neo lisboa** — 瓷砖、阿兹勒赫风格、地中海印刷
- **factory pomo** — 后现代工业图形
- **2026 austurbano** — 近未来都市编辑风

### Organic / textural（有机 / 纹理）— *触感、微观、编织、湿润*
- **microbiology core** — 细胞、微生物、培养皿纹理
- **weaving patterns** — 编织纤维、纺织品、交错
- **fruitage retro** — 水果/农产品、高饱和、光泽静物
- **pacific punk wave** — 湿润、海洋感、水洗图形
- **shape design** — 大胆平涂形状、包豪斯式形态
- **colour fusion** — 渐变融合、色域

### Systemic / data（系统 / 数据）— *网格化、生成式、示意图*
- **numbers** — 数字排版、账册、计数
- **mazes** — 迷宫、路径、网格谜题
- **code web** — 节点图、网络、连接
- **heatmap** — 热力图色彩映射、数据渐变
- **the builds** — 构造/蓝图、建筑系统
- **multilayer** — 堆叠透明层、纵深
- **scrapbooking** — 拼贴纪念品、多层短暂物件

### Cultural / kitsch（文化 / 媚俗）— *张扬、特定、指涉性*
- **catholic kitsch** — 虔敬媚俗、镀金圣像
- **mexendero / megadero / cubanista** — 拉丁美洲本土图形
- **asian chic / asian store** — 东亚零售/流行本土风格
- **battle of culture** — 文化图样碰撞
- **premium brands** — 奢华包装、精致商业感
- **pro collectibles** — 集换式卡牌/收藏品画框
- **diaper design / suburbia / ivy league / sharp preppy** — 美国郊区/预科生文化
- **carnival difference** — 节庆、极繁庆祝
- **men x soft club / faces** — 肖像导向、柔和俱乐部
- **gomu / proteum aero / ice core / visual hex / vidcoms / anti-ai / photo-first** — 观察到的杂项预设

> 部分预设名称的准确拼写/成员来自低分辨率屏幕截图，可能与源应用标签略有出入。**家族**是持久且可复用的层次；将个别名称视为灵感标签，而非规范 ID。

## 如何将流派用作预设

1. 选择与该段的情感任务相匹配的流派（参见 `SKILL.md` 中的镜头计划）。
2. 将其转换为 fal.ai 的 prompt，方式为组合：*其调色板 + 其纹理 + 其主题*，然后追加项目的全局后缀（`9:16, cinematic, film grain, volumetric light, no text`）。
3. 保留一个点缀色；生成 6–10 张；保留 2–3 张。
4. 切勿在同一个段落中混合超过一个主要加一个点缀，否则剪辑将失去连贯性。
