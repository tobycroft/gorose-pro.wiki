# Chunk分块数据读取
- Chunk : 分块处理数据,当要处理很多数据的时候, 我不需要知道具体是多少数据, 我只需要每次取limit条数据,
- 然后不断的增加offset去取更多数据, 从而达到分块处理更多数据的目的

```go

	db := tuuz.Db().Table("bot_default_reply")
	db.Chunk(1, func(data []gorose.Data) error {
		fmt.Println(Jsong.Encode(data))
		return nil
	})

```
# ChunkWG分块数据读取(仅Gorose-Pro支持)

- ChunkWG是保留Chunk的使用方法的基础上，新增多线程读取&多线程执行的方式，注意onetime_exec_thread不宜过多，推荐4，不宜过大因为采用的是盲读的方法
```go

	db := tuuz.Db().Table("bot_default_reply")
	db.Where("id", 1)
	db.ChunkWG(1, 1, func(data []gorose.Data) error {
		fmt.Println(Jsong.Encode(data))
		return nil
	})

```