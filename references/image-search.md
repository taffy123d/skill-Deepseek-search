# 图片搜索（以文搜图 / 以图搜图）

同一个 `/v1/tools/search` 端点，`--type` 切到图片搜索；结果与文本搜索同结构（含 `title`/`url`/`summary`/`rerank_score`/`authority` 等），每条多一个 `image` 对象，展示在 `IMG:` 行。

```bash
# 以文搜图：按描述找图片
bash scripts/deepseek-search.sh search "DeepSeek V4 发布海报" --type text_to_image \
  --count 8 --min-score 1.5

# 以图搜图：三选一给查询图，query 可省略或作为辅助文本
bash scripts/deepseek-search.sh search "同风格海报" --type image_to_image \
  --image-url "https://example.com/a.png" --count 8 --min-score 1.5
bash scripts/deepseek-search.sh search --type image_to_image --image-file ./a.jpg \
  --region 0.1,0.1,0.9,0.9                     # 只搜图中指定区域（相对坐标 0~1）
bash scripts/deepseek-search.sh search --type image_to_image --image-base64 "<纯标准Base64>"
```

- 查询图：JPEG/PNG/GIF（首帧）/WebP，单图 ≤32 MiB，`--image-url` ≤8192 字符，请求体 ≤48 MiB；`--image-base64` 不接受 `data:` 前缀。
- 图片链接（`--image-link`，默认 `url`）：`url`/`thumbnail_url` 是 DeepSeek 临时链接，**有效期 7 天、无需 API Key、不计费**，过期 410，重搜即可拿新链接；`originurl` 是原站图片地址，可能缺失或不可访问；`none` 不输出图片链接（省 token）；`--full-meta` 显示全部。
- `--need-content` 时图片搜索的 `content` 是文字/图片分段数组（默认 `false` 为空数组）；`--budget` 只约束摘要，图片链接较长，上下文紧时用 `--image-link none` 或 `--count` 控量。
- 文本搜索语法（`site:`、`lang:`、`after:`、`--phrase` 等）仅 `type=text` 支持；图片搜索传了会直接报错，不静默忽略。
- 与文本搜索同价（¥0.005/次、无结果/失败不计费），共用账号 100 QPS；400 `Content Exists Risk` 或图片无效不重试，503 图片预处理繁忙已自动退避重试。

## 图片搜索的两条路（与 deep-think 的分工）

- 图片搜索有两条路：要结构化图片结果与链接 → `search --type text_to_image|image_to_image`（¥0.005/次）；带图做多步识别/查证并带引用作答 → `deep-think --image-*`（服务端 `kind=image_search`/`deep_image_search`，只计 token，`usage.server_tool_use.tool_image_search` 计数）。两种方式服务端工具均不按次计费；`deep-think` 的图片搜索由模型自决（`queries` 为空数组），不能强制。

## 图片相关异常

| 情况 | 处理 |
| --- | --- |
| 图片 400 / `Content Exists Risk` | 查询图无效、格式不支持或未过审核，**不重试**；换图或改问法 |
| 图片 503 / 413 | 503 图片预处理繁忙（已自动退避）；413 请求体超 48 MiB，换小图或 `--region` 裁剪 |
| 图片外链 410 / 404 | 临时链接 7 天过期或失效，重跑一次图片搜索获取新链接 |
