> [在线阅读版](https://caciniep.github.io/music-research/) · [源仓库](https://github.com/CacinieP/music-research) · [Wiki 首页](https://github.com/CacinieP/music-research/wiki/Home)

<a name="section-e262a5ee31f17658c46f"></a>

# Music Research

[![License: CC BY 4.0](https://img.shields.io/badge/license-CC%20BY%204.0-lightgrey?style=flat-square)](https://github.com/CacinieP/music-research/blob/master/LICENSE)
[![Notes](https://img.shields.io/badge/research-notes%20%2B%20surveys-39c5bb?style=flat-square)](https://github.com/CacinieP/music-research/wiki/docs)

Music understanding & generation research repository.

[在线阅读 / GitHub Pages](https://github.com/CacinieP/music-research/wiki/Home) · [GitHub Wiki](https://github.com/CacinieP/music-research/wiki) · [审校记录](https://github.com/CacinieP/music-research/wiki/docs--review-2026-09-19) · [2026-12-14 增补](https://github.com/CacinieP/music-research/wiki/docs--review-2026-12-14)

Content reviewed on 2026-09-19 against primary papers and official documentation. Generation notes (YuE2, ACE-Step 1.5 / XL / Flash, HeartMuLa), the reading list, and the MERT2 pointer were updated on 2026-12-14 from the cited papers and official repositories. CPU examples have numerical checks; model inference and published benchmark results are not independently reproduced in this repository.

This is a curated research workspace for audio engineering, MIR, generative music, music foundation models, edge deployment, and copyright/compliance. It is meant to be useful both as a reading map and as a starting point for reproducible experiments.

<a name="section-5f161c9149882e0e1012"></a>

## Scope

- **Audio Engineering** — DSP, feature extraction, audio processing pipelines
- **Music Information Retrieval (MIR)** — tag prediction, source separation, transcription, similarity
- **Generative Models** — symbolic music generation, audio synthesis, singing voice synthesis
- **Foundation Models for Music** — large-scale pre-training, multi-modal music understanding
- **Edge Deployment** — model optimization, real-time inference, embedded hardware
- **Copyright & Compliance** — training data rights, generation infringement, legislation
- **Music Theory Fundamentals** — pitch, harmony, rhythm, melody, form — bridging theory to AI practice
- **Music Styles & Genre** — genre taxonomy, style dimensions, style-conditioned generation, cross-cultural style
- **Music Evaluation** — human evaluation protocols, automatic metrics (FAD, CLAP Score, perceptual), evaluation gaps
- **Singing Voice Synthesis** — acoustic modeling, controllable singing, voice conversion, datasets
- **Cookbook** — tested CPU examples and API-checked model recipes
- **Thoughts** — personal reflections on the field

<a name="section-bdffb6bd209551e415f9"></a>

## Directory Structure

```
docs/
  notes/                — technical research notes (EN + ZH)
    music-understanding-mir.md      — MIR survey
    music-generation.md             — generation survey
    audio-engineering.md            — audio engineering notes
    music-copyright-compliance.md   — copyright & compliance
    edge-deployment.md              — edge deployment & real-time inference
    model-reproduction-guide.md     — reproduction framework
    music-theory-fundamentals.md    — music theory fundamentals
    music-styles.md                  — music styles: genre, aesthetics, style-aware generation
    music-evaluation.md             — evaluation metrics, human protocols, benchmark gaps
    music-singing-synthesis.md      — singing voice synthesis: models, datasets, controllable singing
  surveys/              — literature reviews
    reading-guide.md    — survey reading guide: key AI music surveys annotated
  cookbook/             — practical code recipes
    recipes.md          — tested CPU examples and API-checked model recipes
datasets/               — public dataset catalog
src/                    — code structure guide & tool recommendations
references/             — curated paper lists and resources
```

<a name="section-41491c476c04cf50e9f6"></a>

## Research Notes

| Topic | EN | ZH |
|-------|----|----|
| Music Understanding / MIR | [music-understanding-mir.md](https://github.com/CacinieP/music-research/wiki/docs--notes--music-understanding-mir) | [music-understanding-mir-zh.md](https://github.com/CacinieP/music-research/wiki/docs--notes--music-understanding-mir-zh) |
| Music Generation | [music-generation.md](https://github.com/CacinieP/music-research/wiki/docs--notes--music-generation) | [music-generation-zh.md](https://github.com/CacinieP/music-research/wiki/docs--notes--music-generation-zh) |
| Audio Engineering | [audio-engineering.md](https://github.com/CacinieP/music-research/wiki/docs--notes--audio-engineering) | [audio-engineering-zh.md](https://github.com/CacinieP/music-research/wiki/docs--notes--audio-engineering-zh) |
| Copyright & Compliance | [music-copyright-compliance.md](https://github.com/CacinieP/music-research/wiki/docs--notes--music-copyright-compliance) | — (Chinese with English terms) |
| Edge Deployment | [edge-deployment.md](https://github.com/CacinieP/music-research/wiki/docs--notes--edge-deployment) | — (Chinese with English terms) |
| Model Reproduction Guide | [model-reproduction-guide.md](https://github.com/CacinieP/music-research/wiki/docs--notes--model-reproduction-guide) | — (Chinese with English terms) |
| Music Theory Fundamentals | [music-theory-fundamentals.md](https://github.com/CacinieP/music-research/wiki/docs--notes--music-theory-fundamentals) | [music-theory-fundamentals-zh.md](https://github.com/CacinieP/music-research/wiki/docs--notes--music-theory-fundamentals-zh) |
| Music Styles | [music-styles.md](https://github.com/CacinieP/music-research/wiki/docs--notes--music-styles) | [music-styles-zh.md](https://github.com/CacinieP/music-research/wiki/docs--notes--music-styles-zh) |
| Music Evaluation | [music-evaluation.md](https://github.com/CacinieP/music-research/wiki/docs--notes--music-evaluation) | [music-evaluation-zh.md](https://github.com/CacinieP/music-research/wiki/docs--notes--music-evaluation-zh) |
| Singing Voice Synthesis | [music-singing-synthesis.md](https://github.com/CacinieP/music-research/wiki/docs--notes--music-singing-synthesis) | [music-singing-synthesis-zh.md](https://github.com/CacinieP/music-research/wiki/docs--notes--music-singing-synthesis-zh) |

<a name="section-58d16a1c661ecb51d4e7"></a>

## Other Resources

- [Code Structure & Compute Guide](https://github.com/CacinieP/music-research/wiki/src) — directory structure, GPU/VRAM requirements, environment recommendations
- [Public Dataset Catalog](https://github.com/CacinieP/music-research/wiki/datasets) — download links, sizes, formats, licensing
- [References & Reading List](https://github.com/CacinieP/music-research/wiki/references) — primary papers organized by topic
- [Cookbook: Code Recipes](https://github.com/CacinieP/music-research/wiki/docs--cookbook--recipes) — tested feature/evaluation baselines and model API examples
- [Personal Thoughts](https://github.com/CacinieP/music-research/wiki/docs--thoughts--personal-thoughts) — reflections on the field, opinions, lessons learned

<a name="section-cc1d3b0234846714b0ae"></a>

## License

[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://github.com/CacinieP/music-research/blob/master/LICENSE)

---

<a name="section-51e2705cb798281beb40"></a>

# 音乐研究

[![License: CC BY 4.0](https://img.shields.io/badge/license-CC%20BY%204.0-lightgrey?style=flat-square)](https://github.com/CacinieP/music-research/blob/master/LICENSE)
[![Notes](https://img.shields.io/badge/research-notes%20%2B%20surveys-39c5bb?style=flat-square)](https://github.com/CacinieP/music-research/wiki/docs)

音乐理解与生成研究仓库。

正文于 2026-09-19 依据原论文及官方文档复核。生成笔记（YuE2、ACE-Step 1.5 / XL / Flash、HeartMuLa）、阅读列表和 MERT2 条目于 2026-12-14 按所引论文与官方仓库增补，见 [2026-12-14 增补记录](https://github.com/CacinieP/music-research/wiki/docs--review-2026-12-14)。CPU 示例经过数值验证。模型接口核对与完整模型推理、论文指标复现分开记录。

这是一个精选的研究工作空间，涵盖音频工程、音乐信息检索（MIR）、生成式音乐、音乐基础模型、边缘部署、版权与合规。既可作为阅读导航，也可作为可复现实验的起点。

<a name="section-117af5fbc79de8751d1d"></a>

## 研究范围

- **音频工程** — DSP、特征提取、音频处理管线
- **音乐信息检索（MIR）** — 标签预测、音源分离、转录、相似度
- **生成模型** — 符号音乐生成、音频合成、歌声合成
- **音乐基础模型** — 大规模预训练、多模态音乐理解
- **边缘部署** — 模型优化、实时推理、嵌入式硬件
- **版权与合规** — 训练数据权利、生成侵权、立法动态
- **乐理基础** — 音高、和声、节奏、旋律、曲式 — 乐理到 AI 的桥梁
- **音乐风格与流派** — 流派分类、风格计算维度、风格条件生成、跨文化风格
- **音乐评测** — 人类评测协议、自动指标（FAD、CLAP Score、感知指标）、评测鸿沟
- **歌声合成** — 声学建模、可控歌声生成、歌声转换、数据集

<a name="section-d5b44828a907501e21da"></a>

## 目录结构

```
docs/
  notes/                — 技术研究笔记（英文 + 中文）
    music-understanding-mir.md      — MIR 综述
    music-generation.md             — 生成综述
    audio-engineering.md            — 音频工程笔记
    music-copyright-compliance.md   — 版权与合规
    edge-deployment.md              — 边缘部署与实时推理
    model-reproduction-guide.md     — 复现框架
    music-theory-fundamentals.md    — 乐理基础
    music-styles.md                  — 音乐风格
    music-evaluation.md             — 评测方法与协议
    music-singing-synthesis.md      — 歌声合成
  surveys/              — 文献综述
    reading-guide.md    — 综述论文导读：已核实综述的解读与阅读路径
datasets/               — 公开数据集目录
src/                    — 代码结构指南与工具推荐
references/             — 精选论文列表与资源
```

<a name="section-3815f995849b9d461a53"></a>

## 研究笔记

| 主题 | 英文 | 中文 |
|------|------|------|
| 音乐理解 / MIR | [music-understanding-mir.md](https://github.com/CacinieP/music-research/wiki/docs--notes--music-understanding-mir) | [music-understanding-mir-zh.md](https://github.com/CacinieP/music-research/wiki/docs--notes--music-understanding-mir-zh) |
| 音乐生成 | [music-generation.md](https://github.com/CacinieP/music-research/wiki/docs--notes--music-generation) | [music-generation-zh.md](https://github.com/CacinieP/music-research/wiki/docs--notes--music-generation-zh) |
| 音频工程 | [audio-engineering.md](https://github.com/CacinieP/music-research/wiki/docs--notes--audio-engineering) | [audio-engineering-zh.md](https://github.com/CacinieP/music-research/wiki/docs--notes--audio-engineering-zh) |
| 版权与合规 | [music-copyright-compliance.md](https://github.com/CacinieP/music-research/wiki/docs--notes--music-copyright-compliance) | —（中文，保留英文术语） |
| 边缘部署 | [edge-deployment.md](https://github.com/CacinieP/music-research/wiki/docs--notes--edge-deployment) | —（中文，保留英文术语） |
| 模型复现指南 | [model-reproduction-guide.md](https://github.com/CacinieP/music-research/wiki/docs--notes--model-reproduction-guide) | —（中文，保留英文术语） |
| 乐理基础 | [music-theory-fundamentals.md](https://github.com/CacinieP/music-research/wiki/docs--notes--music-theory-fundamentals) | [music-theory-fundamentals-zh.md](https://github.com/CacinieP/music-research/wiki/docs--notes--music-theory-fundamentals-zh) |
| 音乐风格 | [music-styles.md](https://github.com/CacinieP/music-research/wiki/docs--notes--music-styles) | [music-styles-zh.md](https://github.com/CacinieP/music-research/wiki/docs--notes--music-styles-zh) |
| 音乐评测 | [music-evaluation.md](https://github.com/CacinieP/music-research/wiki/docs--notes--music-evaluation) | [music-evaluation-zh.md](https://github.com/CacinieP/music-research/wiki/docs--notes--music-evaluation-zh) |
| 歌声合成 | [music-singing-synthesis.md](https://github.com/CacinieP/music-research/wiki/docs--notes--music-singing-synthesis) | [music-singing-synthesis-zh.md](https://github.com/CacinieP/music-research/wiki/docs--notes--music-singing-synthesis-zh) |

<a name="section-6ba06baf174370b4f8e3"></a>

## 其他资源

- [代码结构与算力指南](https://github.com/CacinieP/music-research/wiki/src) — 目录结构、GPU/VRAM 需求、环境推荐
- [公开数据集目录](https://github.com/CacinieP/music-research/wiki/datasets) — 下载链接、大小、格式、许可
- [参考文献与阅读清单](https://github.com/CacinieP/music-research/wiki/references) — 按主题整理的原始论文

<a name="section-310c625425f014d81ab9"></a>

## 许可

[知识共享署名 4.0 国际 (CC BY 4.0)](https://github.com/CacinieP/music-research/blob/master/LICENSE)

<a name="section-942b45b5104647867f2f"></a>

## Build / 构建

本地检查和发布流程见 [PUBLISHING.md](https://github.com/CacinieP/music-research/wiki/PUBLISHING)。
