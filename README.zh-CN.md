# 3D 圣经博物馆 · 开源 Blender 模型

<p align="center"><a href="README.md">English</a> · <a href="README.he.md">עברית</a> · <a href="README.el.md">Ελληνικά</a> · <a href="README.de.md">Deutsch</a> · <a href="README.es.md">Español</a> · <a href="README.pt.md">Português</a> · <a href="README.fr.md">Français</a> · <a href="README.zh-TW.md">繁體中文</a> · <b>简体中文</b></p>

[![License: CC BY-SA 4.0](https://img.shields.io/badge/license-CC%20BY--SA%204.0-blue.svg)](LICENSE)

圣经与早期教会历史地点的可编辑 Blender 模型。模型引用的每一份资料都附有署名和原始链接。线上展馆 **[3dbiblemuseum.org](https://3dbiblemuseum.org/cn)** 用的就是这些模型。

**[参观展馆](https://3dbiblemuseum.org/cn)** · **[走进第二圣殿](https://3dbiblemuseum.org/jerusalem?lang=zh-CN)** · **[审核、指正与贡献](#审核指正与贡献)**

![第二圣殿的殿廊与内院](previews/second-temple.jpg)

| 大剧场，1 世纪中叶 | 大剧场，2 世纪中叶 | 圣约翰大殿，6 世纪后期 |
| --- | --- | --- |
| ![保罗时代的以弗所剧场](previews/great-theatre-1st-century.jpg) | ![改建后的罗马剧场](previews/great-theatre-2nd-century.jpg) | ![阿亚苏鲁克山上的圆顶大殿](previews/basilica-of-st-john.jpg) |

## 模型

| 地点 | 建筑 | 连同周围环境 | 署名 |
| --- | --- | --- | --- |
| 耶路撒冷，约公元 66 年 | [second-temple.blend](models/01-jerusalem-second-temple/second-temple.blend) | [second-temple-surroundings.blend](models/01-jerusalem-second-temple/second-temple-surroundings.blend) | [引用资料](models/01-jerusalem-second-temple/CREDITS.md) |
| 以弗所，1 世纪中叶 | [great-theatre-1st-century.blend](models/02-ephesus/great-theatre-1st-century.blend) | [great-theatre-1st-century-surroundings.blend](models/02-ephesus/great-theatre-1st-century-surroundings.blend) | [引用资料](models/02-ephesus/CREDITS.md) |
| 以弗所，2 世纪中叶 | [great-theatre-2nd-century.blend](models/02-ephesus/great-theatre-2nd-century.blend) | [great-theatre-2nd-century-surroundings.blend](models/02-ephesus/great-theatre-2nd-century-surroundings.blend) | [引用资料](models/02-ephesus/CREDITS.md) |
| 以弗所，6 世纪后期 | [basilica-of-st-john.blend](models/02-ephesus/basilica-of-st-john.blend) | [basilica-of-st-john-surroundings.blend](models/02-ephesus/basilica-of-st-john-surroundings.blend) | [引用资料](models/02-ephesus/CREDITS.md) |

第二圣殿和[以弗所](https://3dbiblemuseum.org/ephesus?lang=zh-CN)都已在网站开放。模型也可以在这里下载。

网站、语音导览和影片提供九种语言：英文、希伯来文、希腊文、德文、西班牙文、葡萄牙文、法文、繁体中文和简体中文。

## 打开模型

在[仓库首页](https://github.com/leveo/3dbiblemuseum-open-source)点 **Code › Download ZIP**，可以一次下载全部模型（约 200 MB），不需要会用 Git。只要一个文件时，在上表选中它，再点 **Download raw file**。请用 Blender 5.2 或更新版本打开。贴图已打包在建筑文件里。带 `surroundings` 的文件会链接旁边的建筑文件，两者须放在同一个文件夹。

- 1 个单位等于 1 米，Z 轴向上。
- 集合把复原部分、推测补配和展陈部件分开。
- 建筑文件里，每个物体的自定义属性都有编号 `id`、所属构件 `component` 和名称 `title`。
- 第二圣殿的殿廊门洞有两种方案，依据不同的古代记载。每次只显示一种：`B · 14A`，或两个 `14B` 集合。打开时默认显示 `14A`。
- 在同一个文件里，用 **Scene › Custom Properties › Walk openings** 打开殿门并拉开前面的帷幕。
- 至圣所内部依据《米示拿》制作：两道幔子、贴金片的墙面和一块低矮的石头。原文没有写明的尺寸和纹样由我们提出方案。
- 外面的圣所大厅里有灯台、摆着陈设饼的桌子和香坛。摆放次序依据圣经和拉比文献，具体距离由我们选定。
- 大祭司站在祭坛旁，身边是献燔祭的绵羊。大厅里也有同一位大祭司。另外六种祭物隐藏在 `B · 11B` 集合里，每次显示一种，并把绵羊隐藏。
- 周围环境文件的时间轴上有季节与日照时刻的标记。

## 可信程度

这些模型是参考研究资料的复原，不是测绘成果。建筑的大部分已经不存。证据不足的地方由我们提出方案，有些部位学界意见不一，我们只能选取其一。周围环境里的房屋、树木和植被仅作示意。署名中的作者和机构没有审核或认可本项目，目前也还没有独立专家审核过这些模型。

模型由 3D 圣经博物馆借助 OpenAI Codex、Anthropic 的 Claude、Blender 和 Python 制作。第二圣殿里的大祭司、部分动物和盛面的器皿，最初是用 Tripo Studio 生成的网格。绵羊和公牛改自 Grab3D 的 CC0 模型，各处周围环境里的树木用 ProcThreeTree 生成。[署名页](models/01-jerusalem-second-temple/CREDITS.md)列出了这些素材和各自的许可。

网站和本页的译文由人工智能辅助完成。新增的希伯来文、希腊文、德文、西班牙文、葡萄牙文、法文和繁体中文七种语言，仍待独立专家及母语人士审校。

## 审核、指正与贡献

我们期待专业人士来检验这些模型。如果你从事考古、古代史、圣经或犹太研究、建筑或文物保护，你的判断对我们最有帮助。也非常欢迎博物馆和有经验的建模者参与。

- **审核。** 对照史料核对一个尺寸、一道墙或一整座建筑。成立的地方和不成立的地方，都请告诉我们。
- **指正。** 指出哪里有误，以及哪份资料可以证明。
- **贡献。** 带来我们漏掉的论文、你自己的研究、对平面图更好的解读，或者一个新地点的建议。

请[提交 issue](https://github.com/leveo/3dbiblemuseum-open-source/issues/new)，写明模型、物体的 `id` 和可以查证的出处。不想公开的话，可以用[网站表单](https://3dbiblemuseum.org/about?lang=zh-CN&kind=review#contribute)，或写信到 [contributions@3dbiblemuseum.org](mailto:contributions@3dbiblemuseum.org)。

第二圣殿的[研究模式](https://3dbiblemuseum.org/jerusalem?lang=zh-CN&audience=research)逐件列出依据、其他解读和未知之处。[关于本馆](https://3dbiblemuseum.org/about?lang=zh-CN)说明了我们的做法和 AI 的分工。

**提交之后。** 我们会对照出处逐条核实。这里的文件由博物馆的制作仓库导出，修正会随下一版发布。所以对 `.blend` 的修改请通过 issue 提出，不要提交 pull request。

如果你愿意，我们会把你的名字写入署名。你提交的内容仍归你所有。提交即表示你同意我们把它用于展览、出版物和这些模型，适用它们各自的许可。

## 许可

Copyright (C) 2026 3dbiblemuseum.

模型、贴图和预览图以[知识共享 署名—相同方式共享 4.0 国际许可协议](https://creativecommons.org/licenses/by-sa/4.0/deed.zh-hans)（CC BY-SA 4.0）授权。你可以分享和改编，也可以商用，条件是：

- 署名，并附上许可协议的链接
- 说明做了哪些修改
- 改编后的模型以相同协议分享。

可以直接复制的署名：

> 3dbiblemuseum, CC BY-SA 4.0, https://github.com/leveo/3dbiblemuseum-open-source

**图片和视频只需署名。** 这是我们额外给予的许可：用模型渲染的内容，例如幻灯片、视频或印刷页，不必采用相同协议。

以上说明不构成法律意见，以 [`LICENSE`](LICENSE) 为准。

署名中的资料属于各自的作者，适用各自的许可条件。每个 `.blend` 里都有名为 `LICENCE AND CREDITS` 的文本块，内容是同一份署名。
