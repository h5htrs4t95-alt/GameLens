![GameLens — See. Understand. Act.](assets/previews/cover.svg)

[English](README.md)　/　[简体中文](README.zh-CN.md)　·　[Research Lab](https://h5htrs4t95-alt.github.io/GameLens/)　·　[Status](STATUS.md)　·　[Handoff](HANDOFF.md)

![Stage](https://img.shields.io/badge/Perception-COMPLETED-007d72?style=flat-square) ![Protocol](https://img.shields.io/badge/Evaluation-match%20held%20out-335485?style=flat-square) ![Mode](https://img.shields.io/badge/Client-read%20only-53576f?style=flat-square)

# GameLens

**See. Understand. Act.** 从可见像素理解游戏、模仿人类行为，研究实时决策。首个研究场景是 Dota 2，客户端保持只读。

> **0.4.0 · COMPLETED**　感知研究已完成，真实游戏自主操作尚未验证　[最新有效数据](metrics/latest.json)

## 不读取鼠标坐标，还能选对单位吗？

我们用六场新比赛的 51,394 个窗口预测接下来 200 毫秒的指令。给同样的面板模型加入战场信息后，Macro F1 从 **0.3235** 提升到 **0.3901**，与读入真人光标的面板模型接近。原始画面仍可能含悬停和点击反馈。

在 561 次目标已入选的多候选首次攻击中，模型首选命中 **58.6%**。把无法定位和没有发令的情况都计入，1,257 次首次攻击里，时机与单位同时正确的比例只有 **8.0%**。同类小兵子集里，最低血量规则表现更好。

![首次攻击的不同分母](assets/charts/selection.svg)

[实验方法和失败样本](docs/versions/v0.4.0.md) · [三种随机种子的统计结果](metrics/v0.4.0.json) · [研究进展](STATUS.md)


## 追加检验 · 森海飞霞

在另外六场比赛的 49,946 个窗口上，直接使用莉娜权重。加入战场信息后，宏平均 F1 从 0.2933 升至 0.3493，但首次攻击召回从 17.7% 降到 15.9%。时机和单位同时命中为 7.11%。这一组单独报告。

第一技能也能有多种指令形式。另四场比赛共 114 次可评第一技能，分类器和附近可见敌方英雄规则的宏 F1 分别为 0.748 与 0.761。这是条件分类试验，还没有检验最终技能是否命中。

## 早期实验 · 0.3

此前四场莉娜独立测试中，将单帧扩展为短时面板与可见箭头历史后，四类指令的 Macro F1 从 0.352 提高到 0.397。增加高频光标后总分提高，攻击召回下降。

| 版本 | 实验证据 | 边界 |
|---|---|---|
| [0.1 基础](docs/versions/v0.1.0.md) | 录像单步 107.7 毫秒 | 延迟不能代表决策正确率 |
| [0.2 影子](docs/versions/v0.2.0.md) | 后台窗口采集 32.0 FPS | 未取得实战成功证据 |
| [0.3 学习](docs/versions/v0.3.0.md) | 91,925 个监督窗口 | 没有输入战场单位 |
| [0.4 感知](docs/versions/v0.4.0.md) | 感知研究已完成，真实游戏自主操作尚未验证 | 见[能力边界](docs/limitations/README.md) |

![学习曲线](assets/charts/learning.svg)

## 系统架构

```mermaid
flowchart LR
  O[可见画面] --> V[视觉观察]
  V --> M[因果历史]
  M --> P[意图模型]
  V --> T[目标跟踪]
  P --> R[候选排序]
  T --> R
  R --> S[只读提案]
  L[录像指令] -. 离线标注 .-> E[训练与评估]
  S -. 独立评分 .-> E
```

图中包含研究目标。具体进展以[最新状态](STATUS.md)为准。策略不读取回放实体编号、隐藏位置或未来画面。读到的命令仅用于离线标注和评分。

## 查看证据

[模型对照](docs/experiments/README.md) · [性能](docs/benchmarks/README.md) · [数据说明](docs/datasets/README.md) · [失败与限制](docs/limitations/README.md)

![模型对照](assets/charts/baselines.svg)

<details><summary>训练损失与验证集曲线</summary>

![0.4 验证集](assets/charts/training04.svg)

![损失](assets/charts/loss.svg)
![验证](assets/charts/validation.svg)

</details>

## 研究方向

分别验证看见目标、决定攻击、选对具体单位和延迟后仍能保持身份。保留错误、拒绝和缺失样本。[路线图](ROADMAP.md) · [版本历史](CHANGELOG.md) · [参考资料](RESEARCH.md)

本仓库只发布经审核的聚合研究结果与原创图表。完整研发源码、私人历史、模型权重、录像、原始训练日志和操作组件保留在本地。可通过 [Issue](https://github.com/h5htrs4t95-alt/GameLens/issues/new/choose) 提交建议。任何建议都不会自动转化为可执行命令。
