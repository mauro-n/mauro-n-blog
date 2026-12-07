+++
date = '2026-12-06T15:52:54-03:00'
draft = false
title = 'Tasks in C#'
+++

### Summary, what are Tasks?

Tasks in C# represent a task that will be completed in the future. They are usually used for concurrent execution of code, for example:

```csharp
var stopwatch = new Stopwatch();
stopwatch.Start();

var t1 = Task.Run(() => Task1()); // task that takes 5 seconds
var t2 = Task.Run(() => Task2()); // task that takes 4 seconds

Task.WaitAll([t1, t2]);

stopwatch.Stop();
System.Console.WriteLine(stopwatch.Elapsed);
```

The time on the stopwatch will show 5 seconds instead of 9, because the tasks executed concurrently on different threads of the pool, and Task.WaitAll() waits for both to finish.

### Relationship between Tasks and Threads

Under the hood, the code above basically enqueues the tasks to be processed by the .net Thread Pool, where they are executed by whichever managed threads are free.

Starting a task doesn't create a new thread by default, the threads are already there.

You can request to start a task on a new thread (outside the pool), if you mark it as LongRunning:

```csharp
using System.Threading.Tasks;

var t4 = Task.Factory.StartNew(
    () => MyProcessing(), 
    TaskCreationOptions.LongRunning);
```

This is useful because it doesn't tie up the pool Threads, which stay free to process shorter Tasks.

### Scale, relationship with async/await, performance and dangers

A single thread managed by c# can process several tasks when free or when they are “awaiting”.

In a web application for example, while a method is waiting for an I/O operation like a SQL query and you use “await”, the pool thread that was processing that code execution is released to handle another request, and in this model, blocking a thread is extremely harmful because you can cause a Thread Pool Starvation, when you exhaust the threads and new ones keep being allocated to the pool, causing slowness and increasing memory consumption.

#### What exactly happens when the code hits an “await”

Consider the following code:

```csharp
public async Task<IEnumerable<Invoice>> GetInvoices() {
    var result = await Invoices.ToListAsync();
    return result;
}
```

The code represents an operation that waits for the processing done in the database (I/O). During this wait, the thread doesn't just sit there wasting resources, it is allocated to handle other requests.

The async keyword in the method declaration makes the compiler generate a state machine that stores all the method's information in an object, and on the await a continuation is registered on the task, which works like a callback function, executing what comes after the wait.

.net has threads that listen for I/O completion notifications from the operating system, and they mark the Task as complete and send the continuation to the Thread Pool queue.

### Conclusion

Tasks and the asynchronous processing mechanisms of c# are very elegant solutions to extract the most out of a machine's resources under load, and it's important to understand these concepts when scaling any kind of application.

There's still a lot to cover on this topic, like task cancellation, accessing memory shared data, task exception handling.. I'll be posting more on those topics in the future.
