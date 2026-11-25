# 变更记录

本页汇总 kore-plugin-backup 的版本演进，具体内容以仓库 Git 历史与 README 为准。

## 0.5.0

- 引入「预设优先、自定义兜底」：`backup.create` 支持零参数一键默认预设 `site-full`，以及 `config` / `db` / `full` 预设；显式字段优先，严格校验不放松。
- `backup.presets` 返回每条预设在本机的真实展开结果（`expanded.paths`）与仍需补的字段。
- 保留策略预设 `daily7` / `weekly4` / `monthly12`。

## 既有能力

- 生产级备份、恢复与完整性校验：全部使用标准库 `archive/tar` + `compress/gzip`，不依赖外部 `tar` / `gzip` 命令或第三方 Go 库。
- `site` / `db` 备份维度、作业进度（`backup.jobs`）、下载分块（`backup.download`）、保留与统计（`backup.retention` / `backup.stats` / `backup.verify`）。
- 定时备份交给内核 scheduler，插件内零 ticker / 零定时 goroutine（G-19）。

## 相关页面

[首页](Home) · [安装](Installation) · [配置](Configuration) · [使用](Usage) · [常见问题](FAQ) · [变更记录](Changelog)

