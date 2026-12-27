---
name: deepseek-search
description: 使用 DeepSeek 搜索引擎做实时网页搜索、以文搜图/以图搜图、把网页抓成 Markdown，或做多步深度思考搜索（服务端自主搜索/打开网页/页内查找并带引用作答）。当用户需要联网查最新资讯/时效信息、核实事实、找一手来源、精读某个网页正文、按描述找图片或按图片找同款/出处，或需要多跳查证、交叉验证、综述对比时使用。
---

# DeepSeek 搜索：先最省，证据不够再升级

脚本只执行，由你读表选路由。**先参考成本再决策**：成本已固化在「动作」列里——照表执行即可，不要为省钱额外权衡（选错路线的代价远大于省下的钱）。

两层决策，别混：

- **路由层**：调哪个脚本，由**你自己**（本地 agent 的模型）读本文后判断。**没有决策脚本、没有规则引擎、没有 `decide.py`**。
- **执行层**：`search`/`fetch` 的 query 与 URL 由你在调用前写死；`deep-think` 一旦调用，**内部搜什么、打开哪些页由服务端模型自决**（`tool_choice` 无法强制）。

成本硬规则（已固化，不必另算）：

1. **时段**：模型 token 高峰（工作日 09:00–12:00、14:00–18:00 北京时间）是空闲的 2 倍 → 不急的批量活先 `bash scripts/deepseek-search.sh peak` 确认，排到空闲时段；用户在等就别等。
2. **两本账**：`search`（含文本与图片搜索）/`fetch` ¥0.005/次（与 `count` 无关，一次多拿；文本与图片搜索共用账号 100 QPS）；`deep-think`（含 `--image-*` 按图搜索）搜索免费只计 token，单搜索 ≈¥0.004，**不比 search 贵**——别为省 ¥0.001 纠结选型。
3. **真正省钱的开关**：不调工具 > 排空闲（−50%）> `--effort low`（−36%）> `--max-tokens` > 多轮用 `chat`（`responses` 贵 3–7 倍）。`--brief` / `--max-answer-chars` / 视图裁剪**只省你的上下文、不省钱**。

入口：`bash scripts/deepseek-search.sh search|fetch ...`；`bash scripts/deepseek-deep-think.sh "<问题>"`（等价 `deepseek-search.sh deep-think`，可加 `--image-*`）；`bash scripts/deepseek-peak.sh`。

## 路由（读表即选，不额外查文档）

| 路由 | 判定条件 | 动作（含省钱默认值） |
| --- | --- | --- |
| `no_search` | 无事实性需求、不涉时效、答案已在上下文（问候、改写、纯分析） | 直接回答，**不联网**（唯一省 100% 的选项） |
| `only_search` | 单点短事实 / 封闭式问题；**请求前就能写出最终 query**；答案大概率在摘要里 | `search --count 8 --min-score 1.5`；摘要够就答，不 fetch |
| `search_and_fetch_once` | 摘要不够但有明确缺口（原文/定义/参数表/代码）；候选源少；或用户直接给了 URL | `search` 筛高分 → `fetch` ≤3 页；给了 URL 就直接 `fetch` |
| `text_to_image` | 按描述找图片/海报/配图（以文搜图），要图片链接 | `search --type text_to_image "<描述>" --count 8 --min-score 1.5`；直接给图片链接 |
| `image_to_image` | 用户给图（URL / 本地文件 / Base64），找同款、相似图或出处（以图搜图） | `search --type image_to_image --image-url/--image-file ... [--query "<辅助词>"] --count 8 --min-score 1.5` |
| `deep_think` | **无法在请求前可靠写出最终 query**，或一次搜索后大概率要追问/验证；**带图且需多步识别/查证** | `deep-think`；**核对类加 `--effort low`**，多跳/综述用默认 `high`；带图加 `--image-url/--image-file` |

升级路径：`only_search` → 摘要不够 `search_and_fetch_once` → 仍不足 `deep_think`。**不要一上来就 deep_think**；一轮 `fetch` ≠ 深度搜索（深度搜索的核心是读完材料后生成新检索意图再搜，该循环在服务端）。

`deep_think` 触发信号（命中任一）：多跳串联、来源冲突需交叉验证、综述/对比调研、追踪版本演变、时效+新鲜度判断、第一轮质量差、推理与事实混合、用户显式要求深挖、带图且需多步解读/查证、愿以延迟换质量。纯找图/以图搜图用 `search --type ...`，别走 `deep_think`。

`rerank_score ≥ 1.5` 为优质（`authN ≥ 3` 极权威；参考信号，非硬规则）：优质 ≥2 且一致 → `only_search`；0 个 → `deep_think`；1 个但要原文 → `search_and_fetch_once`；≥2 但矛盾 → `deep_think`。

## 硬性纪律

- 关键词化：把长问题压成 2~6 个检索词（query ≤128 字符）；摘要够就答、不 fetch；`fetch` 一轮 ≤3 页，只抓最可能含细节的链接。
- `deep-think` 失败不重试（步数不可参数化，上限约 20）：`answer` 明确说「未找到可靠信息」且问题本可固化成 query 时，**降级调一次 `search`**（¥0.005）；一次调用只解决一个可独立表述的检索目标。
- 默认只消费 `answer` + `citations`（只有 url + title，不带正文；要原文再 `fetch`）；不回传 `--verbose`，不复述 `--summary`。

## 不可为

- `tool_choice` 不支持强制联网；不要自己拼 API 请求去试。
- 图片搜索不接 `fetch`（`fetch` 抓网页正文、不抓图）。
- 多轮优先 `chat` 且状态与协议绑定；上一轮用过联网工具的回复**不能续写**，中断就重发原始请求。
- 402 余额不足：告知用户充值，**不重试**（deep-think 同样）。

## 按需查阅（常规 search 不必查）

- `search` / `fetch` 全部参数与检索语法：`bash scripts/deepseek-search.sh search --help` 或 `bash scripts/deepseek-search.sh fetch --help`（免费；search 仅 ~474 tok）；`--dry-run` 打印请求体，同样免费。
- 图片搜索（以文搜图 / 以图搜图、限制、图片链接）：`references/image-search.md`
- deep-think 参数 / 返回视图 / 多轮 / 服务端限制：`references/deep-think.md`（不用 `deepseek-deep-think.sh --help`，比 reference 贵）
- 异常码与边界情况：`references/errors.md`
- 命令一览 / 产物位置 / API 文档：`references/operations.md`
