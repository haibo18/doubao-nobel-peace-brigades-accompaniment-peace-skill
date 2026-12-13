# Changelog / 变更日志

本项目遵循 [Keep a Changelog](https://keepachangelog.com/) 格式，版本号采用 [Semantic Versioning](https://semver.org/)。
This project follows [Keep a Changelog](https://keepachangelog.com/) and [Semantic Versioning](https://semver.org/).

## [0.1.0] - 2026-12-14 (Asia/Shanghai) / 2026-12-14

### Added / 新增
- 建立「和平国际旅（Peace Brigades International, PBI，1981）非武装第三方保护性陪同」候选课题仓库：受甘地与印度 Shanti Sena 和平军启发，以训练有素的非武装外国志愿者持续可见在场、配合国际应急响应网络，保护受威胁的本地人权捍卫者，覆盖 1983 尼加拉瓜首项、危地马拉模式发展、1994 起哥伦比亚项目，以及萨尔瓦多、斯里兰卡、海地、墨西哥、印尼、尼泊尔、肯尼亚、洪都拉斯等国，并记录 1996 Pfeffer 国际和平奖、2001 Martin Ennals 人权捍卫者奖、2001 年美国教友服务委员会（AFSC）诺贝尔和平奖提名、2011 Jaime Brunet 人权奖、2016 加泰罗尼亚和平建设者奖、2020 格尔尼卡和平与和解奖等认可。
- Initial candidate repository for Peace Brigades International (PBI, founded 1981) and unarmed third-party protective accompaniment: inspired by Gandhi and India's Shanti Sena peace army, trained unarmed foreign volunteers maintain a constant visible presence backed by an international emergency response network to protect threatened local human rights defenders, covering the first Nicaragua project (1983), the Guatemala model, the Colombia project (since 1994), and work in El Salvador, Sri Lanka, Haiti, Mexico, Indonesia, Nepal, Kenya and Honduras; records recognition including the 1996 Pfeffer International Peace Prize, the 2001 Martin Ennals Award for Human Rights Defenders, the 2001 Nobel Peace Prize nomination by the American Friends Service Committee (AFSC), the 2011 International Jaime Brunet Prize, the 2016 Catalan Peace Builders Award and the 2020 Gernika Prize for Peace and Reconciliation.
- 中英双语 README（README.md / README.en.md），章节逐条对齐。
- Bilingual READMEs (README.md / README.en.md) with section-by-section alignment.
- Lean 4 开放命题 stub（Topic.lean），和平轨道 `candidateStatement` 占位、`sorry` 未证。
- Lean 4 open-problem stub (Topic.lean); on the peace track `candidateStatement` is a placeholder with unproved `sorry`.
- Apache-2.0 许可声明；lakefile.toml、lean-toolchain、.gitignore。
- Apache-2.0 license; lakefile.toml, lean-toolchain, .gitignore.

### Notes / 说明
- 「有望获奖」为基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果。
- "Potential recognition" is a topic-selection judgment based on public prominence and influence; it is not a prediction of an award and not original research.
- 云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过，`sorry` 不代表已完成证明。
- No Lean toolchain or Mathlib cache in the cloud; lake build is not guaranteed, and `sorry` does not mean a completed proof.
