### `public class SerialQueue : IDispatchQueue`

This class is the main purpose of the library. It represents a serial queue which will run all it's callbacks sequentially and safely (like a thread) but whose execution actually is performed on the OS threadpool.

##### `SerialQueue()`

This is the default constructor. It creates a serial queue backed by the default implementation of IThreadPool which just puts things into the CLR threadpool by calling `Task.Run`. This is usually what you want

##### `SerialQueue(IThreadPool threadpool)`

Constructor which allows you to specify a custom threadpool implementation for advanced scenarios. See `IThreadPool`

##### `event EventHandler<UnhandledExceptionEventArgs> UnhandledException`

This event is raised whenever an asynchronous callback function (via `DispatchAsync` or `DispatchAfter`) throws an unhandled exception

##### `IDisposable DispatchAsync(Action action)`

Schedules the given action to run asynchronously on the queue when it is available

**Parameter** `action`: The function to run  
**Returns** A disposable token which you can use to cancel the async action if it has not run yet.
It is always safe to dispose this token, even if the async action has already run

##### `void DispatchSync(Action action)`

Runs the given action on the queue.  
Blocks until the action is fully complete.  

If the queue is not currently busy processing asynchronous actions (a very common state), this should have the same performance characteristics as a simple lock, so it is often nice and convenient.  
The `SerialQueue` guarantees the `action` will run on the calling thread (it will NOT thread-jump).  
Other implementations of IDispatchQueue reserve the right to run the action on a different thread (e.g WPF Dispatcher)

**Parameter** `action`: The function to run  

##### `IDisposable DispatchAfter(TimeSpan dueTime, Action action)`

Schedules the given action to run asynchronously on the queue after dueTime.  
The function is not guaranteed to run at dueTime as the queue may be busy, it will run when next able.

**Parameter** `dueTime`: Delay before running the action  
**Parameter** `action": The function to run  
**Returns** A disposable token which you can use to cancel the async action if it has not run yet.  
It is always safe to dispose this token, even if the async action has already run</returns>

##### `void VerifyQueue()`

Checks whether the currently-executing function is on this queue, and throw an OperationInvalidException if it is not

### `public static class IDispatchQueueExtensions`

Provides useful extension methods for working with `IDispatchQueue`

##### `public static T DispatchSync<T>(this IDispatchQueue queue, Func<T> func)`

`DispatchSync` is nice, but it's pretty common to want to return the value of the function you're dispatching. This convenience method lets you do that in a single line:

    var result = m_queue.DispatchSync(() => m_items.Count);

### `public interface IDispatchQueue : IDisposable`

The `SerialQueue` class implements the `IDispatchQueue` interface, which provides a basic abstraction over a queue. It is often very useful to create other kinds of queues linked to UI threads, other custom threads, etc so you can present your application code with a uniform interface by using the IDispatchQueue interface rather than a `SerialQueue` directly. For example, I have often used a `DispatcherQueue` in WPF apps, which is an implementation of `IDispatchQueue` that just forwards methods to the [WPF Dispatcher](https://msdn.microsoft.com/en-us/library/system.windows.threading.dispatcher(v=vs.110).aspx) (representing the UI thread).

The `IDispatchQueue` interface requires these methods, which should behave in a similar fashion to the SerialQueue

* `IDisposable DispatchAsync(Action action)`
* `void DispatchSync(Action action)`
* `IDisposable DispatchAfter(TimeSpan dueTime, Action action)`
* `void VerifyQueue()`

You may chose not to implement some of these methods (e.g. `VerifyQueue`) if you never need them

### `IThreadPool` Interface

The SerialQueue abstracts the underlying threadpool with this interface. It is intended to support unit testing as well as advanced behaviour. For example, if you do not wish your serial queues to post callbacks to the built in .NET threadpool, and would rather use a custom threadpool, you can achieve this using a custom implementation of `IThreadPool`

You might want to do this if, for example you post a lot of long-running operations to your serial queues (the default CLR threadpool doesn't deal with lots of long-running operations very well) or if you wish to limit the amount of things that run in parallel (The default CLR threadpool will use all the cores in your machine, you might wish to limit that to say 1 or 2 underlying OS threads)

##### `void QueueWorkItem(Action action)`

The serial queue uses this to post an async action to the threadpool

**Parameter** `action`: The function to run. Note this function will be an internal SerialQueue worker function, not a direct user-supplied function

##### `IDisposable Schedule(TimeSpan dueTime, Action action)`

The serial queue uses this to create a timer. The timer doesn't have to be related to the the threadpool, it is only in the `IThreadPool` interface so the queue can have one dependency rather than 2.

**Parameter** `dueTime`: When the timer should fire  
**Parameter** `action`: The function to run after the timer elapses  
**Returns** A disposable token to cancel the timer

If you are creating your own implementation of `IThreadPool` and don't need any custom timer behaviour, please just use the default implementation which is:

    public IDisposable Schedule(TimeSpan dueTime, Action action)
    { return new Timer(_ => action(), null, dueTime, TimeSpan.FromMilliseconds(-1)); }
