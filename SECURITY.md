# 官方发布与防伪说明

## 唯一官方渠道

| 项目 | 内容 |
|---|---|
| 原作者 / 笔名 | Caigou |
| GitHub 官方账号 | NarakuEric |
| 官方仓库 | https://github.com/NarakuEric/EVE-NG-Lab-Exam |
| 作者主页 | https://www.emulatedlab.com/forum.php |
| 联系 QQ | 1603642770 |
| 许可协议 | CC BY-NC-SA 4.0（见 LICENSE）· 禁止商用 |

安装包（Setup / 便携 exe）与 Web 版 zip **只从上述仓库的 Releases 页面发布**。任何网盘、镜像站、QQ 群文件或第三方仓库提供的同名程序，请按下面的方法核验。

## 如何识别官方发布版

1. **应用内「关于」面板**（顶栏「关于」）：显示原作者、官方仓库、主页、QQ 与版本信息；角色入口页脚与 Web 启动器同样带署名。
2. **EXE 文件属性**：在 Windows 中右键安装包 → 属性 → 详细信息，`CompanyName` 与 `LegalCopyright` 含 `Caigou`，`LegalTrademarks` 含作者主页；安装目录携带 `LICENSE` / `NOTICE`。
3. **官方更新源编译期固化**：应用只认 `NarakuEric/EVE-NG-Lab-Exam`，第三方 fork 改配置也无法伪装成官方源（更新中心会显示当前源）。
4. **更新清单 Ed25519 签名**：`latest.json` 由原作者私钥签名，公钥 `signing/public-key.json` 内置于应用；验签不通过的清单只给手动下载，**不会自动安装**。私钥不随源码分发。

## 发现冒名或篡改

请通过官方论坛 https://www.emulatedlab.com/forum.php 或 QQ 1603642770 联系原作者，并附上来源链接与截图。非官方 fork 只要保留署名与 CC BY-NC-SA 4.0 许可声明、以相同许可共享、不冒称官方版本且不作商业用途，属于许可范围内的正常使用。

## 报告安全问题

本项目为单机考试工具、默认不做鉴权，请勿暴露到公网。发现漏洞请通过上述联系方式私下反馈，避免公开利用细节。
