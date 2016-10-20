## 参考
[expressjs/session使用小记](http://hhxblog.leanote.com/post/expressjs-session%E4%BD%BF%E7%94%A8%E5%B0%8F%E8%AE%B0)

[express-session_github](https://github.com/expressjs/session)

[connect-mongo_github](https://github.com/jdesboeufs/connect-mongo)
## options

### secret

通过设置的 secret 字符串，来计算 hash 值并放在 cookie 中，使产生的 signedCookie 防篡改

### name/key

name/key是用来设置response响应回去的cookie名字的(and read from in the request)。如果你不写的话，默认的cookie名字就是connect.sid。
https://leanote.com/api/file/getImage?fileId=56c6d555ab64413b3700086b

### cookie

用于设置session ID cookie，默认参数{ path: '/', httpOnly: true, secure: false, maxAge: null }。 
一般设置cookie失效就行了cookie: { maxAge: 60000 }}

### store

设置一个session store实例，就是设置session的储存方式，默认存于内存之中