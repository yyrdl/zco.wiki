先看一下zco的基本用法：

```js
const co=require("zco");
co(function*(){
  return 10;
})(function(err,data){
  if(err){
    console.log(err);
  }else{
    console.log(data);//打出10
  }
})
```

在调用co之后紧接着的是一对括号，这表示co()返回的是一个函数，将其定义为zco的`future`，__之后称`future`__,传递给`future`的也是一个函数，称之为 zco 的`handler`，__之后称之为handler__。上面的代码等价于:

```js
const co=require("zco");

var future=co(function *(){
  return 10;
});

var handler=function(err,data){
  if(err){
    console.log(err);
  }else{
    console.log(data);//打出10
  }
}

future(handler);
```

从这个分解之后的代码可以清楚地看出`future`和`handler`到底是什么.

handler 接收两个参数，第一个是err，第二个是data.其中err 是 “return 10”这个部分可能报出的错误，如果没有错误产生，则是null，data则是其return 的值，在这个示例里面是10。



