# Zafonyx Local — 公开安全文档

[Zafonyx Local](https://www.zafonyx.com) 是一款面向 Windows、macOS、iOS、visionOS 与 Android 的本地优先密码管理器与机密存储。本仓库是其公开安全文档：产品保护什么、如何设计以保护之，以及它不声明什么。

| | |
|---|---|
| **Document status** | Public |
| **适用版本** | 2.0 至 2.4.1（Shipped）及 2.5.0（Planned） |
| **受众** | 安全评审人员、采购团队、集成方、用户 |
| **许可** | [CC BY-ND 4.0](../../LICENSE) |

---

## 30 分钟评估本产品

您无需保密协议、销售电话或问卷即可形成初步判断。按以下顺序阅读，在达到您的评审标准处即可停止。

| 时间 | 阅读 | 回答的问题 |
|------|------|-------------------------|
| 5 分钟 | 本页 | 它是什么，它又诚实地不是什么？ |
| 10 分钟 | [密码学](cryptography.md) | 哪些原语、哪些密钥、存放在哪里、哪些未经证明 |
| 5 分钟 | [威胁模型](threat-model.md) | 我们防御谁，以及明确不防御谁 |
| 5 分钟 | [数据保护](data-protection.md) | 什么能离开设备（极少）以及由谁控制 |
| 5 分钟 | [保障](assurance.md) 与 [未决问题](open-questions.md) | 什么已验证、什么仅为设计、什么未经证明 |

随后使用 [企业常见问题](enterprise-faq.md) 将上述内容映射到采购问卷；若您要报告漏洞，请参阅 [SECURITY.md](SECURITY.md)。

---

## 产品是什么

- **本地优先。** 密保库及其密钥留在设备上。没有服务器持有二者，没有云同步，使用密保库亦无需账户。
- **五个平台**共用一套用户界面：Windows、macOS、iOS、visionOS、Android。Linux 为 Planned；不支持 Web，近期亦无计划。
- **一次性购买。** 可通过平台商店完成，单机构建也可直接购买。无订阅。
- **Shipped** 至 2.4.1：经硬件包裹、仅在用户在场后释放的密保库密钥，带经验证迁移的加密关系型存储，密封备份容器，经认证的后量子传输，内置验证器，作为平台身份验证器的通行密钥。
- **Planned**：包含银行卡与加密货币备份记录的 Wallet 区块（2.5.0）。Planned 内容为设计，非 Shipped 行为，凡出现处均如此标注。

---

## 文档地图

| 文档 | 回答 | 适合读者 |
|----------|---------|--------------------|
| [cryptography.md](cryptography.md) | 原语、参数、密钥层级、托管层级、声明标识符 | 密码学家或安全架构师 |
| [threat-model.md](threat-model.md) | 资产、对手方、信任边界、残余风险 | 进行风险评估或设计评审 |
| [data-protection.md](data-protection.md) | 数据清单、外泄路径、第三方、保留 | 隐私官、DPO 或法务评审 |
| [data-monitor.md](data-monitor.md) | 动手网络抓包指南，将观测到的流量与声明对照 | 想亲自验证外泄路径的人 |
| [assurance.md](assurance.md) | 什么已验证、如何验证、什么未经认证 | 审计声明而非仅阅读 |
| [enterprise-faq.md](enterprise-faq.md) | 采购形态的答案、不适用列表、保密协议边界 | 填写供应商问卷 |
| [glossary.md](glossary.md) | 各文档所用术语 | 初次接触产品或领域 |
| [milestones/00-overview.md](milestones/00-overview.md) | 架构、依赖、贯穿不变量 | 一页纵览全系统 |
| [milestones/](milestones/) m0–m7 | 每里程碑一文档：目标、问题、设计、被拒方案、属性、风险 | 评审特定保证 |
| [open-questions.md](open-questions.md) | 未决范围决策、已知限制、如何阅读声明 | 判断各声明适用范围 |
| [SECURITY.md](SECURITY.md) | 如何报告漏洞 | 研究人员或分诊发现 |
| [documentation-set.md](documentation-set.md) | 披露模型：发布什么、保留什么及原因 | 核对一致性 |

---

## 我们发布什么、保留什么

本文档撰写于商业安全产品通常公开的层级：足以让读者评判设计并决定是否信任，不足以复现产品或针对特定构建发动攻击。

**已发布**：产品目标、各里程碑确立的安全属性、威胁模型、设计选择与被拒替代方案、影响面向用户保证的密码原语与参数类别、平台所依赖的能力层级、可从实现外部检查的保证、已知限制、发布时间表。

**保留**：各平台实现细节、仓库布局、函数与模块名、模式与线缆格式、软件包与商店标识符、精确调优阈值与成本参数，以及任何凭据或每设备值。

完整模型（含书面协议下可提供内容）见 [documentation-set.md](documentation-set.md)。产品调优值以范围或定性表述发布。由已发布标准固定的常量——默认一次性代码周期、密码密钥长度等——准确发布，因隐瞒只会掩盖已在公共领域的标准。

---

## 我们不声明什么

评审人员应将任何强于下列清单的解读予以折扣：

- **尚无第三方安全审计或认证。** 不持有也不暗示 SOC 2、ISO/IEC 27001、FIPS 140-3 或 Common Criteria 验证。[保障](assurance.md) 说明已验证与未验证内容。
- **不防护已泄露的操作系统**，亦不防护在密码操作期间注入运行进程的代码。硬件包裹加固离线副本与静态内存；并非运行时沙箱。
- **无云、无同步、无恢复。** 无服务器端密保库、无密钥托管、无法恢复忘记的备份口令。这是设计属性，而非缺失功能。
- **无服务器持有密保库、无服务器强制许可。** 没有服务器持有密保库数据、托管密钥或您的密保库副本。平台商店——或对单机构建而言，供应商的权益端点——被咨询以确认购买；二者均不接收密保库数据。
- **Planned 里程碑为设计。** M5–M6 描述预期范围；非 Shipped 行为，发布前无保证。

---

## 仓库结构

```
README.md                 仓库总览（各语言区域）
SECURITY.md               仓库安全总览（各语言区域）
LICENSE                   CC BY-ND 4.0
Makefile                  文档检查单一入口
docs/en/                  英文文档集（本树之源）
docs/en/README.md         本页英文版
docs/en/SECURITY.md       英文漏洞披露政策
docs/en/documentation-set.md  披露模型与里程碑索引
docs/en/milestones/       每里程碑一文档，m0 至 m7
docs/{locale}/            本树的翻译镜像
tools/docs_check.py       披露与一致性门禁
tools/hooks/              拒绝自动化合著者 trailer 的 commit-msg 钩子
.github/workflows/        每次 push 与 pull request 运行门禁
```

门禁在 CI 中于每次 push 与 pull request 运行：偏离披露模型的文档，或相互矛盾的文档，将导致构建失败而非仅靠评审发现。亦扫描提交历史并拒绝来自写提交工具的合著者 trailer，自动化工具不会被记为本仓库贡献者。本地 `make check` 运行同一检查。`make self-test` 证明规则仍会触发。

`commit-msg` 钩子在提交存在前即拒绝该 trailer。每个克隆启用一次：

```bash
git config core.hooksPath tools/hooks
```

携带该 trailer 的提交信息将被直接拒绝，故无法进入历史，亦无需事后改写。

## 报告漏洞

请勿公开提 issue。见 [SECURITY.md](SECURITY.md) 了解私密渠道、范围及应包含内容。切勿发送真实密保库内容、密码、种子或私钥。

## 许可

本文档按 [CC BY-ND 4.0](../../LICENSE) 许可：您可在注明出处的前提下未修改地再分发。产品本身为专有软件。