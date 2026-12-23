# EVE-NG Lab Exam

基于 EVE-NG Pro API 的网络实验考试工作台（单机 Web 版为主，另提供 Electron 桌面版）。免费公开源码，CC BY-NC-SA 4.0 许可，**禁止商用**。

> **原作者：Caigou** · QQ 1603642770 · 官方论坛 [EmulatedLab官方论坛](https://www.emulatedlab.com/forum.php)
> 唯一官方仓库：https://github.com/nailuowu/EVE-NG-Lab-Exam
> 第三方 fork 请保留署名与许可声明，不得声称为官方发布版。详见 [SECURITY.md](SECURITY.md) 与 [NOTICE](NOTICE)。

## 下载与运行

从本仓库 **Releases** 页面下载：

- `EVE-NG Lab Exam Setup <版本>.exe`：Windows 安装版（NSIS，欢迎页会检测已装版本并提示升级）
- `EVE-NG Lab Exam <版本>.exe`：便携版
- `EVE-NG-Lab-Exam-Web-<构建号>.zip`：单机 Web 版，解压后双击 `start-web.bat`，浏览器打开 `http://127.0.0.1:37888`

Web 版自带精简生产依赖与 EVE-NG 官方图标，无需安装 Node 或 `npm install`；数据保存在解压目录 `data/`，与桌面版完全分离。

## 功能

- **管理员端**：EVE 连接与 Lab/节点检测、开机/关机/Wipe、站点与设备分组、物理/逻辑拓扑图（UNL 生成物理拓扑 + 热点绑定）、题库与组卷（10 种题型、可设分值，含真连线与拖拽穿梭）、考试历史与选择性配置比对。
- **考试端**：选择 Lab 与启动配置集后进入考试；物理拓扑主页 + 考试内容 / 设备控制台 / 拓扑图独立窗口（支持缩放与平移）；Telnet / VNC / RDP 多标签控制台。
- **判卷与归档**：答题保存、配置采集、自动判卷（含设备操作题按配置比对折算得分）、考试历史冻结快照、PDF 报告与 ZIP 导出，按 `examKey` 隔离不同考试数据。

> 完整操作说明见 [使用手册 Markdown 版](EVE-NG-Lab-Exam-使用手册-v3.0.1.md) 与 [使用手册 PDF 版](EVE-NG-Lab-Exam-使用手册-v3.0.1.pdf)（25 页、含 13 张配图，可直接分发）；手册版本跟随项目版本，配图在 `docs/images/`。

## 界面语言

顶栏语言下拉可切换简体中文与英文界面，选择保存在本机并同步到所有独立窗口。中文源码为唯一真值，英文文案集中在 `src/renderer/src/lib/i18n-dict.ts`，由 `I18nHost` 在 DOM 层翻译；考试数据（题库、题干、Lab 名称等）不参与翻译。

**界面规范**：所有控件（下拉、确认弹窗、提示、独立窗口）均为项目内自绘组件，不使用 Windows 原生或 HTML 原生外观；`npm run typecheck` 中的 `scripts/check-ui-style.mjs` 会强制检查，新功能违反规范即构建失败。

## 自动更新

顶栏构建号徽标是「更新中心」入口，启动静默检查一次，有新版显示「有更新」。桌面版可自动升级，Web 版给出下载入口与替换说明。

- 在线源：本仓库最新 Release 的 `latest.json` 资产（以及可选的仓库分支清单 `updates/latest.json`）
- 不提供离线更新渠道：本平台是模拟考试平台，不存在内网考场升级场景
- 清单由原作者 Ed25519 私钥签名，公钥见 `signing/public-key.json`；验签不通过只给手动下载，绝不自动安装
- 双击新版 Setup 时，欢迎页明确显示「已安装版本 → 本次版本」

发布新版本（维护者；需 fine-grained PAT，权限 `Contents: Read and write`）：

```bash
npm run release          # 递增版本、构建双端、生成并签名清单
npm run publish:token    # 推仓库文件 + 建草稿 Release + 上传资产 + 发布
```

仓库启用 **Immutable Releases**（发布后资产不可篡改），发布脚本会先建草稿、传齐资产再发布；token 存于项目外 `~/eve-lab-exam-signing/github-token.txt`，不进仓库。

## 从源码构建

Node 22：

```bash
npm install
npm run build:web      # 前端 + Fastify 服务
npm run start:web
# 或 npm run release 一次产出桌面版与 Web 版
```

## 许可与署名

CC BY-NC-SA 4.0，Copyright (c) 2026 Caigou。仅限非商业性使用：允许为学习、教学、研究等目的复制、修改与分发，但**必须保留版权声明、NOTICE 与许可文本**，注明改动，并以相同许可共享派生作品；任何商业用途均须另行取得原作者书面许可。v3.0.0 之前已发布版本沿用其发布时的 MIT 许可。完整工程说明见项目源码内 README。
