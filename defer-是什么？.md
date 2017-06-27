
defer参考自go语言的defer关键字，也可类比C++的析构函数，defer提供一个安全保证，即defer定义的操作在coroutine退出前无论如何都会执行.

```js
 co(function*(co_next,defer){
    defer(function*(){
       console.log("ok")
    })
    console.log("hello")
    JSON.parse("{");
    console.log("world");
 })()
```

在示例代码中defer定义的操作只是简单打出字符串"ok"。"hello"会先于"ok"打出，JSON.parse会报JSON解析异常，但即使这样，defer里面定义的操作还是执行了,而JSON.parse之后的代码因为解析异常而并没有执行。

在日常的使用中defer很少用到，但在某些场景下却是非常有用的，比如资源释放，清理善后这些工作。

__下面是一个场景实例__：

下面这个例子实现了一个访问百度首页的函数requestBaidu ，处于某种原因，需要控制访问并发量小于等于5，于是设计了一个并发锁。先不管锁的实现，只需要知道持有锁就可以进行访问，否则等待，之后需要释放锁，否则会造成死锁。

一般在调用 "mutex.lock()"持有锁之后，会在之后的某个地方调用“mutex.unLock()”释放锁,大学操作系统课程上基本是这样的范式。在下面requestBaidu这个代码中request操作可能会异常，异常被抛出，为了在抛异常前释放锁，需要在`throw err`之前调用"mutext.unLock",而没有异常的时候需要在return之前调用，实际写代码时还可能出现其他异常，最后搞得到处都在释放锁，而且依然还担心哪里不对。

这时`defer`就派上用场了，defer不管代码有没有报错，不管在哪里报错（只要在defer之后）,都能保证`defer`里面定义的操作会被执行。 

 
```javascript
const reuqest = require("request");

//定义并发锁工厂
const ConcurrentLockFactory = {
	"new" : function (max_concurrent) {
		return {
			"current_running" : 0,
			"unLock" : function () {
				this.current_running--;
				this._awake();
			},
			"lock" : function () {
				this.current_running++;
			},
			"busy" : function () {
				return this.current_running > max_concurrent - 1;
			},
			"waitFree" : function (callback) {
				this._reply_pool.push(callback);
				this._awake();
			},
			"_reply_pool" : [],
			"_awake" : function () {
				if (this.current_running < max_concurrent) {
					let func = this._reply_pool.shift();
					if ("function" == typeof func) {
						func();
					}
				}
			}
		}
	}
}

//生成一个并发锁，最大并发量是5

const mutex = ConcurrentLockFactory.new(5);

 
// 下面这个方法将确保最大并发量是5，即使在同一时刻调用这个方法10000次。

const requestBaidu = function () {

	return co(function  * (next, defer) {
	
		defer(function  * (inner_next,error) {//`inner_next`的功能和`next`一致，error是`co`捕获到的错误，比如下面代码抛出的错误
		
			mutex.unLock();//释放锁
			
		});
		
		//并发控制,忙则等待
		
		if (mutex.busy()) {
			yield mutex.waitFree(next);
		}
		
		mutex.lock();//持有锁
		
		let[err, res, body] = yield request.get('https://www.baidu.com', next);
		if (err) {
			throw err;
		}
		return body;//在这个return 执行之后，或者异常抛出之后，defer里的操作将被执行
	});
}

```

