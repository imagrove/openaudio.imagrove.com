# openaudio.imagrove.com

Imagrove OpenAudio 官网门户（landing page）+ 文档入口。

- `index.html`：自包含静态落地页
- `vercel.json`：把 `/docs` 反代到文档站 `openaudio-docs.vercel.app`

## 部署

托管在 **Vercel**（团队 `imagroves-projects`），自定义域名 `openaudio.imagrove.com`。
主路径 **Vercel 原生 Git 集成**（2026-12-15 切换完成）：推 `main` → Vercel 云端构建上线。隧道 workflow（`.github/workflows/deploy.yml`）已改为手动触发备用。部署机制与切换/回退统一见工作区根目录 `../独立站技术架构.md` §2.3。

## 内容

文案来源：项目工作区 `03-01_网站文案.md`。
