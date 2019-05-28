This page describes ways in which this implementation differs from Steve Dekorte's original C implementation of Io. As shorthand, "iolang" means this implementation, and "Io" means the original implementation. (The same rule holds in most places throughout the source code.)

# Concurrency

Io has three different implementations for the scheduler: Fibers on Windows, ucontext on supported UNIX-derived operating systems, and setjmp everywhere else - none of which are parallel. iolang uses goroutines, leveraging the built-in scheduler in the Go runtime, and true parallelism is allowed. This leads to probably the most significant differences in programming between the two.

In Io, only one coroutine is executing at a time, which means that every other coroutine is yielding. This means that the `Scheduler yieldingCoros` list contains every coroutine other than the current one. One Io programming pattern involves using the size of that list to implement a wait group, yielding until it is smaller than a chosen size.

In iolang, because there is no way to determine which goroutines are currently executing, and because there may be any number of them executing in parallel, all coroutines are considered to be constantly executing unless they explicitly wait on another coroutine (e.g. by requesting the value of a Future). `Scheduler yieldingCoros` is not a list; instead, it is a Scheduler CFunction which scans through all active coroutines to find those which are waiting on another. In a highly concurrent program, this can become an expensive operation. More importantly, it doesn't give the same information, as most coroutines probably won't appear in the list.

Programs which depend on the single-execution behavior of Io by using `Scheduler yieldingCoros` (or `Coroutine yieldingCoros`) to wait on other coroutines will misbehave in iolang. Any new methods to manipulate the scheduler in Io by modifying `yieldingCoros` will fail in iolang, because in iolang, `yieldingCoros` is a CFunction that constructs a list.

The possibility of parallelism in iolang can also result in race conditions. iolang synchronizes accesses to the slots and protos of every object, but mutable values (lists, maps, &c.) are not synchronized. It seems unlikely that I will make them implicitly synchronized. (I tried it at first and found I couldn't avoid deadlocks.) There are no synchronization objects available yet. Once they do exist, all uses of them will be incompatible with Io.

# Control Flow and Exceptions

In Io, each coroutine has a "stop status" attribute which the message evaluation loop checks between every message. If the stop status is anything other than normal, then the evaluator returns. CFunctions can inspect the stop status to implement the different types of control flow - e.g. a loop might resume upon encountering a continue status or exit for a break status. Stop statuses correspond to real objects, and blocks can set and inspect each other's stop statuses remotely.

Exceptions are a separate coroutine attribute. Once an exception is set, the coroutine immediately aborts to its parent. `Object try` is a Block that creates a new coroutine to run a message, waits on it, then checks whether it exited due to an exception.

In iolang, a Stop is a pseudo-object that might be returned from a message evaluation instead of a "real" result. Stops implement `iolang.Interface`, but their Interface methods panic. The evaluator checks each activation and returns if it was a stop. For `continue`, `break`, and `return`, there isn't much difference in behavior. However, exceptions (as well as yielding, pausing, and resuming coroutines) are also implemented as Stops. `Object try` is a CFunction that simply runs its argument message and converts an ExceptionStop to the wrapped exception.

There are a few implications of this difference for relatively low-level code. Blocks cannot use each other's stop statuses directly, so anything which used the `stopStatus` method will fail. Methods like `Object switch` that appear transparent to control flow by using `call relayStopStatus` need to be restructured so that the method itself can be set to pass through control flow with `Block setPassStops(true)`. For example, Io's implementation of the `?` operator, which executes a message if and only if there is a slot on the target that will respond to it, is:

```Io
method(
    m := call argAt(0)
    if(self getSlot(m name) != nil,
        call relayStopStatus(m doInContext(self, call sender))
    ,
        nil
    )
)
```

iolang's `?` operator is instead defined as:

```Io
method(
    m := call argAt(0)
    self getSlot(m name) ifNonNilEval(m doInContext(self, call sender))
) setPassStops(true)
```

Functionally, the only difference between the implementations is that Io explicitly passes the stop status of evaluating `m` and iolang does so implicitly as a property of the method itself.

One other potential (though unlikely) issue is that most CFunctions in iolang consume `continue` and `break` stops. This means that uses of those methods in unusual places like the condition of an `if` or inside top-level parentheses (the Object slot with the empty string as its name) will cause them to be ignored. This behavior is likely to change to match Io's, however.