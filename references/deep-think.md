# deep-think：深度思考搜索（方案 A）

把整个多步检索外包给 DeepSeek 服务端：模型自己生成检索词、打开网页、页内查找、边推理边求证，最后带引用作答。**客户端不执行任何工具，只发一次对话请求。**

```bash
bash scripts/deepseek-deep-think.sh "<一个可独立表述的检索目标>"
bash scripts/deepseek-deep-think.sh "<问题>" --summary     # 多一行检索轨迹
bash scripts/deepseek-deep-think.sh "<问题>" --json        # {"answer","citations"}
bash scripts/deepseek-deep-think.sh "<问题>" --stream      # SSE 流式（默认非流式，最稳）
bash scripts/deepseek-deep-think.sh "<追问>" \
  --history .cache/deep-think/history.json \
  --save-history .cache/deep-think/history.json            # 多轮

# 带图提问：用户消息带图时服务端可按图搜索（kind=deep_image_search，结果带 image_url）
bash scripts/deepseek-deep-think.sh "这张图是什么？按图查找出处" --image-url "https://.../a.png"
bash scripts/deepseek-deep-think.sh "识别并核实这张图" --image-file ./a.jpg --summary
```

图片输入三选一：`--image-url` / `--image-base64` / `--image-file`（自动转 base64，≤32 MiB，JPEG/PNG/GIF/WebP）。`--dry-run` 会遮蔽 Base64，不把整段图片数据打进上下文。默认视图仍只有 `answer` + `citations`；要图片链接本身用 `search --type image_to_image`。

常用参数：`--protocol chat|messages|responses`（默认 `chat`）、`--model`（默认 `deepseek-flash`）、`--effort low|high|max`（默认 `high`）、`--converge`（软收敛提示，默认关）、`--max-tokens`、`--max-citations`（默认 8）、`--max-answer-chars`、`--thinking-chars`、`--log`、`--dump-raw`、`--timeout`、`--dry-run`。

**`--effort` 怎么选**（默认 `high`）：单点核对/只要结论 → `low`（实测同题省 ~36%）；多跳、来源冲突、综述 → 用默认 `high`（推理深度不够会答错）。`--converge` 加一句「够用即停」，只是提示词、不保证生效，默认关。

## 返回什么（默认视图只有两样东西）

```json
{"answer": "...", "citations": [{"url": "...", "title": "..."}]}
```

- `answer` 与 `citations` 是**你唯一需要消费的内容**；`citations` 只有 url + title，**不带正文**，要原文再 `fetch` 那个 URL。
- 默认**只返回** `answer` + `citations`：没有状态行、没有 `usage`、没有思考/轨迹/`signature`/`cited_text`/`snippet`。
- `usage` 仅在 `--summary` / `--verbose` 时打到 stderr，或 `--log` 落盘；`--brief` 只输出正文。
- `--summary` 追加一行 `trace_summary`（如「搜索3次，打开2页」），只用来判断检索量是否异常，**不要在下轮复述**。
- `--verbose` 是诊断视图：**不要回传进后续上下文**，要留档自己落盘。

调用粒度：**一次调用只解决一个可独立表述的检索目标**；别把一个大问题机械切碎，也别在 `deep-think` 之后指望还有更高级的检索路径（它已是顶层）。

## 多轮

`--history` / `--save-history` 指向**同一个 skill 私有状态文件**（默认 `.cache/deep-think/history.json`），脚本负责原样回传上一轮的协议字段（`server_tool_calls` / `kind` / `signature`）。**你不需要、也不应该**把这些字段搬进上下文。

- 上一轮用过联网工具的回复**不能续写**，中断就重发原始请求。
- 状态文件与协议绑定：`chat` 写的状态不能拿去跑 `--protocol responses`（直接报错，不发请求）。
- **多轮优先用 `chat` 协议**：`responses` 每轮要把 output items 全塞回 `input`，贵 3–7 倍。
- 没有有效 `signature` 时，之前读过的网页不会拼回上下文（回答正文仍在）。
- 只想问一个新问题，就别带 `--history`。

## 边界（照做）

- `tool_choice` 不支持强制联网；本脚本从不发送，也不要自己拼请求去试。
- `deepseek_web_search` 不能与其他服务端工具（含 `web_search`、`custom`、`namespace`）同时声明；`allowed_domains` / `blocked_domains` / `user_location` 不支持。
- 服务端最多约 **20 次**工具调用后作答；**没有限步参数**（20 是硬顶，不是可调项），能调的只有 `--effort` / `--converge` / `--max-tokens`。
- 不要期望用「继续搜」的追加调用延长检索，也不要对答案不满意就自动重试 deep-think。
- 图片搜索有两条路：要结构化图片结果与链接 → `search --type text_to_image|image_to_image`（¥0.005/次）；带图做多步识别/查证并带引用作答 → `deep-think --image-*`（服务端 `kind=image_search`/`deep_image_search`，只计 token，`usage.server_tool_use.tool_image_search` 计数）。两种方式服务端工具均不按次计费；`deep-think` 的图片搜索由模型自决（`queries` 为空数组），不能强制。
- 生成中失败（HTTP 200 但带 `error` / `status: failed`）脚本会打印错误 + usage 并 exit 2；`content_filter` / `length` 不会伪装成功。
