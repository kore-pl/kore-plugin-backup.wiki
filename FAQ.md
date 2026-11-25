# 常见问题

**Q：备份包放在哪里？如何做异地存储？**
A：默认 `<KORE_STATE_DIR>/backups`。备份包落本地目录，由外部同步工具搬运；插件只留可下载引用与宿主路径，不内置 S3 等对象存储客户端。

**Q：`backup.create {}` 零参数会备份什么？**
A：默认预设 `site-full`：自动发现白名单内已存在的站点目录（`/var/www`、`/srv/www`、`/var/www/html`），都没有时退回已存在的白名单根，名字 `site-full`，gzip 压缩。

**Q：显式传 `name` 不传 `paths` 会怎样？**
A：返回 `E_INVALID`。只要调用方自己传了业务字段且没给 `preset`，严格校验不放松，漏传参数不会被静默变成另一份备份。

**Q：符号链接和特殊文件如何处理？**
A：备份不跟随符号链接，按 `TypeSymlink` 记录链接自身；源内设备/FIFO/socket 跳过并写入 `skipped[]` / `warnings[]`。恢复时拒绝字符/块设备、FIFO、硬链接。

**Q：`db_password` 会不会出现在日志或方法结果里？**
A：不会。密码只经 `MYSQL_PWD` 环境变量传给子进程，绝不进 argv、日志、方法结果或配置回显；`config.get` 返回 `***`。

**Q：定时备份怎么真正生效？**
A：`backup.schedule.set` 只返回任务描述（`created=false`、`task_id=""`），需把 `recommended_task` 原样 `POST /api/v1/scheduler/tasks`；调度、错过补跑、并发互斥由内核 scheduler 负责。

**Q：有没有伪进度？**
A：没有。`entries`/`bytes` 是真实计数，`stages[]` 是真实阶段 `db_dump`/`pack` 的实测耗时。

## 相关页面

[首页](Home) · [安装](Installation) · [配置](Configuration) · [使用](Usage) · [常见问题](FAQ) · [变更记录](Changelog)

