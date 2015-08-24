##`IDispatchQueue` interface

This interface provides a basic abstraction over a queue. It is implemented by SerialQueue, but is very easy and often very useful to create other kinds of queues linked to UI threads, other custom threads, etc so you can present your application code with a uniform interface.

###Members

`IDisposable DispatchAsync(Action action);`
Schedules the given action to run asynchronously on the queue when it is available
**Parameter**: `action`: The function to run
**Returns**: A disposable token which you can use to cancel the async action if it has not run yet.
It is always safe to dispose this token, even if the async action has already run

