This page describes ways in which this implementation differs from Steve Dekorte's original C implementation of Io. As shorthand on this page, "iolang" means this implementation, and "Io" means the original implementation. (The same rule holds in most places throughout the source code as well.)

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

# Sequence

Sequence has several significant differences. The primary differences regard encoding. String literals are encoded in UTF-8 instead of ASCII. iolang uses UTF-16 and UTF-32 instead of UCS-2 and UCS-4. The Sequence methods `asUCS2` and `asUCS4` do not exist, and `setEncoding` will not accept `"ucs2"` or `"ucs4"` as an argument. iolang accepts Latin-1 as a (preferred) synonym for ASCII. There is a new `asLatin1` method analogous to `asUTF8` and friends to convert to Latin-1.

iolang's sequences generally have worse performance in both memory usage and speed of operations than Io's. Io uses type punning of the underlying data in Sequence objects for efficient conversions between item types. iolang avoids this due to stronger typing in Go, which means that converting to a new data type involves copying the entire sequence. Additionally, when converting to a larger item type, iolang will discard any bytes that don't fit into a complete element. `"abc" asMutable setItemType("uint16") size` will be 2 in Io (reading past the end of the allocated array) but 1 in iolang. (I might eventually change iolang's behavior in this regard to match Io's, zero-padding the data as needed to convert the entire buffer.)

In iolang, converting a Sequence to a string is a particularly expensive operation if the encoding is not UTF-8. Most methods that treat the Sequence as a string, including `asString` and anything that involves "characters" rather than "elements," convert to string internally. If you plan to use more than a few of the methods implemented in `sequence-string.go` (`initSequence()` in `sequence.go` organizes methods by file), it's a good idea to convert to UTF-8 as early as possible.

Some Sequence methods are not implemented. Instead of the four ordered comparison operators, iolang implements compare, which the Object implementations of `<`, `>=`, &c. use. The `translate` method is not implemented, because I can't figure out what it's supposed to do for multi-byte item types and the Io interpreter segfaults when I try it. The `cPrint` method is not implemented because it seems to be the same as `Object print`.

# No Proxies

Io implements "proxies" as objects that "become" other objects by replacing the object at the proxy's address. This is possible and (relatively) safe because Io's objects are all one C struct type, only having different method and data pointers. In iolang, every sort of object that carries some machine-level data is a distinct type, and there is no way to change an object's type or have an object of one type gain the value of another. Rather than trampolining every object pointer, iolang does not provide true proxies. This has a few consequences that hopefully won't impact programs:

- Future objects remain Future objects forever. Once the promised value is available, the Future's `Activate` method activates that instead, and its `forward` slot delegates to the value. This means that the `getSlot` method will return the Future itself, which in turn means that activatable objects (usually just methods) inside Futures can't be accessed other than to activate them. Additionally, using `getSlot("someFutureSlot") type` will always produce "Future".
- There is no FutureProxy type.
- There is no `Object become` method.

# Date

The Date methods `zone` and `convertToZone` don't exist; iolang provides `convertToLocation` using location names that Go's `time.LoadLocation` accepts (e.g. "America/New_York"), and `location` that returns either "Local" or "UTC", instead.

`cpuSecondsToRun` measures real time, not CPU time.

# Minor Differences

The differences below are unlikely to cause issues with real-world programs.

## Numeric Literals

iolang's lexer behaves differently with certain forms of numeric literals:

* Io parses `0xabcdefghi` as a single hexadecimal number with the value 0xabcdef. The `ghi` component remains in the message text, but it is ignored for the message's cachedResult. iolang parses the same text as a hexadecimal token `0xabcdef` and an identifier token `ghi`.
* Io parses `1234.` as an identifier. iolang parses it as a number with 1234 as its value.
* Io parses `1234e` as an identifier. iolang produces an error with this form.
* Io parses `1234x` as a number `1234` and an identifier `x`. iolang produces an error with this form.
