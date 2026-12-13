# Joyally Image 维护约定

- 本仓库是 `joyally-image` 的独立维护源。`SKILL.md`、`references/`、`scripts/`、`runtime/` 和 `tests/` 属于技能本体；`website/` 是公开介绍站。
- 只发布可公开、可验证的图像能力与示例。不得提交凭证、私人素材、生成缓存、`.venv` 或 `.vercel`。
- 结构化技术图、架构图、数据图和交互图由 `joyally-charts` 维护；本技能只提供图示所需的无文字栅格素材。站点与文档须保持这条边界一致。
- 修改文本使用 `apply_patch`。改动技能路由或脚本后运行受影响的现有测试；改动站点后检查构建、桌面和窄屏页面。
- 提交作者使用 `杨俊宁 <luozhu2021@gmail.com>`。源码、测试、提交、推送、部署、域名和网页可访问性分别核验。
