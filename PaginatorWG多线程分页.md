# Paginator in WG

我忘记写功能介绍了，导致新用户可能不知道这个功能

## 开发介绍
- 已经过商业项目测试
- 性能相较默认的Paginator分页将会提高30%-70%
- 查询性能一定比Paginator好（经过长期商用环境观察）
- 原理是WaitGroup，所以叫PaginatorWG
- 因为使用多线程，所以会数据库的负载会有一定提高

## 调用方法/条件
```go
db.Limit()
db.Page()
db.PaginatorWG()
```

## 兼容性
- db.Paginator() 替换为 db.PaginatorWG() 即可
- 输出内容方式与原版一致，可以根据环境对性能延迟的需求进行调整

## 安全性
- 一致

## 稳定性
- 测试深度
  - 线上小范围测试
  - 线上替换全部Paginator方法
- 观察时长：5个月+
- 评价：
  - 线上的项目经过几个月的测试，未发现由PaginatorWG导致的Panic事件或直接由PaginatorWG导致的功能故障，初期问题已全部修复，可放心使用
  - 