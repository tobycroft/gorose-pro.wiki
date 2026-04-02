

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

### 3.（外部继承）引入db的导入方法，本方法一定要在外部创建db后才可继承，否则会出错

```go
type Interface struct {
	Db gorose.IOrm
}


func (self *Interface) Api_insert(aid, uid interface{}) int64 {
	db := self.Db.Table(Table)
	data := map[string]interface{}{
		"aid":    aid,
		"uid":    uid,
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

### 4.事务嵌套（单层事务/简单事务）实战
- 需求：
- 需要先插入uid1
- 如果uid1插入成功，才能插入uid2
- 如果成功两条都成功，如果失败，则一条都不能插入

- 写法：
- 1.使用上述方法3编写Model层
- 2.在Controller或者Action中（根据你的架构而定）编写如下代码
- 3.初始化数据库
- 4.执行Begin
- 5.确保所有return前一定Rollback
- 6.确保最终执行结束前一定要Commit
- 7.注意数据库层这里要写*Interface切记切记

```go
	db := tuuz.Db()
	db.Begin()

	var i UserModel.Interface
	i.Db = db

        if id := i.Api_insert(aid1, uid1); id < 1 {
			db.Rollback()
			return
        }
        if id := i.Api_insert(aid1, uid2); id < 1 {
			db.Rollback()
			return
        }
        db.Commit()
```

### 一次性插入多条
- 支持多条同时插入，如果有做采集的朋友可以直接这么写

```go
type InquireStruct struct {
	SubjectId any `gorose:"subject_id"`
	SchoolId  any `gorose:"school_id"`
	Year      any `gorose:"year"`
	ClassId   any `gorose:"class_id"`
	TeacherId any `gorose:"teacher_id"`
	StudentId any `gorose:"student_id"`
	Source    any `gorose:"source"`
}

func Api_insert_more(datas []InquireStruct) bool {
	db := tuuz.Db().Table(Table)
	db.Data(datas)
	_, err := db.Insert()
	if err != nil {
		Log.DBrrsql(err, db, tuuz.FUNCTION_ALL())
		return false
	} else {
		return true
	}
}

```

#### 同时支持gorose标签和json标签的struct
- json在前或者gorose在前都可以，标签还是建议写避免在奇怪的问题上翻车，另外也可以减少大型项目遗忘的问题，并且减少AI代码生成可能出现的黑箱问题
```go
type SportEvent struct {
	SportID   int    `gorose:"sport_id" json:"sport_id"`     // 运动项目ID
	SportName string `gorose:"sport_name" json:"sport_name"` // 运动名称
	Event     string `gorose:"event" json:"event"`           // 事件类型 start/end/goal/score 等
}
```