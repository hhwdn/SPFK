# 一键部署（新手选一条）

## 路径 A：部署到 Muse（功能最全，推荐）
1. 准备定妆参考图：单张正面为主、45 度为辅，只留脸（不要整张多视图拼图）。
2. 打开 [MUSE_PROMPT.md](MUSE_PROMPT.md) 复制整段指令，连同定妆图发给你的 Muse。
3. 建好后上传一条短参考视频试跑全流程。

## 路径 B：本地打开
下载 ZIP 双击 `index.html`：做项目管理、逐镜表、提示词拼装，粘到任意生图生视频工具。

## 路径 C：静态托管
GitHub Pages（Settings → Pages → main）或 Vercel/Netlify Import 直接 Deploy。静态版不生成图片视频，全功能走路径 A。

## 第一次使用检查
- [ ] 新建项目、生成 shots.json 逐镜表
- [ ] 拼装一条复刻提示词
- [ ] 生成剪最后 3 秒 ffmpeg 命令
