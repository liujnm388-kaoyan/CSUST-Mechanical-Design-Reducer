<div align="center">

# ⚙️ 长沙理工大学 · 机械设计课程设计开源全指南

### 单级圆柱斜齿轮减速器全流程设计 · 国标 GB/T 10609.1 (180×56) 标题栏与接续明细栏 · 6 套差异化参考图纸与三维模型

<p align="center">
  <img src="https://img.shields.io/badge/学校-长沙理工大学%20CSUST-1e40af?style=flat-square" alt="CSUST">
  <a href="https://github.com/liujnm388-bot/CSUST-Mechanical-Design-Reducer/stargazers">
    <img src="https://img.shields.io/github/stars/liujnm388-bot/CSUST-Mechanical-Design-Reducer?style=flat-square&logo=github&label=Stars&color=f59e0b" alt="GitHub Stars">
  </a>
  <a href="https://github.com/liujnm388-bot/CSUST-Mechanical-Design-Reducer/releases">
    <img src="https://img.shields.io/github/downloads/liujnm388-bot/CSUST-Mechanical-Design-Reducer/total?style=flat-square&logo=github&label=Releases%20总下载&color=10b981" alt="Total Downloads">
  </a>
  <img src="https://komarev.com/ghpvc/?username=liujnm388-bot-CSUST-Reducer&label=页面访问&color=3b82f6&style=flat-square" alt="Views">
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-CC%20BY--NC%204.0-6366f1?style=flat-square" alt="License">
  </a>
</p>

<p align="center">
  <a href="#-小白-5-分钟速通路线">🚀 小白速通路线</a> ·
  <a href="#-成品高清画廊预览">🖼️ 成品画廊预览</a> ·
  <a href="#-全量资源分类下载中心releases">📦 Releases 分类下载</a> ·
  <a href="#-国标-18056-通用表头模板">📐 180×56 空白表头</a> ·
  <a href="#-6-套差异化案例横向对比">🧭 6 套案例对比</a> ·
  <a href="#-血泪避坑指南速览">💣 避坑指南</a> ·
  <a href="#-隐私脱敏与学术诚信声明">🔒 隐私声明</a>
</p>

</div>

---

## ✨ 这个仓库能帮你解决什么？

如果你刚拿到《机械设计课程设计》任务书，面对 **公式查表找不到页、轴系结构反复被打回、A1 装配图明细栏撞上右视图、打印纸 180×56 标题栏尺寸缩水、CAD 打开别人图纸满屏问号 `????`** 等经典崩溃瞬间——这个仓库就是专门写给小白的一站式开源指南：

- **全流程闭环成品**：从任务书、传动简图、轴系设计计算稿、两轴弯扭合成五联图、两轴草图、41 页说明书到 A1 装配图和两张 A3 零件图，全套参数一一闭环。
- **开箱即用国标表头**：单独抽出 **GB/T 10609.1-2008 精确 `180×56 mm` 标准标题栏 + GB/T 10609.2 接续明细栏** 空白模板，直接复制到图纸右下角即可打印。
- **130 页查表神器 + 37 页总指南**：整理好了指导书附表、教材核心查表页和两阶段课程 PPT，不用再翻烂两本纸质手册。
- **6 套差异化案例 + 61 个三维建模零件**：覆盖不同中心距（$a=125 / 139$）、斜齿轮与圆锥齿轮、不同油封与润滑结构，以及 61 个 `.prt` 三维零件，助你看懂空间装配关系。
- **100% 深度隐私脱敏**：所有图纸、PDF、Word 与课件均经过底层文本、隐藏图块属性与文件元数据零残留清洗，仅保留公开校名，安全合规。

---

## 🖼️ 成品高清画廊预览

> 以下为脱敏后的核心成品实拍渲染预览，点击任意图片可放大查看细节。

<div align="center">
  <img src="./assets/preview-01-assembly-a1.png" width="92%" alt="单级圆柱斜齿轮减速器 A1 装配图全貌">
  <p><sub><b>图 1：</b>单级圆柱斜齿轮减速器 A1 装配图（中心距 a=125，白线清爽版，GB/T 10609.1 180×56 标准标题栏 + 左侧接续明细栏）</sub></p>
</div>

| 📐 国标 180×56 标题栏 + 接续明细栏特写 | 🔄 传动方案对比简图 |
| :---: | :---: |
| <img src="./assets/preview-04-titleblock-180x56.png" width="100%" alt="国标180x56标题栏与接续明细栏特写"> | <img src="./assets/preview-07-transmission-scheme.png" width="100%" alt="传动方案对比简图"> |

| 🔩 低速轴 II 零件图（A3，含全套互换性标注） | ⚙️ 大齿轮零件图（A3，腹板式 + 参数表） |
| :---: | :---: |
| <img src="./assets/preview-02-shaft-a3.png" width="100%" alt="低速轴II零件图A3"> | <img src="./assets/preview-03-gear-a3.png" width="100%" alt="大齿轮零件图A3"> |

| 📈 高速轴 I 弯扭合成载荷分析图 | 📉 低速轴 II 弯扭合成载荷分析图 |
| :---: | :---: |
| <img src="./assets/preview-05-bending-torsion-I.png" width="100%" alt="高速轴I弯扭合成图"> | <img src="./assets/preview-06-bending-torsion-II.png" width="100%" alt="低速轴II弯扭合成图"> |

<details>
<summary>📷 点击展开查看：纸质规范样图参考（装配图 + 齿轮与轴零件图）</summary>
<br>

| 装配图规范样图参考 | 齿轮与轴零件图规范样图参考 |
| :---: | :---: |
| <img src="./assets/ref-template-assembly.jpg" width="100%" alt="装配图纸质样图"> | <img src="./assets/ref-template-gear-shaft.jpg" width="100%" alt="齿轮与轴零件图纸质样图"> |

</details>

---

## 🚀 小白 5 分钟速通路线

第一次做减速器课设不知道先打开哪个文件？照着下面 6 步顺序推进，每一步都有仓库里现成的对照文档：

```mermaid
flowchart LR
    S1["1. 读总指南<br/>37页总PPT"] --> S2["2. 总体与齿轮计算<br/>130页查表汇编"]
    S2 --> S3["3. 轴系设计与校核<br/>计算稿 + 弯扭图"]
    S3 --> S4["4. 两轴结构草图<br/>尺寸闭环核对"]
    S4 --> S5["5. 画 A1 装配图 & A3 零件图<br/>对照 6 套差异化案例"]
    S5 --> S6["6. 套 180×56 国标表头<br/>纯黑打印 + 装订交稿"]
```

- **在线直接阅读文字教程**：
  - 📘 [小白从零通关指南与 10 大血泪避坑手册](./docs/01-小白通关路线图与避坑指南.md)（**强烈建议第一个看**）
  - 🧮 [阶段 IV：轴系结构设计计算稿（完整公式与结果汇总表）](./docs/02-阶段IV-轴系设计计算稿.md)
  - 📏 [两轴结构草图尺寸闭环核对表](./docs/03-两轴结构草图尺寸核对表.md)
  - 🧭 [6 套差异化参考案例参数横向对比表](./docs/04-多套参考案例参数对比表.md)

---

## 📦 全量资源分类下载中心（Releases）

为保持主仓库轻快秒开，并方便大家按需一键打包下载，**全部可编辑 DWG 源文件、完整 PDF 说明书、课程课件与三维建模零件均分类打包托管在 [GitHub Releases v1.0.0](https://github.com/liujnm388-bot/CSUST-Mechanical-Design-Reducer/releases/tag/v1.0.0)**：

| 压缩包 | 核心内容清单 | 文件数 / 体积 | 下载入口与实时计数 |
| :--- | :--- | :---: | :---: |
| **🎁 包 1：本人完整成品全套** | 脱敏 A1 装配图（国标 180×56 接续明细栏，DWG/PDF/PNG）、A3 低速轴与大齿轮零件图、两轴草图、41 页说明书 PDF、计算稿、弯扭合成图、传动方案简图 | 34 个文件<br>`23.01 MB` | [![下载包1](https://img.shields.io/github/downloads/liujnm388-bot/CSUST-Mechanical-Design-Reducer/v1.0.0/Release-01-本人完整成品-单级斜齿轮减速器-a125-v1.0.zip?style=flat-square&label=下载次数&color=10b981)](https://github.com/liujnm388-bot/CSUST-Mechanical-Design-Reducer/releases/download/v1.0.0/Release-01-%E6%9C%AC%E4%BA%BA%E5%AE%8C%E6%95%B4%E6%88%90%E5%93%81-%E5%8D%95%E7%BA%A7%E6%96%9C%E9%BD%BF%E8%BD%AE%E5%87%8F%E9%80%9F%E5%99%A8-a125-v1.0.zip)<br>[👉 一键下载 Release-01](https://github.com/liujnm388-bot/CSUST-Mechanical-Design-Reducer/releases/download/v1.0.0/Release-01-%E6%9C%AC%E4%BA%BA%E5%AE%8C%E6%95%B4%E6%88%90%E5%93%81-%E5%8D%95%E7%BA%A7%E6%96%9C%E9%BD%BF%E8%BD%AE%E5%87%8F%E9%80%9F%E5%99%A8-a125-v1.0.zip) |
| **📐 包 2：国标表头与指导课件** | GB/T 10609.1 空白 180×56 标题栏与接续明细栏（DWG/DXF/PDF）、37 页课程总指南 PPT、**130 页核查资料汇编（指导书附表 + 教材查表 + 轴设计 PPT）**、2 张纸质样图 | 7 个文件<br>`30.52 MB` | [![下载包2](https://img.shields.io/github/downloads/liujnm388-bot/CSUST-Mechanical-Design-Reducer/v1.0.0/Release-02-国标180x56通用表头与课程指导课件-v1.0.zip?style=flat-square&label=下载次数&color=3b82f6)](https://github.com/liujnm388-bot/CSUST-Mechanical-Design-Reducer/releases/download/v1.0.0/Release-02-%E5%9B%BD%E6%A0%87180x56%E9%80%9A%E7%94%A8%E8%A1%A8%E5%A4%B4%E4%B8%8E%E8%AF%BE%E7%A8%8B%E6%8C%87%E5%AF%BC%E8%AF%BE%E4%BB%B6-v1.0.zip)<br>[👉 一键下载 Release-02](https://github.com/liujnm388-bot/CSUST-Mechanical-Design-Reducer/releases/download/v1.0.0/Release-02-%E5%9B%BD%E6%A0%87180x56%E9%80%9A%E7%94%A8%E8%A1%A8%E5%A4%B4%E4%B8%8E%E8%AF%BE%E7%A8%8B%E6%8C%87%E5%AF%BC%E8%AF%BE%E4%BB%B6-v1.0.zip) |
| **🗂️ 包 3：5 套往届参考图纸与说明书** | 中心距 139 单级斜齿轮 A1 图、单级圆柱齿轮 3 图+Word 说明书、7206AC+7209AC 全套 3 图、课设 B 装配图+54 页 Word 说明书、**单级圆锥齿轮**全套 3 图+49 页 Word 说明书（全部深度脱敏） | 21 个文件<br>`4.00 MB` | [![下载包3](https://img.shields.io/github/downloads/liujnm388-bot/CSUST-Mechanical-Design-Reducer/v1.0.0/Release-03-多套往届参考图纸与说明书-5套差异化案例-v1.0.zip?style=flat-square&label=下载次数&color=8b5cf6)](https://github.com/liujnm388-bot/CSUST-Mechanical-Design-Reducer/releases/download/v1.0.0/Release-03-%E5%A4%9A%E5%A5%97%E5%BE%80%E5%B1%8A%E5%8F%82%E8%80%83%E5%9B%BE%E7%BA%B8%E4%B8%8E%E8%AF%B4%E6%98%8E%E4%B9%A6-5%E5%A5%97%E5%B7%AE%E5%BC%82%E5%8C%96%E6%A1%88%E4%BE%8B-v1.0.zip)<br>[👉 一键下载 Release-03](https://github.com/liujnm388-bot/CSUST-Mechanical-Design-Reducer/releases/download/v1.0.0/Release-03-%E5%A4%9A%E5%A5%97%E5%BE%80%E5%B1%8A%E5%8F%82%E8%80%83%E5%9B%BE%E7%BA%B8%E4%B8%8E%E8%AF%B4%E6%98%8E%E4%B9%A6-5%E5%A5%97%E5%B7%AE%E5%BC%82%E5%8C%96%E6%A1%88%E4%BE%8B-v1.0.zip) |
| **🧊 包 4：三维建模零件包 (PRT)** | 去重清理后的 61 个减速器三维建模 `.prt` 零件与装配体（箱座、箱盖、齿轮、轴、轴承、端盖、油标、通气器、挡油环等） | 61 个文件<br>`8.94 MB` | [![下载包4](https://img.shields.io/github/downloads/liujnm388-bot/CSUST-Mechanical-Design-Reducer/v1.0.0/Release-04-减速器三维建模零件包-61个PRT模型-v1.0.zip?style=flat-square&label=下载次数&color=f59e0b)](https://github.com/liujnm388-bot/CSUST-Mechanical-Design-Reducer/releases/download/v1.0.0/Release-04-%E5%87%8F%E9%80%9F%E5%99%A8%E4%B8%89%E7%BB%B4%E5%BB%BA%E6%A8%A1%E9%9B%B6%E4%BB%B6%E5%8C%85-61%E4%B8%AAPRT%E6%A8%A1%E5%9E%8B-v1.0.zip)<br>[👉 一键下载 Release-04](https://github.com/liujnm388-bot/CSUST-Mechanical-Design-Reducer/releases/download/v1.0.0/Release-04-%E5%87%8F%E9%80%9F%E5%99%A8%E4%B8%89%E7%BB%B4%E5%BB%BA%E6%A8%A1%E9%9B%B6%E4%BB%B6%E5%8C%85-61%E4%B8%AAPRT%E6%A8%A1%E5%9E%8B-v1.0.zip) |

> 💬 **致来找资料的同学**：这套资料从重绘精确 180×56 国标标题栏、接续明细栏、逐段校核尺寸闭环，到对 6 套资料 120 多个文件做底层深度脱敏，耗费了不少通宵。全部压缩包均免费开放下载；如果这份仓库帮你少走了弯路、省下了改图时间，**欢迎顺手点亮右上角一颗 ⭐ Star 收藏防走丢**，也能让下一届长沙理工的同学更容易搜到它！如果画图卡壳，随时在 [Issues](https://github.com/liujnm388-bot/CSUST-Mechanical-Design-Reducer/issues) 留言交流。

---

## 📐 国标 180×56 通用表头模板（秒用直达）

如果你只需要老师最后验收要求的 **GB/T 10609.1-2008 标准 `180×56 mm` 标题栏** 和 **GB/T 10609.2 接续明细栏**，无需下载大包，主仓库 [`templates/`](./templates/) 目录里已经单独放好 1:1 空白通用版，拿来即用：

- 📄 [GB-T-10609.1-标题栏180x56-含接续明细栏-通用空白模板.dwg](./templates/GB-T-10609.1-标题栏180x56-含接续明细栏-通用空白模板.dwg)
- 📄 [GB-T-10609.1-标题栏180x56-含接续明细栏-通用空白模板.dxf](./templates/GB-T-10609.1-标题栏180x56-含接续明细栏-通用空白模板.dxf)
- 📄 [GB-T-10609.1-标题栏180x56-含接续明细栏-通用空白模板.pdf](./templates/GB-T-10609.1-标题栏180x56-含接续明细栏-通用空白模板.pdf)

> **比例换算提醒**：模板按 `1:1` 真实毫米绘制（宽 `180`、高 `56`）。如果你的图纸在模型空间是按 `1:1.5` 或 `1:2` 画的，把表头粘贴进图纸后用 AutoCAD `SCALE` 命令整体放大 `1.5` 倍或 `2` 倍，打印出来实纸量刚好就是精准的 `180×56 mm`！

---

## 📊 本人成品核心参数速览（单级斜齿轮减速器）

| 参数类别 | 关键指标与数值 | 备注说明 |
| :--- | :--- | :--- |
| **原动机与传动** | 电机 `Y100L2-4`（3 kW, 1430 r/min）；V 带 A 型 3 根（$d_{d1}=90 / d_{d2}=270$） | 输入功率 2.37 kW，高速轴 473.33 r/min，传动比 4.00 |
| **斜齿轮副参数** | $m_n=2$，$z_1=24 / z_2=96$，$a=125\text{ mm}$，$\beta=16^\circ 16'$，7 级精度 | $d_1=50 / d_2=200$，$b_1=60 / b_2=55$（小齿轮每侧超出 2.5） |
| **高速轴 I（7 段）** | $\varnothing 22\times 46 / \varnothing 25\times 59 / \varnothing 30\times 32 / \varnothing 35\times 6 / \varnothing 50\times 60 / \varnothing 35\times 6 / \varnothing 30\times 32$ | 总长 241 mm，齿轮轴一体（40Cr 调质），跨距 98.6 mm |
| **低速轴 II（6 段）** | $\varnothing 35\times 80 / \varnothing 40\times 46 / \varnothing 45\times 45 / \varnothing 50\times 53 / \varnothing 60\times 8 / \varnothing 45\times 40$ | 总长 272 mm（45 钢调质），联轴器 `HL2`，跨距 92.6 mm |
| **轴承与润滑密封** | `7206AC` + `7209AC` 两端固定正装；轴承 **脂润滑 + 挡油盘**；齿轮浸油 `L-CKC220` | 毡圈密封（$\varnothing 25 / \varnothing 40$），凸缘式端盖 + 调整垫片 |

---

## 🧭 6 套差异化案例横向对比

仓库一共提供 **6 套不同参数与结构的参考图纸**，防止大家千篇一律。详见 [docs/04-多套参考案例参数对比表.md](./docs/04-多套参考案例参数对比表.md)：

| 案例 | 类型 | 核心亮点 | 所在位置 |
| :--- | :--- | :--- | :---: |
| **本人完整成品** | 单级圆柱斜齿轮 ($a=125$) | 全套闭环图纸 + 180×56 接续明细栏 + 41 页说明书 + 弯扭图 | `Release-01` |
| **案例 A** | 单级圆柱斜齿轮 ($a=139$) | 较大中心距箱体复核版 + 骨架油封 + 180×56 标题栏 | `Release-03` |
| **案例 B** | 单级圆柱齿轮 | 甩油环结构 + 全套 3 张 DWG + 完整 Word 说明书 | `Release-03` |
| **案例 C** | 单级圆柱斜齿轮 | 7206AC+7209AC 经典三视图全套 DWG + 脱敏重打 PDF | `Release-03` |
| **案例 D** | 单级圆柱斜齿轮（课设 B） | 课程设计 B 装配图 + 54 页完整 Word 说明书 | `Release-03` |
| **案例 E** | **单级圆锥齿轮** | 锥齿轮装配图 + 大锥齿轮 A3 零件图 + 49 页 Word 说明书 | `Release-03` |

---

## 💣 血泪避坑指南速览

> 完整 10 大坑及操作步骤请阅读 👉 [docs/01-小白通关路线图与避坑指南.md](./docs/01-小白通关路线图与避坑指南.md)

1. **标题栏打印缩水**：模型空间画标题栏别忘了乘以图纸比例，否则 A1 打出来 180 mm 变 150 mm 直接返工。
2. **明细栏撞上右视图**：零件超过 30 项时，用国标 **接续明细栏** 放在标题栏紧贴左侧底部，绝不挤占视图。
3. **CAD 打开变问号 `????` 或 `Ø` 变方框**：文字样式切系统 `SimSun`/`FangSong`，直径符号用 `%%C`，另存 2018 格式。
4. **彩色线条打印发灰**：打印样式选 `monochrome.ctb`，轮廓线宽设 `0.50 mm`、细实线 `0.18 mm`，白图蓝图都清晰。
5. **隐藏旧信息翻车**：用往届模板改图时，务必检查 `Defpoints` 层的隐藏图块属性和未清理的废块，别把学长名字和旧中心距留在图里。

---

## 🗂️ 仓库目录结构

```text
CSUST-Mechanical-Design-Reducer/
├── 📄 README.md                              # 项目门面、画廊预览、下载中心与速通指引
├── 📄 LICENSE                                # CC BY-NC 4.0 开源协议与学术诚信约束
├── 📄 PRIVACY_AUDIT.md                       # 多层级隐私脱敏规范与零残留审计说明
├── 📁 assets/                                # 高清成品画廊、弯扭图、简图与纸质样图预览
├── 📁 docs/                                  # 在线可直接阅读的攻略与计算文档
│   ├── 01-小白通关路线图与避坑指南.md
│   ├── 02-阶段IV-轴系设计计算稿.md
│   ├── 03-两轴结构草图尺寸核对表.md
│   └── 04-多套参考案例参数对比表.md
└── 📁 templates/                             # 开箱即用的 1:1 空白国标 180×56 表头模板
    ├── GB-T-10609.1-标题栏180x56-含接续明细栏-通用空白模板.dwg
    ├── GB-T-10609.1-标题栏180x56-含接续明细栏-通用空白模板.dxf
    └── GB-T-10609.1-标题栏180x56-含接续明细栏-通用空白模板.pdf
```

---

## 🔒 隐私脱敏与学术诚信声明

- **隐私零残留承诺**：所有文件均已按 [PRIVACY_AUDIT.md](./PRIVACY_AUDIT.md) 完成深度脱敏（含实心不透明遮挡、PDF 底层文本物理删除、DWG 全图块与隐藏属性清零、Word/PDF/EXIF 元数据清除），仅保留“长沙理工大学”校名。如有任何遗漏或权益关切，请立即提 Issue，将在第一时间下架或修正。
- **学术诚信与非商用声明**：本仓库采用 [CC BY-NC 4.0](./LICENSE) 协议，**严禁用于商业转卖或付费资料群牟利**；所有图纸与计算说明书 **仅供学习结构画法与核对思路参考，切勿直接抄袭提交**。

---

## 🤝 共建与 Star History

如果你也刚做完机械设计课设，手头有 **二级圆柱齿轮减速器、蜗杆减速器或其他中心距** 的脱敏图纸/三维模型，非常欢迎提交 Pull Request 或在 Issues 分享，让这份长沙理工课设指南越滚越全！

<div align="center">

[![Star History Chart](https://api.star-history.com/svg?repos=liujnm388-bot/CSUST-Mechanical-Design-Reducer&type=Date)](https://star-history.com/#liujnm388-bot/CSUST-Mechanical-Design-Reducer&Date)

<br>

**如果这份开源指南帮到了你，点亮右上角一颗 ⭐ Star 就是对整理者最大的鼓励！**

</div>
