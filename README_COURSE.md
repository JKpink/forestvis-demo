# ForestVis 课程演示部署说明（第三方官方 Demo）

> 本仓库是课程汇报使用的**第三方官方演示部署**，不是本人自制的可视化系统，也不构成对原论文或原始代码的原创声明。系统代码、界面、论文与素材的版权归原作者；演示数据来源于 NEON，按 CC BY 4.0 发布。本仓库仅新增本说明文件 `README_COURSE.md`，上游代码与文件保持不变。

## 上游与论文

- 上游代码仓库：<https://github.com/BenPowley/ForestVis-Demo>
- 本仓库对应的上游 commit：`1843df15bb6a5a8d143c0bef3af45e526fb67a2e`（“Add README with features, demo link, data, paper and teaser image”）
- 上游 Live Demo：<https://benpowley.github.io/ForestVis-Demo/>
- 论文：**ForestVis: Visualization of 3D Forestry Point Clouds**，Benjamin Powley, Petra Horváth, Basam Dahy, Nivan Ferreira, Johan E. S. Fransson, Andreas Kerren, Claudio D. G. Linhares, and Amilcar Soares。IEEE VIS 2026 Full Paper；拟发表于 IEEE TVCG（论文 PDF 标注为 VGTC Special Issue Paper for TVCG）；部署时未见正式卷期/DOI。
- 上游 README 注明：部分代码在 AI 编程助手（OpenAI GPT、Anthropic Claude）协助下编写。

## 本课程部署

- 部署仓库（public）：<https://github.com/JKpink/forestvis-demo>
- 在线演示（GitHub Pages）：<https://jkpink.github.io/forestvis-demo/>
- GitHub Actions 页面：<https://github.com/JKpink/forestvis-demo/actions>
- 托管方式：沿用上游实际 workflow 文件 `.github/workflows/pages.yml`（不是 `deploy.yml`），未另建重复 workflow。push 到 `main` 或手动 `workflow_dispatch` 触发；`build` job 使用 `actions/upload-pages-artifact` 上传 `dist`，`deploy` job 使用 `actions/deploy-pages` 发布到 GitHub Pages（environment: `github-pages`）。
- 构建流程：`actions/checkout` 本仓库 → 从上游数据仓库 `BenPowley/ForestVis-demo-data` checkout 到 `demo-data` → `npm ci` → 把数据复制到 `public/data` → `npm run build`（Vite，`base: './'`，适配 `/<repo>/` 子路径）→ 上传并部署。
- 数据不提交在本仓库：上游 `.gitignore` 忽略 `/public/data`，构建时从数据仓库拉取。因此不要在本仓库寻找点云或 GeoTIFF；数据仓库的 README 说明了文件与处理流程。
- workflow 允许用仓库变量 `DATA_REPO` 覆盖数据仓库；若数据仓库为私有，需要 `DATA_REPO_TOKEN`。本部署使用默认的公开数据仓库 `BenPowley/ForestVis-demo-data`，未设置额外变量或 secret。

## 许可与署名

- **代码**：MIT License，见 `LICENSE.txt`（Copyright © 2026 Benjamin T. Powley, Petra Horváth, Claudio D. G. Linhares）。上游 README 中列出的其他作者为论文合著者。
- **派生演示数据**：CC BY 4.0（数据仓库 `BenPowley/ForestVis-demo-data` 的 README 声明）。署名：National Ecological Observatory Network (NEON), operated by Battelle and sponsored by the National Science Foundation。
- 保留上游 `THIRD_PARTY_LICENSES.txt`、`licenses/` 目录及其内容（未修改）；`public/THIRD_PARTY_LICENSES.txt` 也会随构建发布。

### 数据来源（NEON AOP，Lower Teakettle TEAK）

- 地点：Lower Teakettle (TEAK), Sierra Nevada, California；2023 年 7 月飞行。
- 范围与规模：以 TEAK 塔为中心的 300 × 300 m 区域（分 West / Centre / East 三个 100 m 宽区域），另含 3 × 3 km 的周边背景森林；主区域 1.96M 点、3456 棵树（由 SegmentAnyTree 分割）。
- 说明：界面上的 `Active points` 是 minimap 上当前可见的树质心计数（本数据为 3456 棵树），不是 3D 点云的点数（约 1.96M 点）。
- NEON 离散回波 LiDAR 点云：`DP1.30003.001`，RELEASE-2026，<https://doi.org/10.48443/5ts2-rc92>
- NEON 高分辨率正交相机影像镶嵌：`DP3.30010.001`，RELEASE-2026，<https://doi.org/10.48443/8vq2-s021>
- NEON 光谱仪正射地表双向反射率镶嵌：`DP3.30006.002`，provisional
- 注意：上游 README 的 teaser 截图是 Attsjö 数据的界面；本在线 demo 实际加载的是 NEON TEAK 数据，两者不是同一数据集。

## 已知限制与现场注意事项

- **首屏加载较慢**：数据量较大，课程部署实测首屏加载约 15–47 秒（headless SwiftShader 环境，受网络/缓存/设备影响）。现场演示前务必先打开并预热一次，让浏览器缓存生效，避免现场长时间等待。
- **颜色模式切换后的 Active points 状态 bug**：切换颜色模式（如 NDVI→Height/AvgGNDVI 或切回 NDVI）后可能出现 `Active points: 0/3456`；拨动一次 Filter 开关可恢复；现场演示保持默认 NDVI 着色。这是上游行为，本部署未修改业务代码。
- **OSM 底图依赖外部网络**：底图瓦片依赖 `tile.openstreetmap.org` 等外部域名；断网或受限网络下底图不可用。点云、GeoTIFF 等演示数据与站点同源（`./data/...`），不依赖该外部瓦片。
- **headless / 软件渲染慢**：无 GPU 的 headless Chrome 或软件 WebGL 环境渲染显著慢于正常桌面 GPU，相关耗时和截图只用于功能 QA，不代表有 GPU 的现场演示性能。
- **本地预览需要 HTTP Range 支持**：COPC 点云通过 HTTP Range 分块读取，本地静态服务器必须支持 `Accept-Ranges: bytes` 与 `206 Partial Content`。`python -m http.server` 不支持 Range，直接使用会导致点云加载异常；请使用上游 `npm run dev`（Vite dev server 已设置 `Accept-Ranges: bytes`）、`npm run preview`、GitHub Pages，或支持 Range 的静态服务器。
- 公开在线版本依赖 GitHub Pages、GitHub Actions 与上游数据仓库的可用性；若上游数据仓库变更或归档，重新构建可能受影响。

## 本仓库的改动范围

- 仅新增 `README_COURSE.md`（本文件）；其余文件与上游 commit `1843df15bb6a5a8d143c0bef3af45e526fb67a2e` 一致。未改动业务代码，未修改上游 workflow 内容，未移除任何许可证文件。
- 在 Actions 页面可手动运行 “Deploy demo to GitHub Pages”（`workflow_dispatch`）触发重建。
