[阮一峰_MongoDB的应用](http://javascript.ruanyifeng.com/nodejs/mongodb.html)
>MongoDB是目前最流行的noSQL数据库之一，它是专为Node开发的。

[官方api](http://mongodb.github.io/node-mongodb-native/2.2/api/Db.html#collection)

👍 [alsotang_Mongodb 与 Mongoose 的使用](http://wiki.jikexueyuan.com/project/node-lessons/mongodb-mongoose.html)

# mongodb

mongodb 这个名词相信大家不会陌生吧。有段时间 **nosql** 的概念炒得特别火，其中 hbase redis mongodb couchdb 之类的名词都相继进入了大众的视野。

**hbase 和 redis 和 mongodb 和 couchdb 虽然都属于 nosql 的大范畴。但它们关注的领域是不一样的。hbase 是存海量数据的，redis 用来做缓存，而 mongodb 和 couchdb 则试图取代一些使用 mysql 的场景。**

mongodb 的官网是这样介绍自己的：

>MongoDB (from "humongous") is an open-source document database, and the leading NoSQL database. Written in C++
开源、文档型、nosql。

其中文档型是个重要的概念需要理解。

* 在 sql 中，我们的数据层级是：数据库（db） -> 表（table） -> 记录（record）-> 字段；
* 在 mongodb 中，数据的层级是：数据库 -> collection -> document -> 字段。这四个概念可以对应得上。

文档型数据这个名字中，“文档”两个字很容易误解。其实这个文档就是 bson 的意思。bson 是 json 的超集，比如 json 中没法储存二进制类型，而 **bson 拓展了类型，提供了二进制支持**。mongodb 中存储的一条条记录都可以用 bson 来表示。所以你也可以认为，**mongodb 是个存 bson 数据的数据库，或是存哈希数据的数据库。**

mongodb 相对于它的竞争对手们来说——比如 couchdb，它的一大优势就是尽可能提供与 sql 对应的概念。之前说了，sql 中的记录对应 mongodb 中的 document，记录这东西是一维的，而 document 可以嵌套很多层。在某些场景下，比如存储一个文章的 tags，mongodb 中的字段可以轻松存储数组类型，而 sql 中就需要设计个一对多的表关系出来。