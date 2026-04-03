INCR和DECR方法


###一般添加方法
将balance字段的数字从当前情况下-1
```go

func Api_update() error {
	db := tuuz.Db().Table("mt_balance")
	db.Where("id", "1")
	changed_lines, err := db.Decrement("balance", 1)
	if err != nil {
		return err
	}
	if changed_lines < 1 {
		return errors.New("没有变化")
	}
	return nil
}

```

将balance字段+1
```go
func Api_update() error {
	db := tuuz.Db().Table("mt_balance")
	db.Where("id", "1")
	changed_lines, err := db.Increment("balance", 1)
	if err != nil {
		return err
	}
	if changed_lines < 1 {
		return errors.New("没有变化")
	}
	return nil
}
```

### 金融类型方法
如果你需要执行事务，请在new一个数据库连接后将Db.Begin()后传入Find和Update方法中，避免先执行查询再Begin，与原版gorose不同，Gorose-Pro是具有savepoint功能的ORM框架，当你两次Begin后会触发savepoint，意思就是两次Begin需要两次Commit才能正确提交，这也是符合Laraval和ThinkphpORM的用法
```go

type Interface struct {
	Db gorose.IOrm
}


func (self *Interface) Api_update() error {
	db := self.Db.Table("mt_balance")
	db.Where("id", "1")
	changed_lines, err := db.Increment("balance", 1)
	if err != nil {
		return err
	}
	if changed_lines < 1 {
		return errors.New("没有变化")
	}
	return nil
}
```