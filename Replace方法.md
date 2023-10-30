# Replace Into (Merge)

原版框架的Replace方法因为Oracle不支持的原因，会导致报错，新版(v1.12.6+)在修复故障的同时，使用Merge方法覆写了Replace，使Oracle数据库也可以和Mysql一样使用ReplaceInto方法


## 数据库
- 数据库
 - 名称：aaa
 - 字段：
  - id:NUMBER
  - val:VARCHAR2
  - val2：VARCHAR2

## DDL
```SQL
CREATE TABLE "C##TEST"."aaa" (
	"id" NUMBER NOT NULL ENABLE,
	"val" VARCHAR2 ( 255 ) DEFAULT '',
	"val2" VARCHAR2 ( 255 ),
PRIMARY KEY ( "id" ) USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255 COMPUTE STATISTICS STORAGE ( INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645 PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT ) TABLESPACE "USERS" ENABLE 
) SEGMENT CREATION IMMEDIATE PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255 NOCOMPRESS LOGGING STORAGE ( INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645 PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT ) TABLESPACE "USERS"
```
## 需求
- 我希望直接把这个方法当成insert来用，性能差点我不在意：
 - 你要不要看看你自己在说什么？
- 我希望只检测id，当id=2时,修改val和val2字段的数据，当id=2不存在时插入这一条数据
```go
	tuuz.Db()
	db := tuuz.Db().Table("aaa")
	db.Fields()
	db.Where("id")
	db.Data(map[string]any{
		"id":   "2",
		"val":  "ggg",
		"val2": "sss",
	})
	fmt.Println(db.Replace())
```
- 我希望检测id=2是否存在的同时，检测val是否也叫"ggg"如果有就更新val2为"sss"如果没有，就插入这一整条数据
```go
	tuuz.Db()
	db := tuuz.Db().Table("aaa")
	db.Fields()
	db.Where("id")
	db.Where("val")
	db.Data(map[string]any{
		"id":   "2",
		"val":  "ggg",
		"val2": "sss",
	})
	fmt.Println(db.Replace())
```


### 设计思考
- 为什么要用where来承接，为什么不能直接使用db.Where("id",2)这样的方法，不是看起来更方便吗？
 - 因为MySQL也是这么用的，举个例子，默认的Mysql Replace into用法
```SQL
REPLACE INTO aaa (id, val, val2) VALUES (2, 'ccc', 'fff');
```
 - 如果我只想根据id来修改其他字段，语句就会变成这样
```SQL
INSERT INTO aaa (id, val, val2) VALUES (2, 'ccc', 'fff') ON DUPLICATE KEY UPDATE val = 'ccc', val2 = 'fff';
```
 - 所以在这个基础上，如果不传where，就是上面的用法，传where，就自动变成了下面的模式，当然这只是一个MySQL的Demo用于解释框架是如何更加灵活的解决Oracle中使用Replace的方法