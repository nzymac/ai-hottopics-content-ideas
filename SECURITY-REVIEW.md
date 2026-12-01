# 安全审查报告（SECURITY-REVIEW）

**审查对象**：`ai-hottopics-content-ideas` ← [blue68/ai-hottopics](https://github.com/blue68/ai-hottopics) @ `1b03016539833486237e632fb7508a5384f233c6`
**审查日期**：2026-12-01
**审查结论**：🟢 低风险 / 🟡 需自备 API Key

## 审查范围

34 个文件：React+Vite 前端、Node 服务端、CI 工作流、Dockerfile、文档。

## 扫描方式

1. 全量文本模式匹配：硬编码密钥（AWS/GitHub/Slack/Google/Stripe/Telegram/OpenAI/私钥块/URL 内嵌凭据等 11 类规则）
2. 危险行为模式：`curl|bash`、`wget|sh`、`base64 -d|sh`、`eval/exec`、`os.system`、`shell=True`、`pyautogui`、证书校验关闭、反弹 shell、crontab/systemd 持久化、启动文件篡改
3. 外联域名提取与分类（数据外传端点、追踪广告、可疑 TLD、挖矿、CDN 分发）
4. 安装钩子核查：npm `pre/postinstall`、`setup.py` 自定义命令、Dockerfile 远程脚本、GitHub Actions 权限与 secrets 使用
5. 依赖清单核查：`requirements.txt` / `package.json` / `setup.py`
6. 人工复核命中的每个高危项（区分真实风险与模式误报）

## 发现

- 出网请求仅指向公开/官方接口：X API、GitHub Search API、Wikipedia、arXiv、Hacker News、News API、RSSHub、Glassnode、CoinMarketCap、Cloudflare AI Gateway、Telegram Bot、飞书 Webhook —— 无隐藏遥测、无第三方数据回传。
- 服务端默认只监听 `127.0.0.1`，内置 `ADMIN_TOKEN` 鉴权、请求体上限（1MB）与变更限流（默认 30 次/分钟），安全默认值设置正确。
- `package.json` 无 preinstall/postinstall 等安装钩子；CI 工作流仅做 `npm ci / check / test / build`，无 `contents: write`、无 secrets 使用。
- Telegram / 飞书推送默认关闭，需自行填 Bot Token 与 Webhook；X、Glassnode、CoinMarketCap 需自备 Key。

## 移植时已执行的动作

- MIT LICENSE 原样保留；未改动功能代码。
- `.env.example` 只含空值占位，无真实凭据。

## 使用建议与残留风险

- 对外暴露时务必设置 `REQUIRE_AUTH=true` 与强 `ADMIN_TOKEN`，并在反向代理层加认证。
- Bot Token / API Key 只写进 `.env`，用 `chmod 600` 保护，不要提交仓库。

---
*本报告由自动化扫描 + 人工复核生成；扫描脚本与原始结果留存于本地迁移工作目录。*
