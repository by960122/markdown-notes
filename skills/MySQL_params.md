# binlog

```mysql
-- 查看binlog文件, 有多大
show binary logs;

-- 清理binlog前必须确认从库已消费, 否则复制断链, (8.0.22+)老版本 show slave status
show replica status;

-- 需要的权限: mysql 8.0 binlog_admin（动态权限）或 super
-- 需要的权限: mysql 5.7 super
select current_user(),
       user ();

show grants for current_user();

select * from information_schema.user_privileges where grantee like '%root%';

-- 授权
grant binlog_admin on *.* to 'root' @'%';

-- 按时间清理binglog, master在mysql8+已改为binary
purge binary logs before date_sub(now(), interval 1 day);

-- 按文件清理binlog.000100 之前的所有文件(不含它自己)
-- reset master（8.0.26+ 改名 reset binary logs and gtids, 会删光所有 binlog 并重置 gtid, 直接打断复制和 pitr, 生产慎用
purge binary logs to 'binlog.000003';

-- 自动清理binglog相关参数
-- binlog_expire_logs_seconds 保留时长(秒), 默认值: 2592000(30天)
-- expire_logs_days(已废弃) 天
-- binlog_expire_logs_auto_purge 是否启用自动清理, 默认值: on
-- max_binlog_size 单个文件多大就轮转(字节), 默认值: 1073741824(1024M)
show variables like '%max_binlog_size%';
```

# 表空间

```mysql
-- 每张表的数据和索引放进各自的 .ibd
show variables like '%innodb_file_per_table%';

-- space=0 即系统表空间；这些表的数据不在独立 .ibd, truncate 也不会缩 ibdata1
select name from information_schema.innodb_tables where space = 0;

-- 是否允许 InnoDB 自动回收(truncate)过大的 undo 表空间. 开启后, 超过阈值的 undo 表空间会被后台重建为初始小尺寸, 从而把磁盘空间还回去
show variables like '%innodb_undo_log_truncate%';

-- 检查频率(全程可读可写), 默认值: 128(次) 后 purge 调用检查一次
show variables like '%innodb_purge_rseg_truncate_frequency%';

-- 表空间, 默认值: 1073741824(bytes) / 1024 / 1024 = 1024M
show variables like '%innodb_max_undo_log_size%';
```

# 锁/执行时间

```mysql
-- 死锁检测
show variables like '%innodb_deadlock_detect%';

-- 锁超时时间 单位: 秒, 默认值: 31536000
show variables like '%lock_wait_timeout%';

-- 锁超时时间 单位: 秒, 默认值: 50
show variables like '%innodb_lock_wait_timeout%';

-- sql最大执行时间 单位: 毫秒, 默认值: 60 * 1000
show variables like '%max_execution_time%';
```