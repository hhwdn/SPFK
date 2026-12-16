# 万能视频复刻工作台

作者：hhwdn

**新手先看：[一键部署](QUICKSTART.md) · [复制指令给 Muse](MUSE_PROMPT.md) · [新手教程](docs/TUTORIAL.md)**

参考视频一比一复刻的 8 步流水线管理、逐镜表生成与交付质检。

## 功能
- 8 步流水线：原片拆解 → 选人物 → 首帧锚图 → 定妆验收 → 出视频 → 逐镜验收 → 配 BGM → 保存成片
- shots.json 逐镜模板生成器（景别/运镜/动作/表情/卡点/验收分）
- 复刻提示词拼装：只固定人物身份与标志性配饰，其余照原片
- 剪最后 3 秒的 ffmpeg 命令生成
- 交付前质检清单

## 安装与部署

零依赖，两种跑法任选：

```bash
# 方式一：直接打开
open index.html        # 或双击 index.html

# 方式二：本地服务器（需要 Node.js）
npm start              # 然后访问 http://localhost:8080
# 或指定端口：node server.js 3000
```

部署到任意静态托管（GitHub Pages / Vercel / Netlify / 自己的服务器）：
把本目录文件全部上传即可，无构建步骤。

## 数据与隐私

- 所有数据只存在你自己浏览器的 `localStorage`，不上传任何服务器。
- 支持 JSON 导出/导入备份。
- 仓库内不含任何个人数据、账号或密钥；示例条目均为虚构示例。

## 目录结构

```
index.html    # 应用本体（HTML+CSS+JS 单文件）
server.js     # 零依赖静态服务器（可选）
package.json
LICENSE       # MIT
```

## 完整文档
- [功能全说明](docs/FEATURES.md)：数据模型、流水线、安全边界
- [部署到 Muse](docs/MUSE_DEPLOY.md)：把仓库给自己的 Muse 重建完整工作台的步骤与可复制指令
- [自动化实现说明](docs/AUTOMATION.md)：自动采集/派单/生成等平台能力的实现规格与提示词模板
- [config.example.json](config.example.json) / [.env.example](.env.example)：配置模板（真实账号密钥永不入库）

## License

MIT，见 [LICENSE](LICENSE)。
