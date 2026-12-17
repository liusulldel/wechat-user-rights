# 腾讯就微信工具向 GitHub 发出的 37 份移除通知

**检索于 2026 年 12 月 17 日**　｜　[返回公开调研](brief.md)　｜　[GitHub 公告库快照](https://github.com/github/dmca/tree/886a115021353c08595b160bebd06864102db442/2026)

这份清单可以回答哪些工具被点名，何时出现通知，以及 GitHub 在哪些通知中说明处理了整个仓库网络。建议逐项记录开发者失去的功能、被要求改动的部分、申辩后的处理和实际工时。

## 数量怎样算

- 从 GitHub 的 [Git 目录树](https://api.github.com/repos/github/dmca/git/trees/734a79cd4e0e2e3b3f451eeb468ad92015605fbc?recursive=1) 取 2026 年的 Markdown 文件。目录树没有截断，所见最晚文件名日期为 12 月 16 日。文件名含 wechat、weixin 或 tencent 的有 41 份，逐份检查正文，保留同时提到 WeChat、Tencent 和 1201 的 37 份。文件名没有这些词的通知可能漏检。
- 文件名日期用作索引。表内链接指向逐份核对过正文的固定版本。1 月 8 日一份通知包含多行清单，其他通知各列出一个可见目标。表中不恢复被隐去的信息。
- 只在 GitHub 自己的说明中提取整网规模，包含根仓库及其分叉。9 份标明数字，按通知相加为 **4,195 + 802 + 2,352 + 1,464 + 501 + 104 + 643 + 127 + 222 = 10,410**。其余 28 份没有这一口径的数字，留空。未把附件中的星标数、分叉数或清单行数加入。
- 不同网络之间未去重，无法据此计算独立项目、开发者、永久停用或最终认定侵权的数量。1 月的数字对应 GitHub 对该通知的说明，不能分配给每个列名项目。
- [GitHub 的处理规则](https://docs.github.com/en/site-policy/content-removal-policies/dmca-takedown-policy)允许开发者回应。[公开档案说明](https://github.com/github/dmca#readme)也说明 GitHub 不为投诉内容背书。应另查每个项目最终的处置状态。

## 通知原文

| 文件日期 | 被点名的仓库或清单 | GitHub 明示的网络规模 | 通知文件 |
|---|---|---:|---|
| 2026-01-08 | 附表 31 行（含 2 行隐去名称） | 4,195 | [2026-01-08-tencent.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/01/2026-01-08-tencent.md) |
| 2026-06-29 | `ycccccccy/wx_key` | 802 | [2026-06-29-wechat.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/06/2026-06-29-wechat.md) |
| 2026-07-07 | `hicccc77/WeFlow` | — | [2026-07-07-wechat.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/07/2026-07-07-wechat.md) |
| 2026-07-13 | `ylytdeng/wechat-decrypt` | 2,352 | [2026-07-13-wechat-3.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/07/2026-07-13-wechat-3.md) |
| 2026-07-13 | `jackwener/wx-cli` | 1,464 | [2026-07-13-wechat.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/07/2026-07-13-wechat.md) |
| 2026-07-13 | `Thearas/wechat-db-decrypt-macos` | 501 | [2026-07-13-wechat-2.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/07/2026-07-13-wechat-2.md) |
| 2026-07-13 | `afumu/wetrace` | 104 | [2026-07-13-wechat-4.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/07/2026-07-13-wechat-4.md) |
| 2026-07-27 | `teest114514/chatlog_alpha` | 643 | [2026-07-27-wechat.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/07/2026-07-27-wechat.md) |
| 2026-07-27 | `RC16348/chatflow` | — | [2026-07-27-wechat-2.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/07/2026-07-27-wechat-2.md) |
| 2026-07-27 | `chang-xinhai/WxEcho` | — | [2026-07-27-wechat-3.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/07/2026-07-27-wechat-3.md) |
| 2026-07-27 | `0xd219b/wechat-cli` | — | [2026-07-27-wechat-4.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/07/2026-07-27-wechat-4.md) |
| 2026-07-27 | `sai595870682/wechat_db_tool` | — | [2026-07-27-wechat-5.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/07/2026-07-27-wechat-5.md) |
| 2026-07-27 | `TE0dollary/chatlog-bot` | — | [2026-07-27-wechat-6.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/07/2026-07-27-wechat-6.md) |
| 2026-07-27 | `caigee-cmd/wechat-insight` | — | [2026-07-27-wechat-7.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/07/2026-07-27-wechat-7.md) |
| 2026-08-04 | `cliffyan28/wechat-digest` | — | [2026-08-04-wechat-2.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/08/2026-08-04-wechat-2.md) |
| 2026-08-04 | `r266-tech/wechat-cli` | — | [2026-08-04-wechat.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/08/2026-08-04-wechat.md) |
| 2026-08-13 | `fclwtt/wechat-cli` | 127 | [2026-08-13-wechat.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/08/2026-08-13-wechat.md) |
| 2026-08-13 | `lawchito0813-sketch/wechat-export-macos-x86` | — | [2026-08-13-wechat-2.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/08/2026-08-13-wechat-2.md) |
| 2026-08-13 | `WechatRagAgent/chatlog-new` | — | [2026-08-13-wechat-3.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/08/2026-08-13-wechat-3.md) |
| 2026-08-13 | `kknd0/wechat-decrypt-mac` | — | [2026-08-13-wechat-4.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/08/2026-08-13-wechat-4.md) |
| 2026-08-24 | `yaya2375/chat-extractor` | — | [2026-08-24-wechat-2.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/08/2026-08-24-wechat-2.md) |
| 2026-08-24 | `icodebase-cn/wxdump` | — | [2026-08-24-wechat-3.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/08/2026-08-24-wechat-3.md) |
| 2026-08-24 | `cocohahaha/wechat-decrypt-macos` | — | [2026-08-24-wechat-4.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/08/2026-08-24-wechat-4.md) |
| 2026-08-24 | `luoxuewuhen123/wechat_export` | — | [2026-08-24-wechat-5.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/08/2026-08-24-wechat-5.md) |
| 2026-08-24 | `pingguoge001-coder/chatlog` | — | [2026-08-24-wechat-6.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/08/2026-08-24-wechat-6.md) |
| 2026-08-24 | `ZZZZZkrrrrrr/PyWxDump-master` | — | [2026-08-24-wechat-7.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/08/2026-08-24-wechat-7.md) |
| 2026-08-24 | `admintor889/wechat-decode` | — | [2026-08-24-wechat-8.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/08/2026-08-24-wechat-8.md) |
| 2026-08-24 | `junuo-S/WeChatMsgDump` | — | [2026-08-24-wechat-9.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/08/2026-08-24-wechat-9.md) |
| 2026-08-24 | `zhaosj0315/WcbackMac` | — | [2026-08-24-wechat.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/08/2026-08-24-wechat.md) |
| 2026-09-11 | `yxzlwz/wechat-db-decrypt-macos` | — | [2026-09-11-wechat-2.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/09/2026-09-11-wechat-2.md) |
| 2026-09-11 | `indigocloudx/wechat-db-decrypt-macos` | — | [2026-09-11-wechat-3.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/09/2026-09-11-wechat-3.md) |
| 2026-09-11 | `tian1144/weixinbeifen` | — | [2026-09-11-wechat-4.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/09/2026-09-11-wechat-4.md) |
| 2026-09-11 | `ddgsdde/wechat-chat-exporter` | — | [2026-09-11-wechat-5.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/09/2026-09-11-wechat-5.md) |
| 2026-09-11 | `JordanQD/WeChat-DB-Decrypt-macOS` | — | [2026-09-11-wechat-6.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/09/2026-09-11-wechat-6.md) |
| 2026-09-11 | `yhLang/wechat-exporter` | — | [2026-09-11-wechat.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/09/2026-09-11-wechat.md) |
| 2026-09-25 | `bjdr69/docker-wxcli` | — | [2026-09-25-wechat.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/09/2026-09-25-wechat.md) |
| 2026-10-13 | `sunhanaix/pc_wechat_exp` | 222 | [2026-10-13-wechat.md](https://github.com/github/dmca/blob/886a115021353c08595b160bebd06864102db442/2026/10/2026-10-13-wechat.md) |
