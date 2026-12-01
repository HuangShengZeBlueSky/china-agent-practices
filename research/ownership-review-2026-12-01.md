# 两类来源怎样核对归属与版本

2026-12-01，P1-01 国内既有来源专项 29 → 31 条。计数单位是有专项记录的仓库；阶段验收仍有版本、许可与归档差异待查。

| 项目 | 原始记录与本日观察 | 本次判断 |
| --- | --- | --- |
| 网易有道 LobsterAI | 冻结 b649d5c，10-26 审计 cbbe649，本日 main 为 [781a7aa](https://github.com/netease-youdao/LobsterAI/commit/781a7aae47b4bbc8e0671a9fd85d5c13b55eddfe)，未归档。中英文官网正文标注有道与 DSH 并链接 GitHub，页面显示 11.27，提交消息为版本升至 11.30。 | 官网、固定 README 的归属自述、根 MIT 许可署名可相互核对。官网展示版本、源码提交与用户安装版本分别保留；桌面效果展示不能计为运行证据。 |
| 个人多产品归档 | 冻结 1c9239c；10-26 审计 4e60dd8；本日 main [db8b1cf](https://github.com/ahang1598/doubao-workbuddy-qwenwork-skills/blob/db8b1cff885a850462c5871e067f63c8608a192d/README.md)，未归档。作者明确自述从本机同步，并说明“最近同步”摘要不会跟定时任务自动更新。根目录列表未见许可文件，许可元数据为空。 | 固定副本能证明提交中存在相应字节；产品内置来源、发行日期、原作者和生产宿主仍需各自的一手证据。每日提交也不能把手写摘要变成最新变更清单。 |

[有道中文官网](https://lobsterai.youdao.com/)与[英文官网](https://lobsterai.youdao.com/en)本日均打开。搜索索引里仍能遇到 OpenClaw 文字；冻结版确有 OpenClaw 相关管理代码，而本日固定 README 和官网描述 DSH。此次没有将新版运行时套用在旧版技能，也没有从入口文字推断迁移兼容性。[新版文件及许可清单](../snapshots/netease-youdao/LobsterAI/781a7aae47b4bbc8e0671a9fd85d5c13b55eddfe/manifest.json)只覆盖两份原文。[冻结技能和宿主](solutions/lobster-frontend-skill-routing.md)另作路径级解读。

第三方归档的旧文字写“不镜像原文”，但历史清单确实存在。通过 Git blob 读取 4e60dd8 的 6,869,205 字节清单，清单记 72 个分片、602,297,719 字节及总摘要；本日还列到远端分片。此处只核清单与目录，没有重新拼接验算整包。1c9239c 在 catalog/snapshots.json 的历史成功记录仍保留。旧记录描述的备份事实与许可依据应分栏解释；新 HEAD 本批只登记来源、可复核标识和阅读结论，没有复制许可不明的正文。源码主索引的旧字段后续连同看板生成链一起复核。[历史大清单](../snapshots/ahang1598/doubao-workbuddy-qwenwork-skills/4e60dd8977eee1d770dd22de4780a4b54385adb8/manifest.json)。

下一步按旧审计逐行核对十个当时缺版本，区分整包、已存节选、未存、后续版本取代四种情况；先处理 LobsterAI 的 cbbe649，保留 P1-01 其余归属与迁移问题。两条新 HEAD 均留在增量记录，冻结分母保持。
