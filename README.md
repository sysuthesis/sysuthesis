![中山大学 SYSUThesis](assets/banner-b8.png)

# 中山大学学位论文 LaTeX 模板

## 首选模板 · [SYSUThesis 本硕博通用版](https://github.com/sysuthesis/thesis)

本科、硕士和博士论文共用一套模板。一份正文可生成盲审版、电子提交版和双面印刷版。参考文献默认采用 GB/T 7714—2025 顺序编码制，可按学院要求切换到 2015 版或 2025 著者－出版年制。

**[最新正式版与源码](https://github.com/sysuthesis/thesis/releases/latest)** · [快速开始](https://github.com/sysuthesis/thesis#快速开始) · [中文使用手册](https://github.com/sysuthesis/thesis/blob/main/docs/guide.md) · [格式规范对照](https://github.com/sysuthesis/thesis/blob/main/docs/requirements.md)

[跟做一次完整修改](https://github.com/sysuthesis/thesis/blob/main/docs/guide.md#跟做一次完整修改) · [问题反馈与建议](https://github.com/sysuthesis/thesis/issues/new/choose) · [参与贡献](https://github.com/sysuthesis/thesis/blob/main/CONTRIBUTING.md)

### 开始写作

| 编译环境 | 从最新正式版开始 |
| --- | --- |
| Overleaf / TeXPage | [下载在线项目 ZIP](https://github.com/sysuthesis/thesis/releases/latest/download/sysuthesis-online.zip) 并导入新项目，用 XeLaTeX 编译 `main.tex`。也可[直接导入 Overleaf](https://www.overleaf.com/docs?snip_uri=https%3A%2F%2Fgithub.com%2Fsysuthesis%2Fthesis%2Freleases%2Flatest%2Fdownload%2Fsysuthesis-online.zip) |
| 本地 Docker | 在[最新正式版](https://github.com/sysuthesis/thesis/releases/latest)的 Assets 下下载 **Source code (zip)**，解压后按[快速开始](https://github.com/sysuthesis/thesis#快速开始)编译 |
| 本地 TeX Live | [下载 CTAN 格式发行包](https://github.com/sysuthesis/thesis/releases/latest/download/sysuthesis-general.zip)，按[安装说明](https://github.com/sysuthesis/thesis/blob/main/docs/distribution.md)配置依赖。此包尚未提交 CTAN |

### 使用手册与排版练习册

[**v1.3.0-beta.5 预发布版**](https://github.com/sysuthesis/thesis/releases/tag/v1.3.0-beta.5) 将模板说明和动手练习分成两册。初学 LaTeX 可以先读练习册第 1 章，准备交稿时再用手册第 8 章逐项核对。

| 下载 Beta.5 PDF | 适合做什么 |
| --- | --- |
| [使用手册（42 页）](https://github.com/sysuthesis/thesis/releases/download/v1.3.0-beta.5/sysuthesis-manual.pdf) | 设置学位、封面与摘要，调整图表目录、符号说明表和缩略语表。第 6 章用同一段正文对比三种参考文献样式，附录提供安装与排错说明。 |
| [排版练习册（38 页）](https://github.com/sysuthesis/thesis/releases/download/v1.3.0-beta.5/sysuthesis-workbook.pdf) | 对照源码和排印效果，练习三线表、跨页表、公式、证明和算法。第 6 章展示 12 种图表，第 7 章展示 20 条常用文献示例。 |

[练习册源码](https://github.com/sysuthesis/thesis/blob/v1.3.0-beta.5/example/workbook.tex) · [可独立修改的图表](https://github.com/sysuthesis/thesis/tree/v1.3.0-beta.5/example/charts) · [编译说明](https://github.com/sysuthesis/thesis/blob/v1.3.0-beta.5/README.md#排版练习册)

**正式版下载**　[使用手册 PDF](https://github.com/sysuthesis/thesis/releases/latest/download/sysuthesis-manual.pdf) · [排版练习册 PDF](https://github.com/sysuthesis/thesis/releases/latest/download/guide.pdf)

### 论文示例下载

以下九份 PDF 随最新正式版更新。三种学位围绕校园自习室的同一组模拟数据，逐步展示从观测记录到研究结论的写法。

| 学位 | 示例重点 | 盲审版 | 电子提交版 | 双面印刷版 |
| --- | --- | --- | --- | --- |
| 本科 | 多日观测与工作日、周末对比 | [PDF](https://github.com/sysuthesis/thesis/releases/latest/download/bachelor-blind.pdf) | [PDF](https://github.com/sysuthesis/thesis/releases/latest/download/bachelor-electronic.pdf) | [PDF](https://github.com/sysuthesis/thesis/releases/latest/download/bachelor-print.pdf) |
| 硕士 | 分层加权与敏感性分析 | [PDF](https://github.com/sysuthesis/thesis/releases/latest/download/master-blind.pdf) | [PDF](https://github.com/sysuthesis/thesis/releases/latest/download/master-electronic.pdf) | [PDF](https://github.com/sysuthesis/thesis/releases/latest/download/master-print.pdf) |
| 博士 | 缺失数据的上下界推导与反例 | [PDF](https://github.com/sysuthesis/thesis/releases/latest/download/doctor-blind.pdf) | [PDF](https://github.com/sysuthesis/thesis/releases/latest/download/doctor-electronic.pdf) | [PDF](https://github.com/sysuthesis/thesis/releases/latest/download/doctor-print.pdf) |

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
