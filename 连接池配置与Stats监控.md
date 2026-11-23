# 连接池配置与连接池监控(Stats)

gorose 在初始化 `Config` 时支持配置数据库连接池，并通过 `Engin` 暴露主库 / 从库的连接池统计信息，便于线上观察连接池的健康状态。

## 一、Config 连接池配置

`gorose.Config` 中与连接池相关的字段如下：

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `SetMaxOpenConns` | `int` | 连接池最大打开的连接数，默认 `0` 表示不限制 |
| `SetMaxIdleConns` | `int` | 连接池最大闲置连接数，默认 `0` |
| `SetConnMaxLifetime` | `time.Duration` | 连接最大存活时间，默认 `0` 表示不限制 |
| `SetConnMaxIdleTime` | `time.Duration` | 连接最大闲置时间，默认 `0` 表示不限制 |

> 四个字段都遵循「值 `> 0` 时才会调用标准库对应方法生效，`0` 保持标准库默认行为」的规则，与 `database/sql` 的语义一致。

### 单库配置示例

```go
package main

import (
	"log"
	"time"

	"github.com/tobycroft/gorose-pro"
)

func DbConfig() *gorose.Config {
	var conf gorose.Config
	conf.Driver = "mysql"
	conf.Dsn = "root:root@tcp(localhost:3306)/test?charset=utf8mb4&parseTime=true"

	// 连接池配置
	conf.SetMaxOpenConns = 100                  // 最大打开连接数
	conf.SetMaxIdleConns = 10                   // 最大空闲连接数
	conf.SetConnMaxLifetime = 30 * time.Minute  // 连接最大存活时间
	conf.SetConnMaxIdleTime = 5 * time.Minute   // 连接最大空闲时间
	return &conf
}

func init() {
	var err error
	Database, err = gorose.Open(DbConfig())
	if err != nil {
		log.Panic(err)
	}
}
```

### 集群配置示例

`ConfigCluster` 的 `Master` / `Slave` 中每一个 `Config` 都可以独立设置连接池参数，初始化时会分别应用到对应的主 / 从库连接上：

```go
func DbClusterConfig() *gorose.ConfigCluster {
	cc := &gorose.ConfigCluster{
		Master: []gorose.Config{
			{
				Driver:             "mysql",
				Dsn:                "root:root@tcp(master-host:3306)/test?charset=utf8mb4&parseTime=true",
				SetMaxOpenConns:    100,
				SetMaxIdleConns:    20,
				SetConnMaxLifetime: 30 * time.Minute,
				SetConnMaxIdleTime: 5 * time.Minute,
			},
		},
		Slave: []gorose.Config{
			{
				Driver:             "mysql",
				Dsn:                "root:root@tcp(slave-host:3306)/test?charset=utf8mb4&parseTime=true",
				SetMaxOpenConns:    50,
				SetMaxIdleConns:    10,
				SetConnMaxLifetime: 30 * time.Minute,
				SetConnMaxIdleTime: 5 * time.Minute,
			},
		},
	}
	return cc
}
```

## 二、连接池监控 Stats

`Engin` 提供两个方法分别获取主库、从库的连接池统计，返回值是标准库的 `sql.DBStats`：

| 方法 | 说明 |
| --- | --- |
| `GetExecuteDBStats() sql.DBStats` | 获取主库（写库）连接池统计 |
| `GetQueryDBStats() sql.DBStats` | 获取从库（读库）连接池统计 |

> 当没有配置从库时，`GetQueryDBStats()` 会回落到主库，与 `GetQueryDB()` 的行为保持一致；若对应库不存在则返回 `sql.DBStats` 零值，不会 panic。

`sql.DBStats` 常用字段：

| 字段 | 说明 |
| --- | --- |
| `MaxOpenConnections` | 允许的最大打开连接数 |
| `OpenConnections` | 当前打开的连接数 |
| `InUse` | 正在使用的连接数 |
| `Idle` | 空闲的连接数 |
| `WaitCount` | 等待获取连接的累计次数 |
| `WaitDuration` | 等待获取连接的累计时长 |
| `MaxIdleClosed` | 因超过最大空闲数被关闭的连接数 |
| `MaxIdleTimeClosed` | 因超过最大空闲时间被关闭的连接数 |
| `MaxLifetimeClosed` | 因超过最大存活时间被关闭的连接数 |

### 使用示例

```go
// 主库连接池统计
masterStats := Database.GetExecuteDBStats()
log.Printf("master: open=%d inuse=%d idle=%d wait=%d waitDur=%s",
	masterStats.OpenConnections,
	masterStats.InUse,
	masterStats.Idle,
	masterStats.WaitCount,
	masterStats.WaitDuration,
)

// 从库连接池统计
slaveStats := Database.GetQueryDBStats()
log.Printf("slave : open=%d inuse=%d idle=%d wait=%d waitDur=%s",
	slaveStats.OpenConnections,
	slaveStats.InUse,
	slaveStats.Idle,
	slaveStats.WaitCount,
	slaveStats.WaitDuration,
)
```

如果拿的是 `IOrm` / `ISession`，也可以通过 `GetIEngin()` 链路拿到统计信息：

```go
orm := Database.NewOrm()
stats := orm.GetISession().GetIEngin().GetExecuteDBStats()
fmt.Println(stats.OpenConnections)
```

## 三、调优建议

- `SetMaxOpenConns` 建议结合数据库侧的 `max_connections` 设置，留出余量，避免应用把数据库连接打满。
- `SetMaxIdleConns` 不宜大于 `SetMaxOpenConns`，否则空闲连接会被立即关闭。
- `SetConnMaxLifetime` 建议略小于数据库 / 中间件（如 LVS、HAProxy）的空闲超时，避免拿到已被对端断开的死连接。
- 线上可定时采集 `WaitCount` / `WaitDuration`，若持续增长说明连接池偏小，应考虑调大 `SetMaxOpenConns`。