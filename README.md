![中山大学 SYSUThesis](assets/banner-b8.png)

# 中山大学学位论文 LaTeX 模板

## 首选模板 · [SYSUThesis 本硕博通用版](https://github.com/sysuthesis/sysuthesis-general)

本科、硕士和博士论文共用一份正文，可分别生成盲审稿、电子稿和双面印刷稿。本科默认采用 GB/T 7714—2015 顺序编码制，硕士和博士默认采用 2025 顺序编码制。院系另有要求时可切换样式。

[快速开始](https://github.com/sysuthesis/sysuthesis-general#快速开始) · [中文写作指南](https://github.com/sysuthesis/sysuthesis-general/blob/main/docs/guide.md) · [格式规范对照](https://github.com/sysuthesis/sysuthesis-general/blob/main/docs/requirements.md) · [问题反馈](https://github.com/sysuthesis/sysuthesis-general/issues/new/choose) · [参与贡献](https://github.com/sysuthesis/sysuthesis-general/blob/main/CONTRIBUTING.md)

### 开始写作

- **本地编译**　[下载仓库源码](https://github.com/sysuthesis/sysuthesis-general/archive/refs/heads/main.zip)，解压后在项目根目录运行 `./build-docker master blind`，打开 `build/master-blind.pdf`。需要先安装并启动 Docker。
- **Overleaf 或 TeXPage**　在[发行页](https://github.com/sysuthesis/sysuthesis-general/releases)选择含 `sysuthesis-online.zip` 的版本，把写作包直接导入在线编辑器，用 XeLaTeX 编译 `main.tex`。如果还没有附件，请先用 `git clone https://github.com/sysuthesis/sysuthesis-general.git` 克隆仓库，再按[本地打包说明](https://github.com/sysuthesis/sysuthesis-general/blob/main/docs/distribution.md#维护与验证)生成写作包。仓库源码 ZIP 和写作包的入口不同。
- **本地 TeX Live 或 MacTeX**　参阅[安装说明](https://github.com/sysuthesis/sysuthesis-general/blob/main/docs/distribution.md#本地安装)，了解写作包与 CTAN 格式包的依赖。

### 使用手册与排版练习册

| 阅读内容 | 入口 |
| --- | --- |
| 使用手册 · 项目设置、前置页、文献样式、盲审与签字页 | [手册源码](https://github.com/sysuthesis/sysuthesis-general/tree/main/packaging/manual) · [跟做一次完整修改](https://github.com/sysuthesis/sysuthesis-general/blob/main/docs/guide.md#跟做一次完整修改) |
| 排版练习册 · LaTeX 入门、公式、代码、12 种图表与 20 条文献示例 | [练习册源码](https://github.com/sysuthesis/sysuthesis-general/blob/main/example/workbook.tex) · [图表源码](https://github.com/sysuthesis/sysuthesis-general/tree/main/example/charts) · [编译说明](https://github.com/sysuthesis/sysuthesis-general#排版练习册) |

在[发行页](https://github.com/sysuthesis/sysuthesis-general/releases)展开 Assets，可按文件名查找 `sysuthesis-manual.pdf` 和 `sysuthesis-workbook.pdf`。本地运行 `./build-docker workbook` 也可生成练习册。

### 论文示例

三种学位围绕校园自习室的同一组模拟数据，逐步展示从观测记录到研究结论的写法。下表链接打开各版本的编译入口。运行 `./build-docker` 可一次生成九份 PDF。

| 学位 | 示例重点 | 盲审稿 | 电子稿 | 印刷稿 |
| --- | --- | --- | --- | --- |
| 本科 | 多日观测与工作日、周末对比 | [blind](https://github.com/sysuthesis/sysuthesis-general/blob/main/example/bachelor-blind.tex) | [electronic](https://github.com/sysuthesis/sysuthesis-general/blob/main/example/bachelor-electronic.tex) | [print](https://github.com/sysuthesis/sysuthesis-general/blob/main/example/bachelor-print.tex) |
| 硕士 | 分层加权与敏感性分析 | [blind](https://github.com/sysuthesis/sysuthesis-general/blob/main/example/master-blind.tex) | [electronic](https://github.com/sysuthesis/sysuthesis-general/blob/main/example/master-electronic.tex) | [print](https://github.com/sysuthesis/sysuthesis-general/blob/main/example/master-print.tex) |
| 博士 | 缺失数据的上下界推导与反例 | [blind](https://github.com/sysuthesis/sysuthesis-general/blob/main/example/doctor-blind.tex) | [electronic](https://github.com/sysuthesis/sysuthesis-general/blob/main/example/doctor-electronic.tex) | [print](https://github.com/sysuthesis/sysuthesis-general/blob/main/example/doctor-print.tex) |

本项目由校友社区维护，提供非官方模板。请按所在学院当届通知核对格式、匿名范围和签字要求。

## MBA 与其他模板

| 写作需求 | 模板 | 从哪里开始 |
| --- | --- | --- |
| 工商管理硕士（MBA） | [mbathesis](https://github.com/sysuthesis/mbathesis) | 参照门店排班示例，使用 XeLaTeX 和 Biber，支持 Docker 编译 |
| 本科与研究生通用排版 | [irenier](https://github.com/sysuthesis/sysuthesis-irenier) | LaTeX3 模板，提供 CTAN 安装说明及在线示例 |
| 学位论文、博士后报告与答辩 | [DapengFeng](https://github.com/sysuthesis/sysuthesis-dapengfeng) | 包含 LyX 示例、使用手册及 Beamer 幻灯片 |
| 本科毕业设计与研究生论文 | [marc-antoine233](https://github.com/sysuthesis/sysuthesis-marc-antoine233) | 通过 `sysusetup.tex` 配置论文信息 |
| 研究生论文与开题报告 | [yanghw8](https://github.com/sysuthesis/sysuthesis-yanghw8) | 分别从 `thesis.tex` 与 `proposal.tex` 开始 |
| 使用 BibLaTeX 与 Biber 的研究生论文 | [xsro](https://github.com/sysuthesis/sysuthesis-xsro) | 主文件为 `main.tex` |
| 硕博论文分章写作 | [ekli-sysu](https://github.com/sysuthesis/sysuthesis-ekli-sysu) | 用 `info.tex` 设置论文信息，按章编辑正文 |
| 航空航天学院硕士论文 | [CheapMeow](https://github.com/sysuthesis/sysuthesis-cheapmeow) | 参照 2026 届学院适配说明 |
| 本科与硕士独立示例 | [zhibo](https://github.com/sysuthesis/sysuthesis-zhibo) | 分别查看 `bachelor/` 与 `master/` |
| 早期模板与版本沿革 | [WideLee 历史档案](https://github.com/sysuthesis/sysuthesis-widelee) | 查阅 2011 年 Weishi、QHN 和 Alex 版本 |

各模板独立维护。请在选定仓库中查阅编译步骤、上游来源和许可说明。

本项目的主要维护者是中山大学 MBA 2012 级校友，目前旅居加拿大。
