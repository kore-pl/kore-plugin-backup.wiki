# 使用

## 方法一览

| 方法 | 参数 | 结果 |
| --- | --- | --- |
| `backup.create` | `preset?`、`name?`、`dimensions?`、`paths?`、`db?`、`exclude?`、`compression=gzip\|none` | `id`、`path`、`size_bytes`、`uncompressed_bytes`、`entries`、`sha256`、`duration_ms`、`dimensions`、`stages[]`、`job`、`skipped[]`、`warnings[]` |
| `backup.list` | `{}` | `backups[]`、`count` |
| `backup.restore` | `id`、`target_dir`、`paths?` | `id`、`restored_entries`、`target_dir`、`failed[]`、`duration_ms` |
| `backup.delete` | `id` | `id`、`deleted`、`duration_ms` |
| `backup.verify` | `id` | `ok`、`checks[]`、`sha_match`、`corrupted` 等 |
| `backup.presets` | `{}` | `default_preset`、`presets[]`、`retention_presets[]`、`hint` |
| `backup.retention` | `preset?`、`keep`、`dry_run?` | `kept`、`deleted[]`、`freed_bytes`、`protected[]` |
| `backup.stats` | `{}` | `total_count`、`total_bytes`、`oldest`、`newest`、`by_name[]` |
| `backup.download` | `id`、`inline?`、`offset?`、`limit?` | 可下载引用或 base64 分块 |
| `backup.jobs` | `id?`、`limit?` | `jobs[]`、`count`、`hint` |
| `backup.schedule.set` | `name`、`schedule?`、`timeout_s?` 等 | `created=false`、`task_id=""`、`recommended_task` |
| `backup.schedule.get` | `name?` | `records[]`、`count`、`hint` |

## 预设优先、自定义兜底（0.5.0）

- 零参数一键：`backup.create {}` 使用默认预设 `site-full`（自动发现站点目录，gzip）。
- 选预设：`{"preset":"config"}` / `db` / `full`；显式字段优先。
- 严格校验不放松：自己传了业务字段且没给 `preset` 时仍按严格规则校验。

## 进度与定时

- 每次 `create` 在 `<备份目录>/.jobs/` 落作业记录：`pending → running → succeeded | failed`，保留最近 200 条。
- `backup.schedule.set` 只返回任务描述，需把 `recommended_task` 原样 `POST /api/v1/scheduler/tasks` 才真正生效；插件内零 ticker / 零定时 goroutine（G-19）。

## restore

先解到目标同文件系统临时目录，全部条目成功才 rename 到 `target_dir`；目标已存在必须为空目录。拒绝路径穿越、设备/FIFO/硬链接与单条目 >2 GiB。

## 相关页面

[首页](Home) · [安装](Installation) · [配置](Configuration) · [使用](Usage) · [常见问题](FAQ) · [变更记录](Changelog)

