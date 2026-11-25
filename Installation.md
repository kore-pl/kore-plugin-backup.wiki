# 安装

`kore-plugin-backup` 是 Kore 的 lazy 插件，能力声明 `system:admin`，协议面 `kore.plugin.v1`（`lifecycle=lazy`，`depth_level=production`）。

## 前置条件

- Kore 内核已运行，插件由内核按 lazy 方式加载。
- 备份落本地目录，由外部同步工具搬运；不内置 S3 等对象存储客户端。
- 数据库维度（`db`）需要本机可用 `mysqldump`（默认命令名 `mysqldump`，可在配置中改 `db_dump_bin`）。

## 配置

配置落 `<KORE_STATE_DIR>/config.json`（0600，原子写），优先级：`config.json` > 环境变量 > 默认值。

| 字段 | 默认 | 说明 |
| --- | --- | --- |
| `dir` | `<KORE_STATE_DIR>/backups` | 备份包目录（绝对路径、Clean） |
| `allow_roots` | `["/var/www","/etc/kore"]` | 备份/恢复路径白名单 |
| `db_host` | `127.0.0.1` | db 维度 MySQL 主机 |
| `db_port` | `3306` | db 维度 MySQL 端口 |
| `db_user` | `root` | db 维度 MySQL 用户 |
| `db_password` | 空 | 敏感字段：只写不回显，`config.get` 返回 `***`；占位值不覆盖旧密码 |
| `db_dump_bin` | `mysqldump` | mysqldump 可执行文件路径或命令名 |

环境变量兼容：`KORE_BACKUP_DIR`、`KORE_BACKUP_ALLOW_ROOTS`、`KORE_BACKUP_DB_HOST`、`KORE_BACKUP_DB_PORT`、`KORE_BACKUP_DB_USER`、`KORE_BACKUP_DB_PASSWORD`。

## 相关页面

[首页](Home) · [安装](Installation) · [配置](Configuration) · [使用](Usage) · [常见问题](FAQ) · [变更记录](Changelog)

