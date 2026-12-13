# Joyally Image 独立仓库与子站交付记录

## 目标与取舍

- 目标：盘点常见架构图与用途，核对 Joyally Image 的真实能力，发布一篇可公开阅读的介绍文章，并用独立 GitHub 仓库、Vercel 项目和 `image.youngjunning.com` 承接。
- 来源：从 `youngjunning/joyally-skills` 中的已提交 `skills/design/joyally-image` 历史拆分，保留可追溯提交；再将当时已核对的 Image 文档改动选择性纳入。未复制未完成的结构化图运行时代码。
- 边界：架构图中的节点、关系、标签、运行时与验收由 Joyally Charts 负责；Joyally Image 提供无字栅格素材、配套插画与图像处理。旧仓库和本机已安装副本没有在本次迁移中删除或替换，以保护旧仓库并行未提交工作。

## 本次结果（2026-12-13）

- GitHub：`youngjunning/joyally-image`，公开，`main`。首个独立交付提交 `85f7bec`；环境文件忽略规则提交 `00187d0`。
- 网站：独立 Vercel 项目 `joyally-image`，GitHub 连接已生效。生产部署 `dpl_B52X9BqLCtxhkuTWDFwquzPbcXaW` 为 Ready。
- 域名：阿里云 DNS 中 `image` CNAME 指向 Vercel 为本项目给出的目标；Vercel 验证为 `configured-correctly`。域名首页和 `/architecture.html` 在 HTTPS 下返回 200。
- 内容：网站首页介绍图像资产流程；`/architecture.html` 按 C4 与 arc42 的视角解释图种，并写清 Joyally Image 与 Joyally Charts 的交接。

## 验证、评审与缺口

- 现有 Python 测试 29 项、Blender 工具测试 6 项、漫画文字框测试 4 项通过。安装工具只读列出新仓库中的 1 个 `joyally-image` Skill；没有修改用户全局安装。
- 本地桌面、390px 手机首页与文章在浏览器检查；发现文章表格撑宽页面后修复，复测文档宽度为 390px、表格在自身容器滚动。线上首页与文章的浏览器导航通过，生产 HTML/CSS 与仓库文件的 SHA-256 一致。
- 独立评审先发现找图能力缺少 Skill 入口，已补齐作用域、路由和许可检查交接并复测；复查指出新仓库在发布前为 404，创建公开仓库后已回读为 PUBLIC，并验证安装工具可发现 Skill。
- 仍需在旧仓库并行改动收敛后，决定旧副本的退役方式并更新旧目录、目录索引和外部链接。此项不影响新仓库与子站当前可用性。
