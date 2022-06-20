

先建立Model标签，你也可以使用Struct  

```go
const Table = "tableprefix_tablename"  
```

### 1.不带行数返回的insert方法
```go
func Api_insert(qq, token, ip interface{}) bool {
    db := tuuz.Db().Table(table)
    data := map[string]interface{}{
        "qq":    qq,
        "token": token,
        "ip":    ip,
    }
    db.Data(data)
    _, err := db.Insert()
    if err != nil {
        Log.Dbrr(err, tuuz.FUNCTION_ALL())
        return false
    } else {
        return true
    }
}
```

### 2.带id返回的插入方法
```go
func Api_insert(aid, uid, name, img, gender, phone, mtid, status interface{}) int64 {
	db := tuuz.Db().Table(Table)
	data := map[string]interface{}{
		"aid":    aid,
		"uid":    uid,
		"name":   name,
		"img":    img,
		"gender": gender,
		"phone":  phone,
		"mtid":   mtid,
		"status": status,
	}
	db.Data(data)
	ret, err := db.InsertGetId()
	if err != nil {
		Log.Dbrr(err, tuuz.FUNCTION_ALL())
		return 0
	} else {
		return ret
	}
}
```

### 3.（外部继承）引入db的导入方法
//本方法一定要在外部创建db后才可继承，否则会出错
//如果要使用事务嵌套，一定要使用继承
```go
type Interface struct {
	Db gorose.IOrm
}


func (self *Interface) Api_insert(aid, uid, name, img, gender, phone, mtid, status interface{}) int64 {
	db := self.Db.Table(Table)
	data := map[string]interface{}{
		"aid":    aid,
		"uid":    uid,
		"name":   name,
		"img":    img,
		"gender": gender,
		"phone":  phone,
		"mtid":   mtid,
		"status": status,
	}
	db.Data(data)
	ret, err := db.InsertGetId()
	if err != nil {
		Log.Dbrr(err, tuuz.FUNCTION_ALL())
		return 0
	} else {
		return ret
	}
}

```