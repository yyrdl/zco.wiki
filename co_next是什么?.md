在使用zco的时候，传给GeneratorFunction的第一个参数 是co_next(暂且将其命名为co_next)，这是一个函数.

__`co_next` 主要用来替代原有callback形式API的回调函数__，比如文件模块"fs"的API，下面是一个例子：

```js
 
co(function*(co_next){
  let [err,file]=yield fs.readFile("./txt.txt",co_next);//替换掉readFile的回调函数
  //读取到文件之后做之后的事情，比如统计文件中某个单词出现的次数
})()
``` 
将co_next作为原有的回调函数，就可以接收到原有异步方法传递给回调函数的数据，然后赋值给err和file，这样就将异步代码转化成了同步的代码。
如果不同zco，则代码会是这样：

```js
 fs.readFile("./txt.txt",function(err,file){
  //那么对文件内容的处理就得放在这里了
 })
```

考虑到当 这样的异步操作相对多之后，原始的回调函数的形式将很难书写处理逻辑。

__原本的回调函数接收多少参数，那么co_next也会接收相应多的参数。__

使用`co_next`可以方便地做很多事，比如在某个位置等待10秒 可以这样写：

```js
  co(function*(co_next){
    yield setTimeout(co_next,10*1000);//等待10秒
    //10秒之后再做其他事情
  })()
```

__每使用一次`co_next` ,前面必有一个`yield`__