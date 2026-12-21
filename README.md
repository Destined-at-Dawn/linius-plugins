# Linius 第三方插件目录

这里只登记插件，不存放插件文件。源码和安装包都在作者自己的 GitHub 仓库里，Linius 直接从作者的 Release 下载，不经过 Linius 的服务器。目录里的插件都免费。

Linius 是一款 Windows 软件，下载和说明在 [Destined-at-Dawn/linius](https://github.com/Destined-at-Dawn/linius)。支持这个目录的版本还没有发布。

## 目前收什么

只收**技能**：一个 `SKILL.md`，加上它引用的资料。Linius 把它交给 AI 阅读，不会自动运行里面的脚本。

## 登记自己的插件

1. 在你的公开仓库里建一个 Release，附上 ZIP。ZIP 里要正好有一个 `SKILL.md`，开头写明 `name` 和 `description`；`name` 只用小写字母、数字和连字符。
2. 复制本仓库，新建 `plugins/<name>.json`：

```json
{
  "id": "my-skill",
  "kind": "skill",
  "version": "1.0.0",
  "name": "我的技能",
  "summary": "一两句话说明它能做什么。",
  "author": "你的名字",
  "license": "MIT",
  "repo": "your-name/your-repo",
  "tag": "v1.0.0",
  "asset": "my-skill.zip",
  "size": 12345,
  "sha256": "ZIP 的 SHA-256，64 位小写",
  "min_linius": "0.8.0",
  "needs": []
}
```

3. 提交 Pull Request。自动检查会下载你的 ZIP，核对大小、SHA-256 和 `SKILL.md`。通过后由维护者人工看一遍再合并。

Windows 上算 SHA-256：`(Get-FileHash my-skill.zip).Hash.ToLower()`

**更新版本**：发一个新的 Release，再提 PR 改 `version`、`tag`、`asset`、`size` 和 `sha256`。不要替换已登记 Release 里的文件，指纹对不上，用户会装不上。

**下架**：提 PR 删掉对应的文件。

## 安全说明

- 目录锁定每个文件的 SHA-256。登记之后被换过的文件，Linius 拒绝安装。
- `catalog.json` 是签过名的汇总，由维护者在合并后生成，Linius 只认它。请不要在 PR 里修改它。
- 登记不等于担保。安装前请自己看一遍作者的仓库。发现有问题的插件，请在本仓库提 Issue。
