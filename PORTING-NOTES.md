# 移植说明（PORTING-NOTES）

**移植日期**：2026-12-01
**上游**：[blue68/ai-hottopics](https://github.com/blue68/ai-hottopics) @ `1b03016539833486237e632fb7508a5384f233c6`

## 改动清单

- MIT LICENSE 原样保留；未改动功能代码。
- `.env.example` 只含空值占位，无真实凭据。

## 与需求文档的对应关系

本仓库对应《GitHub 仓库工具说明文档》中的第 6 项。

## 使用前必读

- 对外暴露时务必设置 `REQUIRE_AUTH=true` 与强 `ADMIN_TOKEN`，并在反向代理层加认证。
- Bot Token / API Key 只写进 `.env`，用 `chmod 600` 保护，不要提交仓库。

---

完整审查结论见 [`SECURITY-REVIEW.md`](SECURITY-REVIEW.md)。
