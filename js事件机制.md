建议参考：
1. https://juejin.im/post/59e85eebf265da430d571f89
2. https://blog.chromium.org/2008/09/multi-process-architecture.html
3. https://www.quora.com/Is-multithreading-concurrent-or-parallel
# js是单线程的，浏览器不是单线程的
因为JS运行在浏览器中，是**单线程**的，每个**window一个JS线程**。代码执行回阻塞其他的代码。

浏览器是**事件驱动**的（Event driven），浏览器中存在很多**异步**(Asynchronized)行为，会创建事件并放在执行队列中。

JS引擎是单线程处理任务队列（普通队列和回调队列）。回调函数队列需要等待普通函数队列执行完成才执行。

js中的事件循环都是浏览器去轮询执行和处理的。
例如：ajax异步请求就是浏览器新开了一个线程请求，事件回调的时候放入Event loop单线程事件队列等待处理。
# 异步事件驱动

浏览器有一个内部消息循环，Event Loop(事件循环)，会轮询事件队列并处理事件。
例如：浏览器当前正在忙于处理onclick事件，这时另外一个事件发生了，这个异步事件就被放入事件队列等待处理，只有前面的处理完毕了，空闲了才会执行这个事件。

SetTimeout也是一样，当调用的时候，js引擎会启动定时器timer，大约xx ms以后执行该定时事件，当定时器事件到，就把该事件放到主事件队列等待处理。