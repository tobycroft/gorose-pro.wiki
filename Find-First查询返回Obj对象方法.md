### 普通查询方法

```go
func Api_find(id interface{}) gorose.Data {
	db := tuuz.Db().Table(Table)
	where := map[string]interface{}{
		"id": id,
	}
	db.Where(where)
	ret, err := db.Find()
	if err != nil {
		Log.Dbrr(err, tuuz.FUNCTION_ALL())
		return nil
	} else {
		return ret
	}
}

```

### 单线程/事务find方法

```go
func (self *Interface) Api_find(id interface{}) gorose.Data {
	db := tuuz.Db().Table(Table)
	where := map[string]interface{}{
		"id": id,
	}
	db.Where(where)
	ret, err := db.Find()
	if err != nil {
		Log.Dbrr(err, tuuz.FUNCTION_ALL())
		return nil
	} else {
		return ret
	}
}

```

### 多db性能更好，为什么要使用*db方法？

使用单db方法不容易导致数据库死锁，但是在step by step读取数据库的时候，性能将会有比较为严重的影响，所以在良好的数据结构的设计下，尽量使用多线程db来避免过早的出现性能瓶颈


### 金融类型应用提示
记得！金融类型的项目，除了字段要设计成decimal以外，一定要注意数据库锁的问题，一定别忘了把数据库字段锁上，在Gorose-Pro中，你可以使用LockForUpdate，这会创造类似下面这样的行级锁语句：
```sql
SELECT balance FROM user_wallet WHERE uid = 1 FOR UPDATE;
```

```go
func (self *Interface) Api_find(id interface{}) gorose.Data {
	db := tuuz.Db().Table(Table)
	where := map[string]interface{}{
		"id": id,
	}
	db.Where(where)
	db.LockForUpdate() //《《======这里会把where里面的字段给锁住，和资金有关的项目别忘了！！！
	ret, err := db.Find()
	if err != nil {
		Log.Dbrr(err, tuuz.FUNCTION_ALL())
		return nil
	} else {
		return ret
	}
}

```