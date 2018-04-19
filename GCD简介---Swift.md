### 串行队列
系统为串行队列一般只分配一个线程（也有特例，下一章任务特性部分有解释），队列中如果有任务正在执行时，是不允许队列中的其他任务插队的（即暂停当前任务，转而执行其他任务），这个特性也可以理解为：串行队列中执行任务的线程不允许被当前队列中的任务阻塞（此时会死锁），但可以被别的队列任务阻塞。

创建时指定 label 便于调试，一般使用 Bundle Identifier 类似的命名方式：

```
let queue = DispatchQueue(label: "com.xxx.xxx.queueName")
```

### 并行队列
系统会为并行队列至少分配一个线程，线程允许被任何队列的任务阻塞。
```
let queue = DispatchQueue(label: "com.xxx.xxx.queueName", attributes: .concurrent)
```

在我们手动创建队列之前，系统已经帮我们创建好了 6 条队列，1 条系统主队列（串行），5 条全局并发队列（不同优先级），它们是我们创建的所有队列的最终目标队列（后面会解释），这 6 个队列负责所有队列的线程调度。

### 系统主队列
主队列是一个串行队列，它主要处理 UI 相关任务，也可以处理其他类型任务，但为了性能考虑，尽量让主队列执行 UI 相关或少量不耗时间和资源的操作。它通过类属性获取：
```
let mainQueue = DispatchQueue.main
```

### 系统全局并发队列
全局并发队列，存在 5 个不同的 QoS 级别，可以使用默认优先级，也可以单独指定：
```
let globalQueue = DispatchQueue.global() //  qos: .default
let globalQueue = DispatchQueue.global(qos: .background) // 后台运行级别
```

同步任务
特性：任务一经提交就会阻塞当前线程（当前线程可以理解为下方代码示例中执行 sync 方法所在的线程 thread0），并请求队列立即安排其执行，执行任务的线程 thread1 默认等于 thread0，即同步任务直接在当前线程运行，任务完成后恢复线程原任务。

任务提交方式如下：
```
// current thread - thread0
queue.sync {
    // current thread - thread1 == thread0
    // do something
}
```

1. 队列中如果没有任务在执行，那么提交同步任务后，将立即执行该任务，并阻塞线程 thread0，任务完成后再恢复线程 thread0 中被阻塞的任务。
2. 如果串行队列中有任务在执行，如果该任务又向该队列提交了一个同步任务，将会立即发生死锁。
3. 如果并行队列中有任务在执行，如果该任务又向该队列提交了一个同步任务，那么当前线程会转而执行新的同步任务，结束后再回到原任务。
4. 如果队列中有任务在执行，如果该任务向另一个队列提交了一个同步任务，那么当前线程会转而执行新的同步任务，结束后再回到原任务

### 异步任务
特性：任务提交后不会阻塞当前线程，会由队列安排另一个线程执行。

任务提交方式如下：
```
// current thread - thread0
queue.async {
    // current thread - thread1 != thread0
    // do something
}
```
串行队列并不是只能运行一个线程。串行队列同一时间只会运行一个线程，只有碰到异步任务时，才会使用不同于当前的线程，但都是按时间顺序执行，只有前一个任务完成了，才会执行下一个任务。

* 串行队列同一时间只会使用同一线程、运行同一任务，并严格按照任务顺序执行。
* 并行队列同一时间可以使用多个线程、运行多个任务，执行顺序不分先后。
* 同步任务会阻塞当前线程，并在当前线程执行。
* 异步任务不会阻塞当前线程，并在与当前线程不同的线程执行。
* 如何避免死锁：不要在串行或主队列中嵌套执行同步任务。

### 栅栏任务

栅栏任务的主要特性是可以对队列中的任务进行阻隔，执行栅栏任务时，它会先等待队列中已有的任务全部执行完成，然后它再执行，在它之后加入的任务也必须等栅栏任务执行完后才能执行。

这个特性更适合并行队列，而且对栅栏任务使用同步或异步方法效果都相同。

创建方式，先创建 WorkItem，标记为：barrier，再添加至队列中：
```
let queue = DispatchQueue(label: "queueName", attributes: .concurrent)
let task = DispatchWorkItem(flags: .barrier) {
    // do something
}
queue.async(execute: task)
queue.sync(execute: task) // 与 async 效果一样
```

### 迭代任务
并行队列利用多个线程执行任务，可以提高程序执行的效率。而迭代任务可以更高效地利用多核性能，它可以利用 CPU 当前所有可用线程进行计算（任务小也可能只用一个线程）。如果一个任务可以分解为多个相似但独立的子任务，那么迭代任务是提高性能最适合的选择。

使用 concurrentPerform 方法执行迭代任务，迭代任务的后续任务需要等待它执行完成才会继续。本方法类似于 Objc 中的 dispatch_apply 方法，创建方式如下：
```
DispatchQueue.concurrentPerform(iterations: 10) {(index) -> Void in // 10 为迭代次数，可修改。
    // do something
}
```

迭代任务可以单独执行，也可以放在指定的队列中：
```
let queue = DispatchQueue.global() // 全局并发队列
queue.async {
    DispatchQueue.concurrentPerform(iterations: 100) {(index) -> Void in
        // do something
    }
    //可以转至主线程执行其他任务
    DispatchQueue.main.async {
        // do something
    }
}
```

