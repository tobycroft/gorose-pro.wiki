同时你可以参考TuuzGoWeb中database的方法，编写自己的初始化方式

```go

import (
	"time"

	_ "github.com/go-sql-driver/mysql"
	"github.com/tobycroft/gorose-pro"
)

var Database *gorose.Engin


func dsn() string {
    dbname := "gorose"
    dbuser := "gorose"
    dbpass := "123456"
    dbhost := "192.168.1.1"
    conntype := "tcp"
    dbport := "3306"
    charset := "utf8mb4"
    return dbuser + ":" + dbpass + "@" + conntype + "(" + dbhost + ":" + dbport + ")/" + dbname + "?charset=" + charset + "&parseTime=true"
}

func DbConfig() *gorose.Config {
    var conf gorose.Config
    conf.Driver = "mysql"
    conf.SetMaxIdleConns = 90
    conf.SetMaxOpenConns = 300
    conf.SetConnMaxLifetime = 30 * time.Minute
    conf.SetConnMaxIdleTime = 5 * time.Minute
    conf.Prefix = ""
    conf.Dsn = dsn()
    return &conf
}

func init() {
    var err error
    Database, err = gorose.Open(DbConfig())
    if err != nil {
        log.Panic(err)
    }
}

//注意这个db就是后续文档中调用的初始化db方法
func DB() gorose.IOrm {
    return database.Database.NewOrm()
}
```

> 连接池字段说明、集群配置以及连接池监控 `Stats` 的用法，详见 [连接池配置与连接池监控(Stats)](连接池配置与Stats监控)。