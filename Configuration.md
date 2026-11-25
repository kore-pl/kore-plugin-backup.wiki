# 配置契约

`backup.config.get` / `backup.config.set` 落盘 `<KORE_STATE_DIR>/config.json`（0600，原子写）。

## 字段与默认值

| 字段 | 默认 | 说明 |
| --- | --- | --- |
| `dir` | `<KORE_STATE_DIR>/backups` | 备份包目录（绝对路径、Clean） |
| `allow_roots` | `["/var/www","/etc/kore"]` | 备份/恢复路径白名单 |
| `db_host` | `127.0.0.1` | db 维度 MySQL 主机 |
| `db_port` | `3306` | db 维度 MySQL 端口 |
| `db_user` | `root` | db 维度 MySQL 用户 |
| `db_password` | 空 | 敏感字段：只写不回显，`config.get` 返回 `***`；占位值不覆盖旧密码 |
| `db_dump_bin` | `mysqldump` | mysqldump 可执行文件路径或命令名 |

优先级：`config.json` > 环境变量 > 默认值。`db_password` 只经 `MYSQL_PWD` 环境变量传给子进程，绝不进 argv、日志、方法结果或配置回显。

## 保留策略预设（`backup.retention`）

| 预设 id | 名称 | keep | 推荐 cron | 依据 |
| --- | --- | --- | --- | --- |
| `daily7` | 每日 7 天 | 7 | `0 3 * * *` | 小型站点惯例：RPO ≤24h |
| `weekly4` | 每周 4 周 | 4 | `0 2 * * 0` | 变化少的站点：覆盖一个月 |
| `monthly12` | 每月 12 月 | 12 | `0 3 1 * *` | 合规留档：覆盖一年 |

## 相关页面

[首页](Home) · [安装](Installation) · [配置](Configuration) · [使用](Usage) · [常见问题](FAQ) · [变更记录](Changelog)

