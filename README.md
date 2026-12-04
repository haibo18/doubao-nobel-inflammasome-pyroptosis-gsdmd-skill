# 炎症小体与焦亡：胞质先天免疫传感复合物、炎症 caspase 激活与 gasdermin D 膜孔

- 日期（Asia/Shanghai）：2026-12-05 06:09
- 学科：生理学或医学
- 状态：Open — formal statement, NOT proved（开放命题，尚未完成证明）
- 仓库类型：诺奖前沿候选课题梳理 + Lean 4 开放命题 stub（非原创科研成果）

## 1. 研究背景

炎症小体（inflammasome）是真核细胞胞质内组装的一类多蛋白信号平台，负责在感知病原体相关分子模式（PAMP）或宿主来源危险相关分子模式（DAMP）后激活炎症半胱天冬酶（inflammatory caspases）。其核心后果有两条：一是切割成熟促炎细胞因子 IL-1β 与 IL-18；二是切割 gasdermin D（GSDMD），释放成孔的 N 端片段，在细胞膜上寡聚成孔，导致一种裂解性、促炎的程序性细胞死亡，即焦亡（pyroptosis）。

里程碑事实（均可追溯到下方 References）：

- 2002 年，Martinon、Burns 与 Tschopp 在 *Molecular Cell* 报道了一个可诱导、高分子量的 caspase 激活复合物，包含 NLRP1（旧称 NALP1）、衔接蛋白 ASC（Pycard）、caspase-1 与 caspase-5，并将其命名为 inflammasome；该复合物在无细胞体系中驱动 proIL-1β 加工。该工作出自 Jürg Tschopp 团队（洛桑大学）。
- 2004 年，Agostini、Martinon、Burns、McDermott、Hawkins 与 Tschopp 在 *Immunity* 报道 NALP3（后称 NLRP3）在 Muckle-Wells 自身炎症综合征患者来源的巨噬细胞中活性增强，并组装加工 IL-1β 的炎症小体；NLRP3 由此成为研究最充分的炎症小体传感器。
- 非经典（noncanonical）通路：小鼠 caspase-11、人 caspase-4/5 可直接结合胞质细菌脂多糖（LPS），在不依赖经典传感器的情况下触发焦亡与 NLRP3 炎症小体活化。
- 2015 年，邵峰团队（Shi 等，*Nature* 526:660–665）与 Vishva M. Dixit 团队（Kayagaki 等）独立鉴定出 GSDMD 是炎症 caspase 的直接底物与焦亡的核心执行蛋白；He 等（*Cell Research* 25:1285–1298）同期报道。炎症 caspase 切割 GSDMD 后，其 N 端片段解除自抑制并诱导焦亡。
- 2016 年，Liu、Zhang、Ruan、Pan、Magupalli、Wu 与 Lieberman 在 *Nature* 535:153–158 证明，炎症小体激活后的 GSDMD 通过在细胞膜上形成寡聚孔道导致焦亡，确立了 gasdermin 成孔作为焦亡终末效应机制。

与已获奖方向的区分：2011 年诺贝尔生理学或医学奖授予 Beutler、Hoffmann 与 Steinman，表彰先天免疫感知与树突状细胞方面的贡献；炎症小体与焦亡是其后发展起来的独立子领域，本仓库不把二者混为一谈。

## 2. 待解命题（开放目标）

本仓库的 Lean 4 文件仅提供一个开放命题 stub，不代表对下列科学问题已有形式化证明：

- 不同传感器（NLRP1、NLRP3、NLRC4、AIM2、Pyrin 等）如何在胞质内被特异性激活并组装出有功能的炎症小体；
- 经典与非经典炎症 caspase 如何协同切割 GSDMD，并调控孔道大小、离子流失衡与膜破裂的时序；
- 焦亡与 IL-1β/IL-18 释放如何在抗感染防御、自身炎症、代谢性炎症、神经退行与肿瘤免疫之间取得平衡；
- 哪些上游信号是疾病因果驱动因素，哪些只是伴随性炎症标志。

## 3. 预期贡献与应用场景

- 疾病机制：解释周期热综合征等自身炎症疾病、痛风（尿酸钠结晶）、代谢相关炎症、部分神经退行性病变与感染/脓毒症中的炎症放大回路。
- 药物研发：炎症 caspase、GSDMD 成孔、IL-1β/IL-18 轴是抗炎与免疫调节治疗的候选靶点；相关抑制剂与生物制剂的开发依赖对炎症小体组装与焦亡执行机制的理解。
- 基础免疫学：把胞质危险感知、蛋白酶激活级联与裂解性细胞死亡连接为一条可定量研究的分子通路。

## 4. 局限与风险

- 本仓库是公开资料的领域梳理，不构成任何获奖预测，也不代表原创科研结论；优先权与并行发表不做排名或裁决。
- 许多机制仍在研究中：NLRP3 激活的直接触发物、GSDMD 孔道在活细胞中的动态、人源与鼠源通路差异、焦亡在不同组织中的利弊，尚未完全定论。
- 未检索到专门授予炎症小体/焦亡方向的拉斯克奖、突破奖或引文桂冠记录，因此本仓库不作此类奖项归属表述。
- 云端环境没有 Lean 工具链与 Mathlib 缓存，不保证 `lake build` 通过；`sorry` 不代表已完成证明。
- 不把任何在世学者列为确定获奖者；已故研究者按公开记录表述，不臆测未核实的机构归属。

## 5. 关键资料 References

- Martinon F, Burns K, Tschopp J. The inflammasome: a molecular platform triggering activation of inflammatory caspases and processing of proIL-beta. *Molecular Cell* 10(2):417–426 (2002). DOI: 10.1016/S1097-2765(02)00599-3. 综述性回顾：https://pmc.ncbi.nlm.nih.gov/articles/PMC11302449/
- Agostini L, Martinon F, Burns K, McDermott MF, Hawkins PN, Tschopp J. NALP3 forms an IL-1beta-processing inflammasome with increased activity in Muckle-Wells autoinflammatory disorder. *Immunity* 20:319–325 (2004). 通路图示：https://www.science.org/doi/full/10.1126/scisignal.3105cm2
- Mariathasan S, Monack DM. Inflammasome adaptors and sensors: intracellular regulators of infection and inflammation. *Nature Reviews Immunology* 7:31–40 (2007). https://www.nature.com/articles/nri1997
- Inflammasomes as therapeutic targets in human diseases. *Signal Transduction and Targeted Therapy* (2021). https://pmc.ncbi.nlm.nih.gov/articles/PMC8249422/
- Gasdermin D: the long-awaited executioner of pyroptosis. *Cell Research* (2015). https://www.nature.com/articles/cr2015124
- The gasdermin-D pore: executor of pyroptotic cell death. *PMC* (2017). https://pmc.ncbi.nlm.nih.gov/articles/PMC5295365/
- The gasdermins, a protein family executing cell death and inflammation. *Nature Reviews Immunology* (2019). https://www.nature.com/articles/s41577-019-0228-2
- The NLRP3 inflammasome: molecular activation and regulation to therapeutics. *Nature Reviews Immunology* (2019). https://www.nature.com/articles/s41577-019-0165-0

## 6. 仓库结构

- `README.md`：本中文摘要。
- `README.en.md`：与中文章节逐条对齐的英文版。
- `Topic.lean`：Lean 4 开放命题 stub（namespace `NobelDaily`，定理以 `sorry` 结束）。
- `lakefile.toml`：Lake 配置，默认目标与 lean_lib 名为 `NobelDaily`。
- `lean-toolchain`：固定工具链 `leanprover/lean4:v4.37.0-rc1`。
- `.gitignore`：忽略 `/.lake`、`*.olean`、`*.ilean`、`lake-manifest.json`、`/.lakebuild`。
- `CHANGELOG.md`：0.1.0 初始条目（中英双语）。

## 7. 许可

本仓库内容按 Apache-2.0 许可提供；Lean stub 与文档为形式化整理骨架，引用他人研究时以 References 所列原始论文为准。
