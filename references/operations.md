# 命令一览、脚本细节与产物位置

## 命令一览

```bash
bash scripts/deepseek-search.sh search "<关键词>" [选项]      # 只拿摘要（--type text_to_image 可以文搜图）
bash scripts/deepseek-search.sh search ["<辅助词>"] --type image_to_image --image-url/--image-file ...  # 以图搜图
bash scripts/deepseek-search.sh fetch "<URL>" [<URL>…] [选项]  # 抓正文
bash scripts/deepseek-deep-think.sh "<问题>" [选项]            # 深度思考搜索（方案 A；可加 --image-*）
bash scripts/deepseek-peak.sh [选项]                          # 当前是高峰还是空闲（读系统时间）
# 等价写法：bash scripts/deepseek-search.sh deep-think "<问题>" / bash scripts/deepseek-search.sh peak
```

完整参数：加 `--help`（不调用 API、不花钱）。`--dry-run` 打印将要发送的请求体，同样免费。
两个入口的 `--help` 各自独立：`deepseek-search.sh --help` 只讲 search/fetch，`deepseek-deep-think.sh --help` 含四层路由提示（deep-think 参数细节以 `references/deep-think.md` 为准）。

## search：粗搜摘要（默认不取正文）

```bash
bash scripts/deepseek-search.sh search "<关键词>" \
  --ori-question "<用户原问题>" --count 8 --min-score 1.5 --sort authority
```

- **关键词化**：把长问题压成 2~6 个检索词（query ≤128 字符）。
- 站点/时效/精确匹配：`--site`、`--exclude-site`、`--phrase`、`--exclude-phrase`、`--exclude`、`--lang zh,en`、`--after`、`--before`（也可直接写 `site:`/`lang:`/`after:` 语法）。
- 脚本内置后处理：URL 归一化去重 → `rerank_score < 1.5` 过滤 → 权威优先重排；全被过滤时自动回退并告警。
- 上下文紧张用总预算：`--budget 4000`（摘要合计封顶，被压的条目保留标题/URL/元信息并标注）。
- 读结果：`[1] 标题 (站点 · 日期 · 分数 · authN)` + URL + 摘要。`score ≥ 1.5` 优质，`authN ≥ 3` 极权威。
- **Summary 已写明答案 → 直接回答，不要 fetch。**

## fetch：按需精读（一次抓多个）

```bash
bash scripts/deepseek-search.sh fetch "<URL1>" "<URL2>" --max-chars 8000 --keywords "<词1,词2>"
```

- 一轮最多 3 个 URL（默认硬拦）；只抓最可能含细节的链接。
- `--max-chars` 单篇上限（默认 10000），超长追加 `[…已截断…]`；`--keywords` 只摘录命中段落（含前后各 1 段）；`--total-max-chars` 给多篇设总预算。
- 缓存：`<skill>/.cache/fetch/`（key=url，默认 1 天），命中不发请求、不计费；`--cache-ttl 0` 永不过期。
- 多 URL 时单篇失败不中断（stderr 提示，末尾 exit 3）；要失败即停用 `--fail-fast`。

## 产物位置

运行期文件**只写本 skill 目录内部**：`.cache/fetch/`（缓存）、`.cache/deep-think/`（`history.json`、`deep-think.log.jsonl`、`raw/`）。目录不可写直接报错，不回退 `$TMPDIR`。清理：`rm -rf .cache/`。`deepseek-peak.sh` 不写文件、不联网。

## 需要原始细节时

- 联网工具（服务端搜索/图片搜索/深度思考搜索）：https://api-docs.deepseek.com/zh-cn/guides/web_tools
- 网页搜索与图片搜索（以文搜图/以图搜图）：https://api-docs.deepseek.com/zh-cn/guides/search#image-search
- Search API Schema：https://api-docs.deepseek.com/zh-cn/api/search.md
