For En reader:

In order to makes it easier to understand, We have already provided the code block. U can copy to your project and made some locally modify. To understand the introduction, try to use "Page Translate" instead.

首先先导入包



```go

package main

import (
    "github.com/tobycroft/gorose-pro"
)

```
# 初始化
### [MySQL初始化](./初始化方法MySQL)
### [Oracle初始化](./初始化方法Oracle)

# 增删改
### [Insert新增数据](Insert新增数据)
### [Update方法](Update方法)
### [Delete删除数据](Delete删除数据)

# 查询
### [Find-First查询返回Obj对象方法](Find-First查询返回Obj对象方法)
### [Get-Select方法](Get-Select方法)
### [Join-Select方法](Join-Select方法)
### [Query方法](Query方法)
### [Paginator复杂的子查询分页构建](Paginator复杂的子查询分页构建)
### [Where/OrWhere中的多重复杂And/Or查询](Where的多重And和Or查询)
### [PaginatorWG高性能分页](PaginatorWG多线程分页)
### [Scan独立输出到struct](Scan将结果独立输出到struct)
### [Chunk分块数据读取](Chunk分块数据读取)

# 事务嵌套
### [支付环境下复杂的嵌套事务](支付环境下复杂的嵌套事务)

# 子查询
### [subQuery可防止注入的子查询语句方法](subQuery安全子查询)
### [参数化SubWhere子查询语句](SubWhere安全子查询)

# Oracle
### [Replace有则更新无则新增](Replace方法)

# 性能相关
### [Paginator性能问题byChatGPT](Paginator分页查询的性能问题-ChatGPT)