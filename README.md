# ⚖️ awesome-legal-dsh

> 法律版 DeepSeek Harness 工具集合 —— 中文法律 AI × DSH 生态全景清单
> 按 star 数排列 · 分层收录（DSH 原生 / Skill / 广义 / 资源）· 持续维护

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## 📌 推荐项目（作者维护，最贴合"法律 × DSH"场景）

| star | 仓库 | 说明 |
|---|---|---|
| ⭐0 | **[kingselyjoe/dsh-legal-ip](https://github.com/kingselyjoe/dsh-legal-ip)** | 律师自媒体（Legal IP）套件：法律内容生产流水线（热点监测→选题→研究→写作→核验→合规→发布），13 skills + 内容 Matter + 发布门禁 |
| ⭐0 | **[kingselyjoe/dsh-legal-work-bench](https://github.com/kingselyjoe/dsh-legal-work-bench)** | DSH 原生律师办公工作台：画像机制 + 13 大领域 + 双闸门验证 + 审计链 + 案件管理 + 门禁审批 + 内容联动，25 skills |

> **办案用 work-bench，发内容用 legal-ip —— 两包一核矩阵**（work-bench 办案产出 → content-bridge 脱敏 → legal-ip 内容 → 热点回 feed 案源）

## 收录标准

- **A 类**：直接基于/适配 DeepSeek Harness 的法律项目（preset/skills/bundle）
- **B 类**：法律 Skill / Agent（可挂载 DSH、Claude Code、Cursor 等多端）
- **C 类**：广义法律 AI（模型/平台/Agent 框架）
- **D 类**：清单与资源

数据采集：2026-08-17（GitHub 搜索 + 仓库直查，star 为当时值）

---

## A. DSH 原生法律项目

| star | 仓库 | 说明 |
|---|---|---|
| ⭐2 | [niuniu-869/dsh-plugin-cas-kb](https://github.com/niuniu-869/dsh-plugin-cas-kb) | 中国会计准则/税法条款级检索 + 引用锚定 |
| ⭐1 | [ByronLeeeee/dsh-legal-dashboard](https://github.com/ByronLeeeee/dsh-legal-dashboard) | Matter-aware 法律工作台仪表盘 + 文档 Agent 工具 |
| ⭐1 | [songoao25/dsh-contract-drafting-agent](https://github.com/songoao25/dsh-contract-drafting-agent) | 11 阶段合同起草模式（5 路并行审查/16 点校验） |
| ⭐0 | [wesky820/dsh-law](https://github.com/wesky820/dsh-law) | 深法：本地法律工作台插件（案件看板/日程期限/法律主题） |
| ⭐0 | [245678000000/dsh-legal](https://github.com/245678000000/dsh-legal) | 法律智能体操作系统（Matter/溯源链/Legal Guard） |
| ⭐0 | [liuranfeng/contract-review-plugin-dsh](https://github.com/liuranfeng/contract-review-plugin-dsh) | 合同审查插件（⚠️ 空壳，仅 LICENSE） |
| ⭐0 | [kingselyjoe/dsh-legal-ip](https://github.com/kingselyjoe/dsh-legal-ip) | 律师自媒体套件（13 skills 内容生产流水线） |
| ⭐0 | [kingselyjoe/dsh-legal-work-bench](https://github.com/kingselyjoe/dsh-legal-work-bench) | DSH 原生律师办公工作台（25 skills） |

## B. 法律 Skill / Agent（可挂 DSH、Claude Code、Cursor 等）

| star | 仓库 | 说明 |
|---|---|---|
| ⭐731 | [CSlawyer1985/claude-for-legal-ZH](https://github.com/CSlawyer1985/claude-for-legal-ZH) | Claude for Legal 中国法版本（13 领域，明确支持 DSH） |
| ⭐194 | [zhou210712/claude-for-legal-ZH](https://github.com/zhou210712/claude-for-legal-ZH) | Claude for Legal 中国法版本（早期版） |
| ⭐173 | [CSlawyer1985/china-lawyer-analyst](https://github.com/CSlawyer1985/china-lawyer-analyst) | 中国法律分析 Skill |
| ⭐139 | [Golden2002/legal-research-skill](https://github.com/Golden2002/legal-research-skill) | 法律检索 Agent Skill（Cursor/Claude Code/OpenCode） |
| ⭐79 | [wesky820/china-law-case-analysis-skills](https://github.com/wesky820/china-law-case-analysis-skills) | 中国法律类案分析 skills |
| ⭐67 | [pa1nrui1/legal-skills](https://github.com/pa1nrui1/legal-skills) | 中国法律工作流 skills for AI agents |
| ⭐15 | [katejianglaw/refine-legal-chinese](https://github.com/katejianglaw/refine-legal-chinese) | 法言法语：法律中文写作润色 Skill |
| ⭐11 | [chouenchieh/china-law](https://github.com/chouenchieh/china-law) | 中国法律实务插件（45 技能 + 北大法宝 MCP + 2190 部法律） |
| ⭐9 | [MAXXXXXLI/workbuddy-cn-legal-skills](https://github.com/MAXXXXXLI/workbuddy-cn-legal-skills) | WorkBuddy 中国法律 skills（合同/数据合规/AI/劳动/IP/争议） |
| ⭐6 | [XimilalaXiang/Law](https://github.com/XimilalaXiang/Law) | 中国法律 assistant Skill（咨询/诉讼/合同/检索） |
| ⭐6 | [christyxk-ship-it/chinese-lawyer-case-ocr-skill](https://github.com/christyxk-ship-it/chinese-lawyer-case-ocr-skill) | 律师卷宗 OCR skill |
| ⭐6 | [oxunafufa55/claude-for-legal-china-IP](https://github.com/oxunafufa55/claude-for-legal-china-IP) | 中国知识产权法律工作流套件 |
| ⭐5 | [happylawyer/lawyer-six-steps-skill-v2](https://github.com/happylawyer/lawyer-six-steps-skill-v2) | 律师六步诉讼分析 skill |
| ⭐3 | [Neochorne/china-medical-ad-compliance-skill](https://github.com/Neochorne/china-medical-ad-compliance-skill) | 中国医疗器械广告合规 skill |
| ⭐3 | [ariel-lee-1023/prc-legal-sources](https://github.com/ariel-lee-1023/prc-legal-sources) | PRC 权威法源库（现行法/司法解释/指导案例） |
| ⭐2 | [pa1nrui1/enterprise-legal-ops](https://github.com/pa1nrui1/enterprise-legal-ops) | 本地优先企业法务工作台 |
| ⭐2 | [Xigua9xi/ai-legal-review-skillkit](https://github.com/Xigua9xi/ai-legal-review-skillkit) | 人工复核型合同审查 skillkit |
| ⭐1 | [jaychouluo-cpu/legal-ai-workbench](https://github.com/jaychouluo-cpu/legal-ai-workbench) | 企业法务 AI 工作台前端（React，可离线） |
| ⭐0 | [245678000000/legal-skillshub](https://github.com/245678000000/legal-skillshub) | 法律人 AI Agent Skills 中心 |
| ⭐0 | [caocong1/ai-for-china-legal](https://github.com/caocong1/ai-for-china-legal) | 法律 AI 插件套件 |
| ⭐0 | [CltemK/LawyerPracticeKit](https://github.com/CltemK/LawyerPracticeKit) | LegalFlow AI：中国律师生产力套件 |
| ⭐0 | [vickywu97/verified-chinese-law-kb](https://github.com/vickywu97/verified-chinese-law-kb) | 2327 条逐行核验的中国成文法（8 部法律） |
| ⭐0 | [wenxin097-ship-it/legal-ip-skills-cn](https://github.com/wenxin097-ship-it/legal-ip-skills-cn) | Codex 中国法律与知产 skills |

## C. 广义法律 AI（平台 / 模型 / Agent 框架）

| star | 仓库 | 说明 |
|---|---|---|
| ⭐1000 | [AndrewZhe/lawyer-llama](https://github.com/AndrewZhe/lawyer-llama) | 中文法律 LLaMA |
| ⭐514 | [thunlp/CAIL](https://github.com/thunlp/CAIL) | 中国法律智能挑战赛 |
| ⭐29 | [abaiar/-LexAI](https://github.com/abaiar/-LexAI) | 小理智法 AI：法律咨询平台（LangChain + 得理法律数据库） |
| ⭐19 | [LawMotion-AI/Vibe-Lawyering](https://github.com/LawMotion-AI/Vibe-Lawyering) | 法律人 AI 工具箱（聚合 Skills + MCP） |
| ⭐18 | [mackinhos/Contract-Analyze-Agent](https://github.com/mackinhos/Contract-Analyze-Agent) | 智能合同审查 agent（Streamlit） |
| ⭐11 | [falltwo/Contract-compliance-agent](https://github.com/falltwo/Contract-compliance-agent) | 合同合规 agent（RAG + 多工具） |
| ⭐10 | [anylegal-ai/anylegal-oss](https://github.com/anylegal-ai/anylegal-oss) | 开源法律 AI agent harness（可加载 SKILL.md） |
| ⭐7 | [Haowrite/law_agent](https://github.com/Haowrite/law_agent) | Langgraph + RAG AI 法律助手 |
| ⭐4 | [huodebing-alt/agentic-china-lawyer](https://github.com/huodebing-alt/agentic-china-lawyer) | 独立律师多 Agent 助手（模型无关） |
| ⭐4 | [shaojiajie123/TaxRiskAgent](https://github.com/shaojiajie123/TaxRiskAgent) | 财税法律 AI Agent（RAG + 混合检索） |
| ⭐4 | [nh59yytyd5-dev/chinalaw-cli](https://github.com/nh59yytyd5-dev/chinalaw-cli) | 中国法律法规检索 CLI |
| ⭐3 | [an-s57/legal_agent](https://github.com/an-s57/legal_agent) | AI 法律助手（RAG + LangChain） |
| ⭐2 | [baobaodawang-creater/moot-court-ai](https://github.com/baobaodawang-creater/moot-court-ai) | AI 模拟法庭（DeepSeek + Qwen 对抗） |
| ⭐2 | [lovepotatochips/AILegalAgent](https://github.com/lovepotatochips/AILegalAgent) | 一站式 AI 法律服务（查询/咨询/文书/审核） |
| ⭐1 | [Fengfelix/legal-cn-api](https://github.com/Fengfelix/legal-cn-api) | 中国法律检索 API（x402 微支付） |
| ⭐1 | [mcf20/legal-mind](https://github.com/mcf20/legal-mind) | 法律咨询/文书/案例检索平台 |
| ⭐1 | [SeVen0301/ai_legal_agent_team](https://github.com/SeVen0301/ai_legal_agent_team) | 多 Agent 法律团队协作系统 |
| ⭐0 | [yanthrayakella/Sololex_Ai-AI-law-Firm-](https://github.com/yanthrayakella/Sololex_Ai-AI-law-Firm-) | SoloLex：独立律师 AI 法律操作系统 |
| ⭐0 | [stevenlinlin/LexAgent](https://github.com/stevenlinlin/LexAgent) | 法律 AI 合同审查系统 |
| ⭐0 | [victorzhong0110/open-legal-aid](https://github.com/victorzhong0110/open-legal-aid) | 请不起律师的人用的本地法律自助助手 |
| ⭐0 | [wushuang1005/legalrag-fastapi](https://github.com/wushuang1005/legalrag-fastapi) | 多领域中文 LegalRAG Agent |

## D. 清单与资源

| star | 仓库 | 说明 |
|---|---|---|
| ⭐125 | [lilialla/awesome-legal-ai-zh](https://github.com/lilialla/awesome-legal-ai-zh) | 一站式开源 AI 工具地图（200+ 仓库，按场景分类，标注可否商用） |
| ⭐19 | [LawMotion-AI/Vibe-Lawyering](https://github.com/LawMotion-AI/Vibe-Lawyering) | 法律人 AI 工具箱（聚合 Agent Skills + 法律数据库 MCP） |
| ⭐2 | [leo123-tto/legal-ai](https://github.com/leo123-tto/legal-ai) | 法律 AI 工作流/知识库项目合集（刘成律师） |
| ⭐0 | [appleoppa/awesome-legal-ai-zh](https://github.com/appleoppa/awesome-legal-ai-zh) | awesome-legal-ai-zh 镜像 |

---

## 维护

- **贡献**：欢迎 PR/Issue 收录新项目（附仓库链接 + 一句话说明 + 类型）
- **数据更新**：star 数会过时，欢迎提交更新
- **收录倾向**：A 类（DSH 原生）优先收录；B/C 类标注多端兼容性

## License

MIT © awesome-legal-dsh contributors
