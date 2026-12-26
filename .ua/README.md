# Nature Skills 知识图谱

图谱覆盖 25 个可独立调用的科研技能和共享支持包 `nature-shared`。每个技能都有可定位的入口。沿着清单可以查到它会加载哪些规则，再沿调用和测试关系找到实际执行或验证这些规则的代码。[新成员入门指南](../docs/UA_ONBOARDING.md) · [完整图谱](knowledge-graph.json) · [分析所用源码](https://github.com/AManHasNoName12138/nature-skills/tree/b7c2b0b814304d0f041c51bebddf8fd6812a5154)

## 按科研任务浏览

| 图谱分层 | 可以从这里开始 |
| --- | --- |
| 技能目录与安装 | [智能体如何找到技能目录和共享资料](../docs/open-source-agent-frameworks.md) |
| 共享规则与期刊格式 | [阅读、写作和返修可以共用哪些规则](../skills/nature-shared/SKILL.md) |
| 文献检索、获取与核验 | [怎样选择检索来源和核验流程](../skills/nature-academic-search/SKILL.md) |
| 论文阅读与证据整理 | [怎样把论文结论定位到原文](../skills/nature-paper-card/SKILL.md) |
| 实验记录、统计与科研图表 | [遮阴试验的 RDA 结果支持哪些推断](../RDA-results/README.md) · [如何核查器件版图和工艺记录](../skills/nature-gds-figure/SKILL.md) |
| 选题、写作与同行评审 | [怎样按任务、论文类型、章节、语言和期刊选择写作资料](../skills/nature-writing/manifest.yaml) |
| 演示、排版与专利交付 | [怎样把论文整理为组会汇报](../skills/nature-paper2ppt/SKILL.md) |
| 仓库校验与持续集成 | [提交后会运行哪些仓库检查](../.github/workflows/validate-repository.yml) |

## 从双语读本到精读卡

`nature-reader` 为论文正文、译文和图表建立来源映射。已有读本时，`nature-paper-card` 可以复用映射中的定位信息。直接提供论文 PDF 时，它也能独立制作精读卡。[读本入口](../skills/nature-reader/SKILL.md) · [精读卡入口](../skills/nature-paper-card/SKILL.md)

```mermaid
flowchart LR
    paper["论文 PDF"] --> reader["nature-reader"]
    ledger["nature-shared 术语表规则"] -->|统一术语| reader
    reader --> map["source_map.json"]
    map -->|已有读本| prep["prepare_paper.py"]
    paper -->|直接精读| prep
    prep --> bundle["source_bundle.json"]
    bundle --> card["nature-paper-card 的 16 节精读卡"]
    card --> audit["audit_paper_card.py"]
```

## 从器件版图到工艺图

在 [悬臂梁示例](../skills/nature-gds-figure/README.md) 中，先用 [版图检查脚本](../skills/nature-gds-figure/scripts/inspect_gds.py) 核对图层和孔洞，再打开 [工艺记录](../skills/nature-gds-figure/examples/cantilever/process_plan.json)，找出释放时移除的牺牲层 `spacer`。[回归测试](../skills/nature-gds-figure/tests/test_gds_figure.py) 中的 `test_cantilever_release` 会核对释放前后的层集合。材料和加工顺序需要工艺记录提供，单靠版图几何无法确定。

## 在本地打开交互图谱

在 `study-notes` 分支的仓库根目录运行以下命令，需要 Node.js 18 或更高版本。

```bash
npx --yes https://github.com/KnowifyLab/Understand-Anything/releases/download/v2.10.6/understand-anything-viewer.tgz .
```

从学习导览进入，可以按九个步骤阅读仓库。要追踪某个技能，可搜索技能名并打开对应的 `SKILL.md`。关系 `depends_on` 标记依赖，`routes` 标记清单或文档指向的材料，`calls` 连接已识别的调用。选中导览里的文件还可以按行查看中文讲解。[逐文件解读](code-lessons.json)

## 本次分析范围

Understand Anything 在合并后的 `study-notes` 上完成全量分析，覆盖扫描清单中的 859 个文件，共 3,302 个节点和 10,318 条关系。20 个导览文件附有按行讲解，其余 839 个文件提供中文概述。扫描器会略过部分图片和生成物，具体设置见 [忽略规则](.understandignore)。

按扫描类别统计，文档 478 个、代码 290 个、配置 71 个、基础设施 9 个、脚本 7 个、数据 3 个、标记文件 1 个。图谱中的节点类型根据文件用途划分，例如工作流属于 `pipeline`，每个文件还可关联函数、类和所属模块。

<details>
<summary>查看节点和关系数量</summary>

| 节点类型 | 数量 |
| --- | ---: |
| `function` | 2,261 |
| `document` | 480 |
| `file` | 289 |
| `class` | 151 |
| `config` | 79 |
| `module` | 31 |
| `pipeline` | 9 |
| `schema` | 2 |

| 关系类型 | 数量 |
| --- | ---: |
| `contains` | 3,301 |
| `calls` | 3,011 |
| `exports` | 1,642 |
| `routes` | 616 |
| `documents` | 501 |
| `related` | 438 |
| `validates` | 234 |
| `imports` | 194 |
| `triggers` | 124 |
| `tested_by` | 88 |
| `depends_on` | 88 |
| `configures` | 58 |
| `reads_from` | 15 |
| `inherits` | 4 |
| `writes_to` | 4 |

</details>
