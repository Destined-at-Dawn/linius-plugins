# Linius 第三方插件目录

这里只索引插件元数据，不存放插件安装包。源码和 Release 资产都在作者自己的 GitHub 仓库里，Linius 直接从作者的 GitHub Release 下载，不经过 Linius 的服务器。Linius 全程免费；本目录收录的第三方开源技能均免费使用。

Linius 是一款 Windows 软件，下载和说明在 [Destined-at-Dawn/linius](https://github.com/Destined-at-Dawn/linius)。

## 目前收什么

只收**技能（skill）**：一个 `SKILL.md` 及配套参考资料。Linius 会将其交给 AI 阅读，不会自动执行插件包里的脚本。

## 3 步自动上架（无需提交 PR）

本目录采用基于 GitHub Topic 的自动扫描模式（Schema 2：`topic-auto`）。作者无需 Fork 本仓库，也无需提交 PR，只要在自己的公开 GitHub 仓库完成以下 3 步，目录将在约 30 分钟内自动发现并收录：

### 第 1 步：准备 `SKILL.md` 与开源许可证

1. 准备一个**公开、未归档、非 Fork** 的 GitHub 仓库，并在仓库根目录放置开源许可证文件（如 `LICENSE`；也可在 `SKILL.md` 顶部补充 `license` 字段）。
2. 在插件包内放置恰好 1 个 `SKILL.md`（UTF-8 编码，不超过 512 KB），文件开头用 `---` 写明 YAML frontmatter：

```markdown
---
name: my-skill
title: 我的技能
description: 一两句话说明它能做什么；如果会联网，请在这里写明。
author: your-name
license: MIT
min_linius: 0.8.0
needs: []
---

在这里写技能说明与使用步骤。
```

字段要求：
- `name`（必填）：插件唯一 ID，只允许小写字母、数字和连字符（`^[a-z0-9][a-z0-9-]{1,62}$`），且不能与 Linius 内置功能保留 ID 重名。
- `description`（必填）：1 到 300 字符的简短说明。
- `title`（可选）：显示名称（1 到 60 字符），省略时默认使用 `name`。
- `author`（可选）：作者名（1 到 80 字符），省略时默认使用 GitHub 仓库所有者账号名。
- `license`（可选）：SPDX 许可证标识（1 到 64 字符）。若 GitHub 已自动识别仓库许可证（非 `NOASSERTION`），将优先使用仓库识别结果；两者都缺失时不会收录。
- `min_linius`（可选）：最低 Linius 版本，默认 `0.8.0`。
- `needs`（可选）：使用前需要准备的条件列表，最多 8 项，每项不超过 60 字符，默认 `[]`。

### 第 2 步：发布带 ZIP 的正式 Release

将技能文件打包为 `.zip`（大小不超过 32 MB，文件名仅含字母、数字、`.`、`_`、`+`、`-` 且以 `.zip` 结尾），在仓库发布一个正式 Release（非 Draft、非 Prerelease）：

- Tag 去掉前导 `v` 或 `V` 后需为 2 到 4 段数字，例如 `v1.0.0` 或 `1.2.3`。
- 若同一个 Release 里上传了多个合规 `.zip`，扫描器优先选用 `<仓库名>.zip`，否则按文件名字典序取第一个。

### 第 3 步：给仓库打上 `linius-plugin` Topic

打开你的 GitHub 仓库主页，点击右侧 **About** 设置图标，在 **Topics** 中添加：

```text
linius-plugin
```

完成保存后即可等待自动收录。本仓库的 GitHub Actions 每小时在 `:07` 和 `:37` 自动扫描带 `linius-plugin` Topic 的公开仓库，自动下载 ZIP 计算 SHA-256、校验 `SKILL.md` 与许可证、更新 `catalog.json` 并刷新 jsDelivr CDN 缓存。

## 更新版本

发布一个新的正式 Release 并附上新的 ZIP 资产即可，约 30 分钟内自动同步到 `catalog.json`。

请**不要**原地替换已发布 Release 中的旧 ZIP 文件，否则与目录记录的 SHA-256 不一致，会导致用户安装失败。

## 主动下架

从你的仓库移除 `linius-plugin` Topic，或将仓库归档 / 改为私有，下一次自动扫描就会将其从 `catalog.json` 移除。

## 安全说明与违规举报

- **SHA-256 锁定**：扫描器会计算并记录每个 Release ZIP 的大小与 SHA-256。Linius 安装时会校验文件哈希，内容被篡改的包会被拒绝安装。
- **ID 防抢注**：若不同仓库声明了相同插件 ID，已入驻目录的原属主仓库优先保留；新插件按 Star 数、仓库创建时间与仓库名确定归属，不会影响目录中其他插件。
- **免责提示**：自动收录不等于官方担保，安装前请先查看作者仓库说明与内容。
- **事后黑名单与下架举报**：如发现恶意内容、侵权、冒充抢注或违反开源许可的插件，请在本仓库提交 Issue 举报，或通过 PR 将目标仓库、作者账号或插件 ID 登记到 `blocklist.json`（请勿修改 `catalog.json`）。维护者审核合并后，工作流会自动下架目标插件并刷新 CDN 缓存。
