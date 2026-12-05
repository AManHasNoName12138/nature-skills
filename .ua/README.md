# Nature Skills 知识图谱

图谱覆盖 24 个科研技能和共享支持包 `nature-shared`。每个技能都有可定位的入口。沿着清单可以查到它会加载哪些规则，再沿调用和测试关系找到实际执行或验证这些规则的代码。[新成员入门指南](../docs/UA_ONBOARDING.md) · [完整图谱](knowledge-graph.json) · [分析所用源码](https://github.com/AManHasNoName12138/nature-skills/tree/3f036d8db022eadd1efb3058a432d69a3f3debad)

## 按科研任务浏览

| 图谱分层 | 可以从这里开始 |
| --- | --- |
| 技能目录与安装 | [插件如何找到技能目录](../.codex-plugin/plugin.json) |
| 共享规则与期刊格式 | [阅读、写作和返修可以共用哪些规则](../skills/nature-shared/SKILL.md) |
| 文献检索、获取与核验 | [怎样选择检索来源和核验流程](../skills/nature-academic-search/SKILL.md) |
| 论文阅读与证据整理 | [怎样把论文结论定位到原文](../skills/nature-paper-card/SKILL.md) |
| 实验记录、统计与科研图表 | [遮阴试验的 RDA 结果支持哪些推断](../RDA-results/README.md) |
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

## 在本地打开交互图谱

在 `study-notes` 分支的仓库根目录运行以下命令，需要 Node.js 18 或更高版本。

```bash
npx --yes https://github.com/Egonex-AI/Understand-Anything/releases/download/v2.9.8/understand-anything-viewer.tgz .
```

从学习导览进入，可以按九个步骤阅读仓库。要追踪某个技能，可搜索技能名并打开对应的 `SKILL.md`。关系 `depends_on` 标记依赖，`routes` 标记清单或文档指向的材料，`calls` 连接已识别的调用。选中导览里的文件还可以按行查看中文讲解。[逐文件解读](code-lessons.json)
