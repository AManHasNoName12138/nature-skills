# Nature Skills 新成员入门指南

## 项目概览

同一篇论文可以做成双语读本、精读卡或组会幻灯片。在 Nature Skills，第一步是确定想交付什么，再从索引选择技能。仓库收录了 25 个可独立调用的科研技能，以及供多个技能引用的共享包 `nature-shared`。每个技能的 `README.md` 面向使用者，`SKILL.md` 则告诉智能体怎样处理输入、选择材料和检查结果。[技能索引](../README.md#6-技能索引) · [知识图谱](../.ua/README.md)

日常阅读以 Markdown 工作流和 YAML 清单为主。Python、JavaScript 和 Shell 实现检索、制图、文档转换或安装工具，R 用于统计与绘图。仓库还使用 JSON、TOML、HTML 和 TeX。学术检索通过 MCP（模型上下文协议）公开工具，GitHub Actions 运行包含 pytest 在内的检查。[学术检索工具](../skills/nature-academic-search/mcp-server/academic_search_server.py) · [技能工具测试工作流](../.github/workflows/test-skill-tooling.yml)

## 架构分层

| 知识图谱中的层 | 负责什么 | 代表入口 |
| --- | --- | --- |
| 技能目录与安装 | 让用户按任务找到技能，让智能体定位可加载的目录 | [首页安装说明](../README.md#1-一句话安装) |
| 共享规则与期刊格式 | 为读写、汇报和返修等技能提供术语、论证和期刊规则 | [共享包入口](../skills/nature-shared/SKILL.md) |
| 文献检索、获取与核验 | 检索候选论文、核对书目信息，按需获取全文或导出引文 | [学术检索入口](../skills/nature-academic-search/SKILL.md) |
| 论文阅读与证据整理 | 将原文、图表、译文和研究结论关联到可回查的位置 | [双语读本入口](../skills/nature-reader/SKILL.md) |
| 实验记录、统计与科研图表 | 记录实验，核对独立样本与推断范围，制作和审查图件 | [统计审查入口](../skills/nature-statistics/SKILL.md) |
| 选题、写作与同行评审 | 从选题和申请书延伸到论文章节、投稿材料、评审和返修 | [论文写作入口](../skills/nature-writing/SKILL.md) |
| 演示、排版与专利交付 | 将论文、研究笔记或既有页面整理为 PPTX、Word 或专利材料 | [论文汇报入口](../skills/nature-paper2ppt/SKILL.md) |
| 仓库校验与持续集成 | 检查技能布局、元数据、双语索引和脚本行为 | [仓库校验工作流](../.github/workflows/validate-repository.yml) |

## 关键概念

**清单决定本次读取哪些资料。** 以 `nature-reader` 为例，`always_load` 列出每次阅读都要用的规则。输入是扫描 PDF 时，`source_format` 选中 `scanned-pdf` 片段。需要核对公式或裁取图表时，再按 `references.on_demand` 找对应说明。维护扫描件处理方式时，可以直接从这一条分支入手。[阅读清单](../skills/nature-reader/manifest.yaml) · [扫描 PDF 处理规则](../skills/nature-reader/static/fragments/source/scanned-pdf.md)

**跨技能复用落实到具体文件。** 阅读清单通过相对路径载入 `nature-shared/core/terminology-ledger.md`，用它保持译文和术语表中的译名一致。单独安装阅读技能时，也要保留同级的共享包目录。更新通用术语规则时，从共享文件可以追到使用它的技能。[术语表规则](../skills/nature-shared/core/terminology-ledger.md) · [安装说明](../README.md#1-一句话安装)

**交付物是技能之间的接口。** 双语读本附带 `source_map.json`，记录原文块及其定位。已有读本时，精读卡可以把这份映射转换为 `source_bundle.json`，沿用已核实的页码或结构位置。只有摘要时，精读卡会标明材料边界。审阅一条结论时，可以从卡片上的定位一路回查到论文。[读本交付约定](../skills/nature-reader/static/core/output-contract.md) · [精读卡示例](nature-paper-card-tutorial.md)

## 九步源码导览

1. **找入口。** 在首页索引选出能交付目标产物的技能，再对照接入教程，检查智能体能否找到完整的技能目录和它引用的共享文件。[首页索引](../README.md#6-技能索引) · [智能体接入教程](open-source-agent-frameworks.md)
2. **跟一次检索请求。** 用“按 DOI 核对文献”作例子，从检索入口找到标识符查询流程，再到 MCP 服务查看它公开了哪些工具。[检索入口](../skills/nature-academic-search/SKILL.md) · [MCP 服务](../skills/nature-academic-search/mcp-server/academic_search_server.py)
3. **从读本走到精读卡。** 在读本中选一张图或一个原文块，再看精读卡如何利用它的定位支撑“实验设计和证据链”一节。图表、论断和出处由此连在一起。[读本入口](../skills/nature-reader/SKILL.md) · [精读卡入口](../skills/nature-paper-card/SKILL.md)
4. **判断数据能回答什么。** 遮阴试验有 15 个独立样地。读统计审查规则，再看示例为何在缺少样地与区组对应关系时只报告探索性冗余分析（RDA），并将正式置换检验留待区组信息补齐。[统计规则](../skills/nature-statistics/SKILL.md) · [RDA 结果说明](../RDA-results/README.md)
5. **根据输入检查图件。** 统计图从 Python 或 R 导出后，可对 PDF 做碰撞审计，定位文字重叠和出界。绘制器件工艺图时，`nature-gds-figure` 先核对 GDSII 版图中的图层和孔洞，再依据工艺记录确定每一步保留的结构。[制图流程](../skills/nature-figure/SKILL.md) · [PDF 碰撞审计](../skills/nature-figure/scripts/audit_figure_collisions.py) · [器件工艺图](../skills/nature-gds-figure/SKILL.md)
6. **把一个结果写成段落。** 在写作清单找到任务、论文类型、章节、语言、期刊五个维度。对照共享指南，观察同一条结果在 Results 中要呈现哪些证据，在 Discussion 中又能支持多大的解释。[写作入口](../skills/nature-writing/SKILL.md) · [写作清单](../skills/nature-writing/manifest.yaml) · [结果与讨论指南](../skills/nature-shared/core/nature-results-discussion.md)
7. **区分投稿前后两种任务。** 投稿前模拟评审默认先独立完成三份报告，再汇总共识和分歧。收到编辑决定信后，返修技能按各审稿人的意见逐点答复，并把答复对应到实际修改。[模拟评审](../skills/nature-reviewer/SKILL.md) · [返修回复](../skills/nature-response/SKILL.md)
8. **按输入选择幻灯片流程。** 拿到论文或阅读笔记，用 `nature-paper2ppt` 组织原图、叙事和讲者备注。拿到既有幻灯片的截图或扫描页，用 `nature-image2ppt` 重建可编辑的页面对象。[论文汇报](../skills/nature-paper2ppt/SKILL.md) · [页面重建](../skills/nature-image2ppt/SKILL.md)
9. **追踪一次仓库检查。** 从 GitHub Actions 的仓库校验任务打开它实际执行的 Python 脚本，查看技能必需文件、双语索引和数量徽章怎样一起接受检查。[工作流](../.github/workflows/validate-repository.yml) · [本地校验器](../scripts/validate-repository.py)

### 动手验证一条证据引用

在仓库根目录使用 Python 3.11 或更高版本。第一条命令检查仓库布局。第二条运行精读卡的页码测试，需要在当前 Python 环境安装 pytest。[CI 使用的依赖版本](../.github/requirements-ci.txt)

```bash
python3 scripts/validate-repository.py
python3 -m pytest -q skills/nature-paper-card/tests/test_audit_page_ranges.py
```

在本指南对应的版本，第一条命令报告 26 个技能目录，第二条通过 16 个用例。其中一个用例只提供第 1、10 页的来源记录。引用第 10 页通过，引用第 2 页或整个第 1 至 10 页范围会被标出。这个例子说明审计使用的是得到证实的页码集合。[页码回归用例](../skills/nature-paper-card/tests/test_audit_page_ranges.py) · [精读卡审计器](../skills/nature-paper-card/scripts/audit_paper_card.py)

## 关键文件地图

| 所在层 | 要查的问题 | 对应文件 |
| --- | --- | --- |
| 技能目录与安装 | 怎样让智能体发现完整的技能目录和共享依赖？ | [open-source-agent-frameworks.md](open-source-agent-frameworks.md) |
| 共享规则与期刊格式 | Nature Machine Intelligence 的文章类型和初投稿材料要求在哪里维护？ | [nature-machine-intelligence.md](../skills/nature-shared/journal-formats/nature-machine-intelligence.md) |
| 文献检索、获取与核验 | PubMed 的记录如何解析为统一的文献字段？ | [pubmed.py](../skills/nature-academic-search/mcp-server/sources/pubmed.py) |
| 论文阅读与证据整理 | PDF 或读本的来源映射如何生成精读卡使用的证据包？ | [prepare_paper.py](../skills/nature-paper-card/scripts/prepare_paper.py) |
| 实验记录、统计与科研图表 | 图注中的样本量、误差线和统计检验应该怎样核查？ | [figure-statistics.md](../skills/nature-statistics/references/figure-statistics.md) |
| 选题、写作与同行评审 | 首次投稿要准备哪些材料，各项声明需要哪些作者信息？ | [submission-package.md](../skills/nature-writing/static/fragments/task/submission-package.md) |
| 演示、排版与专利交付 | 可编辑幻灯片的页面清单允许哪些字段和对象？ | [page-manifest-v2.schema.json](../skills/nature-image2ppt/schemas/page-manifest-v2.schema.json) |
| 仓库校验与持续集成 | 改动清单路径、技能说明头或 Codex 界面配置后，哪个脚本会检查它？ | [validate-skill-metadata.py](../scripts/validate-skill-metadata.py) |

## 高复杂度文件

图谱将以下文件标记为 `complex`。第一次改动它们时，可以沿着输入、输出和已有用例缩小阅读范围。

- **多源检索服务。** 一个请求可以同时查询多个来源。修改结果合并逻辑时，同时核对成功来源的记录和失败来源的 `errors` 字段。工具分派测试给出了可以在本地替换数据源的调用示例。[服务实现](../skills/nature-academic-search/mcp-server/academic_search_server.py) · [分派测试](../skills/nature-academic-search/mcp-server/tests/test_mcp_tools.py)
- **PPTX 组装器。** 同一份页面清单要生成文字、形状、图片和备注，并将源图像素位置换算到幻灯片坐标。排查对象偏移时，先核对清单中的位置，再核对导出文件中的对象位置。[页面清单约束](../skills/nature-image2ppt/schemas/page-manifest-v2.schema.json) · [PPTX 组装器](../skills/nature-image2ppt/cli/image2ppt/runtime/build_pptx_from_manifest.py)
- **返修材料一致性检查。** 一句回复可能引用另一个 LaTeX 文件中的修订段落。检查器先展开稿件，再核对引句、答复数和净稿与标红稿的一致性。可以从“引句不匹配”的测试看一处措辞变化如何进入报告。[检查器](../skills/nature-response/scripts/check_package_consistency.py) · [回归用例](../skills/nature-response/tests/test_package_consistency.py)

本指南使用 Understand Anything 的 `understand-onboard` 技能生成。文件分层、导览顺序和复杂度标记来自分支中的知识图谱。[图谱使用说明](../.ua/README.md) · [上游源码版本](https://github.com/AManHasNoName12138/nature-skills/tree/f8896bc3cd762aedb1cd5297174574ea9e36da18)
