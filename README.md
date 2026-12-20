# 2026 主流大模型、视频与图像 API 计费口径与成本账（开源数据表）

> 最后核验日期：`2026-12-20`｜默认换算汇率：`1 USD = 7.25 CNY`  
> 在线免登录交互计算器（支持 Prompt 缓存命中、272K 输入价格悬崖、视频 480P/1080P 分层打样）：  
> **https://xiaoxiangxueyuan.com/tools/llm-cost-calculator**

本仓库整理自 **小象学院（[xiaoxiangxueyuan.com](https://xiaoxiangxueyuan.com)）** 持续核验的公开 API 价格与实测口径，以纯静态结构化 JSON（[`data/llmPricing.json`](./data/llmPricing.json)）开放，方便开发者与技术负责人做多模型路由预算测算，也欢迎提 Issue / PR 同步各厂商最新调价。

---

## 1. 文本 / AI 编程大模型 API 计费口径

| 模型与档位 | 官方标准单价（每百万 Token） | 关键基准与控费要点 | 实测拆解 |
| --- | --- | --- | --- |
| **DeepSeek-V4.1-Flash（闲时）** | 输入 ¥1 / 缓存 ¥0.02 / 输出 ¥4 | Terminal-Bench 4.1 达 61.1；工作日非峰时及周末全天半价，MIT 开源 | [看实测](https://xiaoxiangxueyuan.com/blog/deepseek-v4-1-flash-1214-ascend-950dt-guide) |
| **DeepSeek-V4.1-Flash（峰时）** | 输入 ¥2 / 缓存 ¥0.04 / 输出 ¥8 | 工作日 9:00–12:00 与 14:00–18:00 峰时价，仅 MiniMax M4 标准版 2/5 | [看实测](https://xiaoxiangxueyuan.com/blog/deepseek-v4-1-flash-1214-ascend-950dt-guide) |
| **MiniMax M4 标准版（国内）** | 输入 ¥5 / 缓存 ¥0.30 / 输出 ¥20 | Terminal-Bench 4.1 为 56.6；常与 DeepSeek Flash 高低搭配做主脑 | [看实测](https://xiaoxiangxueyuan.com/blog/deepseek-v4-1-flash-1214-ascend-950dt-guide) |
| **MiniMax M4 Highspeed** | 输入 $1.60 / 缓存 $0.10 / 输出 $6.20 | 海外高速档，输出 200+ Token/秒，定价为标准版 2 倍 | [看实测](https://xiaoxiangxueyuan.com/blog/deepseek-v4-1-flash-1214-ascend-950dt-guide) |
| **OpenAI GPT-6.3 Astra** | 输入 $8 / 缓存 $0.40 / 输出 $40（超 272K 输入翻倍至 $16） | Terminal-Bench 4.1 67.3%（单任务均 $4.40）；生产环境需设 272K 上下文上限 | [看实测](https://xiaoxiangxueyuan.com/blog/gpt-6-3-astra-vs-claude-fable-5-2-cost-guide) |
| **Claude Fable 5.2** | 输入 $8 / 输出 $40 | Arena Agent 第 1（1,431 分）；默认深度思考，Terminal-Bench 单任务均 $49.98 | [看实测](https://xiaoxiangxueyuan.com/blog/gpt-6-3-astra-vs-claude-fable-5-2-cost-guide) |

**工程控费提醒**：同样是 `$8 / $40` 标价，因为默认思考 Token 消耗与 272K 阶梯输入价格悬崖，真实单任务账单可相差 10 倍以上；常规高频任务建议路由至国产低价档，重活再切海外旗舰。

---

## 2. 视频生成模型按秒计费口径

| 模型与档位 | 参考单价 | 45 秒单次估算与分层打样要点 | 实测拆解 |
| --- | --- | --- | --- |
| **阿里 HappyWan 480P** | ¥0.30 / 秒 | 约 ¥13.5；适合前期验分镜、运镜与节奏，价格仅为 1080P 的 1/4 | [看实测](https://xiaoxiangxueyuan.com/blog/seedance-2-6-pricing-vs-happywan-kling-flux-3-1) |
| **快手可灵 4.5（参考档）** | 约 ¥0.57 / 秒 | C 端折算参考，适合高性价比常规出片与动作连贯镜头 | [看实测](https://xiaoxiangxueyuan.com/blog/seedance-2-6-pricing-vs-happywan-kling-flux-3-1) |
| **阿里 HappyWan 720P** | ¥0.60 / 秒 | 约 ¥27.0；支持最高 45 秒连贯音画与多模态参考 | [看实测](https://xiaoxiangxueyuan.com/blog/seedance-2-6-pricing-vs-happywan-kling-flux-3-1) |
| **阿里 HappyWan 1080P** | ¥1.20 / 秒 | 约 ¥54.0；商业成片高清直出，建议前 (N-1) 次用 480P 验分镜、仅终稿切 1080P | [看实测](https://xiaoxiangxueyuan.com/blog/seedance-2-6-pricing-vs-happywan-kling-flux-3-1) |
| **FLUX 3.1 Video（半价期 4K）** | 约 ¥1.40 / 秒 | 半价期 4K 口径，适合主画面关键镜头 | [看实测](https://xiaoxiangxueyuan.com/blog/seedance-2-6-pricing-vs-happywan-kling-flux-3-1) |
| **Seedance 2.5 1080P（2.6 待挂牌基线）** | 约 ¥3.74 / 秒 | 16:9 1080P 折算，2.5 涨价后为 HappyWan 的 3.1 倍；2.6 拆出 Flash 档压试错成本 | [看实测](https://xiaoxiangxueyuan.com/blog/seedance-2-6-pricing-vs-happywan-kling-flux-3-1) |

---

## 3. 图像生成与分层 SVG 计费口径

| 模型与档位 | 参考单价 | 核心能力与选型分工 | 实测拆解 |
| --- | --- | --- | --- |
| **腾讯混元图像 3.5（2K）** | ¥0.20 / 张（仅成功输出计费） | 原生透明 PNG、视觉指代“圈哪改哪”与组图一致，电商免抠与系列改稿成本最可控 | [看实测](https://xiaoxiangxueyuan.com/blog/hunyuan-image-3-5-vs-nano-banana-3-cost-guide) |
| **Gemini Nano Banana 3（1K）** | 约 $0.0336 / 张（按汇率 7.25 约 ¥0.24 / 张） | 支持单次拆 3～6 层光栅图层与分层可编辑 SVG，适合设计精修与动效拆分 | [看实测](https://xiaoxiangxueyuan.com/blog/hunyuan-image-3-5-vs-nano-banana-3-cost-guide) |

---

## 4. 配套免费在线工具与公开课

- **在线成本计算器**（无需登录、实时拖动滑块对比月/年预算）：https://xiaoxiangxueyuan.com/tools/llm-cost-calculator
- **企业团队 AI Agent 落地成熟度自测**（6 题 2 分钟出五维雷达图与切入建议）：https://xiaoxiangxueyuan.com/tools/ai-readiness-check
- **25 门免费 AI 与数据科学体系课**（含 WorkBuddy、豆包工作、AI 提示词、Python、机器学习、数学基础，免登录公开讲义与代码）：https://xiaoxiangxueyuan.com/topic

---

## 5. 数据纠错与 PR 规范

厂商 API 定价变动频繁，欢迎直接提交 Issue 或 PR 更新 `data/llmPricing.json`：
1. 请附厂商官方定价页或正式公告链接；
2. 注明计费币种（`CNY` / `USD`）、是否有 Prompt 缓存价、峰谷价或上下文阶梯价；
3. 核验通过后同步更新在线计算器与本表。
