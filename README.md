# iOS 签名与安装排查指南（ios-signing-guide）

本仓库整理 iOS 应用内测分发、IPA 安装与证书签名过程中的常见问题排查步骤与机制说明，涵盖“无法验证 App”、超级签与企业签对比、iOS 开发者模式开启、签名应用闪退定位、IPA 安装方式对比、p12 证书结构与失效排查等内容，持续更新。

## 在线免费检测工具

如果你需要直接检查设备 UDID、校验 IPA 文件与描述文件信息，或排查描述文件信任与安装配置，可以使用由 [向阳苹果签名](https://signikun.net/) 提供的免费在线工具箱：

- 免费工具箱入口：https://signikun.net/#tools
- 官网首页与更多教程：https://signikun.net/

## 排查文档目录

| 编号 | 主题 | 文档链接 |
| --- | --- | --- |
| 01 | iOS 提示“无法验证 App”？先分清 5 种提示，再按步骤排查 | [docs/01-ios-unable-to-verify-app.md](docs/01-ios-unable-to-verify-app.md) |
| 02 | 超级签和企业签有什么区别？从证书、设备限制到稳定性的一次梳理 | [docs/02-super-sign-vs-enterprise-sign.md](docs/02-super-sign-vs-enterprise-sign.md) |
| 03 | iOS 开发者模式怎么打开？开启步骤、设置里找不到入口的原因 | [docs/03-ios-developer-mode-guide.md](docs/03-ios-developer-mode-guide.md) |
| 04 | iOS 签名应用打开就闪退？先别急着卸载，按这 4 步定位原因并保住本地数据 | [docs/04-ios-signed-app-crash-troubleshooting.md](docs/04-ios-signed-app-crash-troubleshooting.md) |
| 05 | iPhone 怎么安装 IPA 文件？4 种主流签名安装方式对比与实操避坑指南 | [docs/05-iphone-install-ipa-signing-guide.md](docs/05-iphone-install-ipa-signing-guide.md) |
| 06 | iOS 签名里的 p12 证书到底是什么？从 PKCS#12 结构、导出导入到失效排查实操 | [docs/06-ios-p12-certificate-guide.md](docs/06-ios-p12-certificate-guide.md) |
| 07 | iOS 应用免上架分发怎么选？超级签、企业签、MDM 与 TestFlight 工程选型实战 | [docs/07-ios-signing-selection-guide.md](docs/07-ios-signing-selection-guide.md) |
| 08 | iOS 企业证书签名（企业签）技术拆解：从 In-House 证书机制、安装信任到掉签排查 | [docs/08-ios-enterprise-signing-guide.md](docs/08-ios-enterprise-signing-guide.md) |
| 09 | iOS 独享企业签与共享企业签工程拆解：证书隔离机制、连带掉签排查与真伪核验清单 | [docs/09-exclusive-vs-shared-enterprise-signing.md](docs/09-exclusive-vs-shared-enterprise-signing.md) |
| 10 | 免费苹果签名靠谱吗？拆解个人自签7天限制、共享企业签掉签风险与超级签免费试用一个月 | [docs/10-free-ios-signing-guide.md](docs/10-free-ios-signing-guide.md) |
| 11 | iOS 超级签服务商技术评估手册：从 Ad-Hoc 描述文件机制、计费口径到真机试测清单 | [docs/11-ios-super-sign-provider-evaluation.md](docs/11-ios-super-sign-provider-evaluation.md) |
| 12 | iOS TestFlight（TF上架）工程实操与分发选型：从构建打包、Beta 审核避坑到超级签/免费签名对比 | [docs/12-ios-testflight-tf-distribution-guide.md](docs/12-ios-testflight-tf-distribution-guide.md) |
| 13 | iOS 超级签用 USDT 结算的工程化对账实践：TRC20/ERC20 网络选择、转账前核对与团队记账模板 | [docs/13-ios-super-sign-usdt-settlement-reconciliation.md](docs/13-ios-super-sign-usdt-settlement-reconciliation.md) |
| 14 | 从签名机制看 iOS 免费签名与超级签的边界：为什么公开免费企业签很难预测可用时长？ | [docs/14-free-ios-signing-vs-super-sign.md](docs/14-free-ios-signing-vs-super-sign.md) |
| 15 | iOS 签名掉签怎么降到最低？从证书隔离、IPA 体检到主备切换的 4 步工程架构 | [docs/15-ios-stable-signing-architecture.md](docs/15-ios-stable-signing-architecture.md) |

## 说明

- 本文档以客观技术排查与操作指南为主，便于开发者与测试人员快速定位 iOS 签名和安装异常。
- 后续每日新增的排查文章会同步归档到 `docs/` 目录并更新本索引。
