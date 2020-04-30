Object is Io's basic type. With a few exceptions to implement special behavior, every object contains Core Object in its proto graph.

Object's proto is Lobby.

## Slots

Except where noted otherwise, any control flow resulting from evaluating arguments to CFunctions passes through to the caller. Any named argument that is not provided evaluates to `nil`, and any extra arguments are ignored and not evaluated. Furthermore, "String" is used as shorthand in return values to mean an immutable Sequence with UTF-8 encoding.

* (empty string) (synonym `evalArg`) - CFunction
  - Arguments: `arg`: Object. In the original implementation of Io, if `arg` is not provided, then this raises an exception, but this implementation follows the usual convention and evaluates it to `nil` instead.
  - Description: Evaluates and returns its argument.
  - Returns: `arg`
  - Notes: As the empty string slot, this implements parentheses in operator shuffling. `(1 + 2) * 3` effectively parses as `evalArg(1 +(2)) *(3)`.
* `!=`, `<`, `<=`, `==`, `>`, `>=` - CFunctions, operators
  - Arguments: `other`: Object
  - Description: Comparison operators. Where these appear, operator shuffling makes the following message their arguments.
  - Returns: `true` or `false`, depending on the particular method and on the result of `compare`.
  - Notes: These function similarly to interpreting the result of `receiver compare(call evalArgAt(0))` to provide the usual sense of mathematical order. If the target does not have a `compare` method, then its `uniqueId` is compared to that of the evaluated argument result. (`Object compare` exists, so this should never happen directly, although that method implements the same behavior.) `compare` methods should be written so that if there is no particular order between the receiver and the argument, the order is on the `uniqueId` values instead.
* `-` - Method, an operator
  - Arguments: `v`: Object
  - Description: Performs `v negate`.
  - Returns: Result of `v negate`
  - Notes:
    + Normally this is used to implement algebraic negation, i.e. `-x` parses to `-(x)` to return the negation of `x`. Because of this approach, the unary minus operator has the same precedence as subtraction in Io, unlike in most programming languages. It's noteworthy that the lexer treats e.g. `-1` as two separate tokens, a `-` identifier and a `1` number, so `-1` parses into `-(1)` with the usual operator precedence for subtraction.
    + In the original Io implementation, this is a CFunction that takes only a Number as its argument.
* `..` - Method, an operator
  - Arguments: `v`: Object
  - Description: Concatenates the argument's `asString` to the receiver's.
  - Returns: String
* `?` - Method, passes stops, an operator
  - Arguments: `m`: Message
  - Description: Send `m` to the receiver if and only if it responds to the first message in `m`'s chain.
  - Returns: Result of evaluating `m` sent to the receiver, or `nil` if the receiver would not respond.
  - Notes: `m` will not send if the slot does exist but has `nil` as its value.
* `addTrait` - Method
  - Arguments:
    + `v`: Object
    + `res`: Map, optional
  - Description: Adds the slots from `v` to the receiver. If a slot other than `type` already exists on the receiver, then its new name is gotten from `res` instead. If it is not in `res`, then an exception is raised.
  - Returns: receiver
  - Exceptions:
    + Generic exception if `v` is not provided.
    + Generic exception if the receiver and `v` share a slot name other than `type` and there is no replacement in `res`.
    + Generic exception if a replacement in `res` is used but the mapped value is not a Sequence.
* `ancestorWithSlot` - CFunction
  - Arguments: `slot`: Sequence
  - Description: Returns the first object in the receiver's proto graph that has a slot with the given name. This does not check the receiver first, but if the receiver is in its own protos (`Lobby` is one such case), then it can be returned. The search order is otherwise the same as in `getSlot`.
  - Returns: Object with a slot named `slot`, or nil if there was none.
  - Exceptions: Generic exception if `slot` is not a Sequence.
* `ancestors` - Method
  - No (public use) arguments.
  - Description: Constructs a list of the receiver and every proto in its slot lookup chain, in the order they would be checked by `getSlot`.
  - Returns: List of self and ancestors.
  - Notes: In most places (e.g. in documentation and the sense of `ancestorWithSlot`), the "ancestors" of an object refers to the protos reachable from that object, but *not* the object itself, unless it is in its own proto graph. This method differs from that usual definition by including the receiver.
* `and` - Method, an operator
  - Arguments: `v`: Object
  - Description: Returns `v isTrue`.
  - Returns: Result of `v isTrue`
  - Notes: This is not like Python's `and`; the result is typically either `true` or `false`, not `self`.
* `appendProto` - CFunction
  - Arguments: `proto`: Object
  - Description: Appends an object to the receiver's proto list. Slot lookups will proceed into that object and its ancestors if the slot is not found among the child's previous protos.
  - Returns: receiver
* `apropos` - Method
  - Arguments: `kw`: Sequence
  - Description: For each slot on Core, if that value contains any slot whose name as lowercase contains `kw`, then print the slot and all matching slots on it.
  - Returns: `nil`
* `asBoolean` = `true`
* `asGoRepr` - CFunction
  - No arguments.
  - Description: Debug method that formats its receiver's primitive value in its Go representation, i.e. performs `fmt.Sprintf("%#v", <receiver value>)`.
  - Returns: String
* `asSimpleString` - Method
  - No arguments.
  - Description: Creates a generic string representation of the receiver of the form `"Type_0xUniqueID"`.
  - Returns: String
* `asString` - CFunction
  - No arguments.
  - Description: Creates a generic string representation of the receiver of the form `"Type_0xAddress"`.
  - Returns: String
  - Notes: As special cases, if the receiver is identically `Lobby`, `Core`, or `Core Object`, then the result uses the respective name in place of `Type`. Additionally, certain types override this behavior in ways other than providing their own `asString` methods.
* `asyncSend` (synonym `@@`, an operator) - CFunction (coreext Future)
  - Arguments: `msg`: Message (not evaluated in `asyncSend` itself). `msg` is not optional.
  - Description: Creates a new Future with a running coroutine evaluating `msg` on the receiver.
  - Returns: `nil`
  - Exceptions: Generic exception if `msg` is not provided.
  - Notes: The Future is *not* returned, so that the coroutine starting it doesn't accidentally wait on it.
* `block` - CFunction
  - Arguments:
    + `arg1`, `arg2`, ..., `argN`: Messages (not evaluated). Each `argI` message is used as the name for an argument within the block message; i.e., when activated, the block evaluates the first `N` of the activation arguments in order and assigns the result to the slot on the block locals with the respective arg name before sending the block message. All `argI` arguments to `block` are optional.
    + `msg`: Message (not evaluated until the block is activated). When the block is activated, it sends `msg` to the receiver. If not provided, the message will be one that always evaluates to `nil`.
  - Description: Creates a new Block with the given arguments and message.
  - Returns: Block
  - Notes: Unlike the result of `method`, the returned block is not marked activatable, so the result of `blk := block(1); blk` will be `blk` itself, not 1.
* `break` - CFunction
  - Arguments: `arg`: Object
  - Description: Sends a `break` control flow signal on the current coroutine, which causes message evaluation loops to exit immediately until it is caught. Looping methods check for this signal and exit, possibly prematurely. The result of any loop that exits this way is `arg`.
  - Returns: `arg`, but the returned value usually is not visible.
* `clone` - CFunction
  - No arguments.
  - Description: Creates a clone of the receiver, i.e. a new object with empty slots and the receiver in its protos. Additionally activates the `init` slot of the clone, if it exists in its lookup chain (without attempting to forward).
  - Returns: clone of the receiver
  - Notes:
    + If the receiver has a type that carries a primitive value, then the value of the clone will depend on the particular type.
    + Although `clone` itself cannot raise an exception, the `init` slot might when it is activated, which will be passed through to the caller of `clone`.
* `cloneWithoutInit` - CFunction
  - No arguments.
  - Description: Creates a clone of the receiver, as in `clone`, but does not attempt to activate its `init` slot.
  - Returns: clone of the receiver
  - Notes: Like `clone`, if the receiver has a type that carries a primitive value, then the value of the clone will depend on the particular type.
* `compare` - CFunction
  - Arguments: `other`: Object
  - Description: Implements the default order of objects based on `uniqueId` values.
  - Returns: `-1` if the receiver's numeric ID is less than that of `other`, `1` if greater, or `0` if equal.
* `contextWithSlot` - CFunction
  - Arguments: `slot`: Sequence
  - Description: Returns the first object in the receiver's usual `getSlot` order that has a slot named `slot`. This is like `ancestorWithSlot`, but it checks the receiver first.
  - Returns: Object with a slot named `slot`, or `nil` if there was none.
  - Exceptions: Generic exception if `slot` is not a Sequence.
* `continue` - CFunction
  - Arguments: `arg`: Object
  - Description: Sends a `continue` control flow signal on the current coroutine, which causes message evaluation loops to exit immediately until it is caught. Loop methods catch this signal and proceed as normal; combined with message exiting, this causes the innermost executing loop to immediately restart. If this causes the loop to cease execution, then the result of the loop method will be `arg`.
  - Returns: `arg`, but the returned value usually is not visible.
  - Notes: In the original Io implementation, `continue` does not have any evaluated arguments, and the existing loop result is used if `continue` causes the loop to exit.
* `coroDo` - Method (coreext Coroutine)
  - Arguments: `msg`: Message (special evaluation semantics)
  - Description: Delegates to `coroFor` and runs the resulting coroutine.
  - Returns: Coroutine
* `coroDoLater` - Method (coreext Coroutine)
  - Arguments: `msg`: Message (special evaluation semantics)
  - Description: Delegates to `coroWith` and runs the resulting coroutine.
  - Returns: Coroutine
  - Notes: The "later" part of the name comes from the original Io's scheduler. In iolang, the only difference between `coroDoLater` and `coroDo` is the new coroutine's `runTarget`.
* `coroFor` - Method (coreext Coroutine)
  - Arguments: `msg`: Message (special evaluation semantics)
  - Description: Creates a new coroutine with `runMessage` set to `msg` and `runLocals` and `runTarget` set to the current locals. The coroutine is not running.
  - Returns: Coroutine
  - Notes: `coroDo` delegates to this method and runs the coroutine.
* `coroWith` - Method (coreext Coroutine)
  - Arguments: `msg`: Message (special evaluation semantics)
  - Description: Creates a new coroutine with `runMessage` set to `msg`, `runLocals` set to the current locals, and `runTarget` set to the receiver. The coroutine is not running.
  - Returns: Coroutine
  - Notes: `coroDoLater` delegates to this method and runs the coroutine.
* `currentCoro` - Method (coreext Coroutine)
  - No arguments.
  - Description: Calls `Coroutine currentCoroutine`.
  - Returns: Coroutine
* `deprecatedWarning` - Method
  - Arguments: `alt`: Sequence, optional
  - Description: Prints a message stating that the calling method is deprecated. If `alt` is given, the displayed message recommends using `alt` instead.
  - Returns: receiver
  - Exceptions: Generic exception if not called from within a block.
* `do` - CFunction
  - Arguments: `msg`: Message (special evaluation semantics)
  - Description: Evaluates `msg` in the context of the receiver, meaning that each terminator (newline or semicolon) sets the receiver for the following message to be the receiver of `do`.
  - Returns: receiver
* `doMessage` - CFunction
  - Arguments:
    + `msg`: Message (as the result of evaluation)
    + `context`: Object. Optional; default is the receiver.
  - Description: Evaluates `msg` in the context of the receiver, with slot lookups occurring on `context` rather than always the receiver. Similar to `do`, but the first argument must evaluate to a Message object: `doMessage(message(foo bar))`.
  - Returns: result of evaluating `msg`
  - Exceptions: Generic exception if `msg` is not a Message object.
* `doString` - CFunction
  - Arguments:
    + `str`: Sequence
    + `label`: Sequence. Optional; default `"doString"`.
  - Description: Parses and evaluates `str` as Io code in the context of the receiver. The messages parsed from the string have the provided label.
  - Returns: result of evaluating the code parsed from `str`
  - Exceptions: Generic exception if `str` is not a Sequence, or if `label` is provided and is not a Sequence.
* `evalArgAndReturnNil` - CFunction
  - Arguments: `arg`: Object
  - Description: Evaluates its argument and returns `nil`.
  - Returns: `nil`
* `evalArgAndReturnSelf` - CFunction
  - Arguments: `arg`: Object
  - Description: Evaluates its argument and returns the receiver.
  - Returns: receiver
* `for` - CFunction
  - Arguments:
    + `slot`: Message (only name is used)
    + `start`, `stop`: Number
    + `step`: Number. Optional, default 1.
    + `msg`: Message
  - Description: Sets a counter to `start`, then performs a loop:
    + If the current counter value is strictly greater than `stop` (strictly less if `step` is less than zero), exit the loop.
    + Set the slot on the current context with name given by `slot` to the current counter value.
    + Evaluate `msg` in the current context. If the result has a break control flow signal, exit the loop. If the result has a return or a raised exception, it continues propagating (and the loop exits immediately).
    + Add `step` to the counter.
  - Returns: last evaluated result when the loop exits, or nil if nothing was evaluated.
  - Exceptions:
    + Generic exception if `start`, `stop`, or `step` (if given) is not a Number.
    + Generic exception if the number of arguments is not 4 or 5.
  - Example: `for(x, 0, 25, 5, x println)` prints 0, 5, 10, 15, 20, and 25, and returns 25 (as the result of 25 println). The `x` slot in the current context remains 25 after the loop exits.
* `foreachSlot` - CFunction
  - Arguments:
    + `key`: Message (only name is used). Optional.
    + `val`: Message (only name is used)
    + `msg`: Message
  - Description: Performs a loop in random order for each local slot on the receiver:
    + If `key` is given, set the slot on the current context with name given by `key` to the current slot's name.
    + Set the slot on the current context with name given by `val` to the current slot's value.
    + Evaluate `msg` in the current context. If the result has a break control flow signal, exit the loop. If the result has a return or a raised exception, it continues propagating (and the loop exits immediately).
  - Returns: last evaluated result when the loop exits, or nil if the receiver has no slots.
  - Exceptions: Generic exception if the number of arguments is not 2 or 3.
  - Notes: The loop operates on a copy of the object's slots at the time the loop begins. Changes to the object's slots, whether slot names or values and whether made by the loop or by another coroutine, are not visible within the loop.
  - Example: `Object clone do(x := 1; y := 2) foreachSlot(slot, value, "#{slot}: #{value}, " interpolate print)` prints either `x: 1, y: 2, ` or `y: 2, x: 1, ` (as the loop executes in random order) and returns either "x: 1, " or "y: 2, ". The `slot` and `value` slots in the current context remain set to the last values they had during the loop.
* `futureSend` (synonym `@`, an operator) - CFunction (coreext Future)
  - Arguments: `msg`: Message (not evaluated in `futureSend` itself). `msg` is not optional.
  - Description: Creates a new Future with a running coroutine evaluating `msg` on the receiver.
  - Returns: Future
  - Exceptions: Generic exception if `msg` is not provided.
* `getLocalSlot` - CFunction
  - Arguments: `slot`: Sequence
  - Description: Gets the value of the receiver's slot named `slot`, without activating the slot, and without checking the receiver's protos.
  - Returns: Object, or `nil` if there was no such slot.
  - Exceptions: Generic exception if `slot` is not a Sequence.
* `getSlot` - CFunction
  - Arguments: `slot`: Sequence
  - Description: Gets the value of the receiver's slot named `slot`, without activating the slot. If the object does not own the slot locally, its protos are checked in depth-first order without repeats. (This is the same order that the evaluator uses when sending messages.)
  - Returns: Object, or `nil` if there was no such slot.
  - Exceptions: Generic exception if `slot` is not a Sequence.
* `hasLocalSlot` - CFunction
  - Arguments: `slot`: Sequence
  - Description: Returns whether the receiver owns a slot named `slot`, without checking protos.
  - Returns: `true` or `false`
  - Exceptions: Generic exception if `slot` is not a Sequence.
* `hasSlot` - Method
  - Arguments: `slot`: Sequence
  - Description: Returns whether the receiver or its protos own a slot named `slot`.
  - Returns: `true` or `false`
  - Exceptions: Generic exception if `slot` is not a Sequence.
* `if` - CFunction
  - Arguments:
    + `condition`: Object
    + `onTrue`: Message, optional
    + `onFalse`: Message, optional
  - Description: Evaluates `condition` and activates its `asBoolean` slot. Then:
    + If the result is true: evaluates `onTrue` if it was given, otherwise returns `true`.
    + Otherwise: evaluates `onFalse` if it was given, otherwise returns `false`.
  - Returns: Result of evaluating `onTrue` or `onFalse`, as appropriate, or `true` or `false`, as appropriate.
* `ifError` = `thisContext`
* `ifNil` = `thisContext`
* `ifNilEval` = `thisContext`
* `ifNonNil` = `evalArgAndReturnSelf`
* `ifNonNilEval` = `evalArg`
* `in` - Method
  - Arguments: `l`: Object
  - Description: Evaluates `l contains(self)`.
  - Returns: Result of `l contains(self)`
* `init` = `thisContext`
* `inlineMethod` - Method
  - Arguments: `msg`: Message (not evaluated)
  - Description: Creates an activatable clone of `msg`. (Activating a slot containing an activatable message causes that message to send to the current context, rather than returning the message. It functions similarly to a method, but uses the current locals instead of getting its own, hence "inline.")
  - Returns: activatable Message
* `isActivatable` = `false`
  - Notes: If `isActivatable` is (identically) `true` and the object has an `activate` slot, then activating a slot containing that object instead activates `activate`. See `setIsActivatable`.
* `isError` = `false`
* `isIdenticalTo` - CFunction
  - Arguments: `obj`: Object
  - Description: Returns whether the receiver is the same object as `obj`, i.e. they occupy the same memory.
  - Returns: `true` or `false`
* `isKindOf` - CFunction
  - Arguments: `proto`: Object
  - Description: Returns whether the receiver is identically `proto` or contains `proto` in its ancestors.
  - Returns: `true` or `false`
* `isNil` = `false`
* `isTrue` = `true`
* `justSerialized` - Method
  - Arguments: `stream`: Object with `write` method
  - Description: Writes a serialization of the receiver into `stream`, of the form `Type clone do(slot1 := value1 ...)`. The order of the slots in the serialization is random. Typically, `serialized` should be used instead of `justSerialized` directly.
  - Returns: Result of `stream write(")\n")`.
* `lazySlot` - Method
  - Arguments:
    + `name`: Sequence, optional
    + `msg`: Message (not evaluated)
  - Description: Creates a lazy slot, which upon activation evaluates `msg` once and sets itself to the evaluated result. In the one-argument form, the result is a method which should be assigned to the lazy slot name. In the two-argument form, the lazy slot is assigned to the receiver's slot given by `name`.
  - Returns: Method in the one-argument case; `nil` in the two-argument case.
  - Notes: Multiple concurrent coroutines accessing a lazy slot before it has been evaluated might cause `msg` to be evaluated multiple times.
* `lexicalDo` - CFunction
  - Arguments: `msg`: Message (special evaluation semantics)
  - Description: Appends `thisLocalContext` to the protos of `thisContext`, evaluates `msg` in the context of `thisContext`, and then removes all instances of `thisLocalContext` from the protos of `thisContext`.
  - Returns: receiver
* `list` = `List with` - CFunction
  - Arguments: any number
  - Description: Creates a new List containing each subsequent argument evaluated.
  - Returns: List
* `loop` - CFunction
  - Arguments: `msg`: Message
  - Description: Performs a loop indefinitely. The only way to exit the loop is with `break` or `return` or by raising an exception.
  - Does not return.
* `message` - CFunction
  - Arguments: `msg`: Message
  - Description: Returns `msg` without evaluating it.
  - Returns: Message
* `method` - CFunction
  - Arguments:
    + `arg1`, `arg2`, ..., `argN`: Messages (not evaluated). Each `argI` message is used as the name for an argument within the block message; i.e., when activated, the block evaluates the first `N` of the activation arguments in order and assigns the result to the slot on the block locals with the respective arg name before sending the block message. All `argI` arguments to `method` are optional.
    + `msg`: Message (not evaluated until the block is activated). When the block is activated, it sends `msg` to the receiver. If not provided, the message will be one that always evaluates to `nil`.
  - Description: Creates a new activatable Block with the given arguments and message.
  - Returns: Block
  - Notes: Unlike the result of `block`, the returned block is marked activatable, so the result of `m := method(1); m` will be 1, not `m` itself.
* `newSlot` - Method, synonym `::=`, an assign operator
  - Arguments:
    + `slot`: Sequence
    + `value`: Object
  - Description: Creates a new slot named `slot` on the receiver, and additionally creates a setter for that slot which updates the slot value on the receiver and returns self for chaining. The setter's name is given by `"set" .. slot asCapitalized`, so e.g. `foo newSlot("bar", 0)` creates both `foo bar` and `foo setBar`.
  - Returns: `value`
* `not` = `nil`
* `or` = `true`
* `pause` - Method (coreext Coroutine)
  - No arguments.
  - Description: Calls `currentCoro pause`.
  - Returns: `currentCoro`
* `perform` - CFunction
  - Arguments:
    + `p`: Sequence or Message (as result of evaluation)
    + Any number of additional messages, only if `p` is a Sequence.
  - Description: If `p` is a Sequence, `perform` creates a new message with name `p` and arguments that are deep copies of each other argument to `perform`, then sends that new message to the receiver. If `p` is a Message, `perform` sends it to the receiver (but does not send its `next`).
  - Returns: Result of performing the message.
  - Exceptions: Generic exception if `p` is a Message and there is any other argument to `perform`.
* `performWithArgList` - CFunction
  - Arguments:
    + `name`: Sequence
    + `args`: List
  - Description: Sends to the receiver a message with name `name` and arguments that evaluate to the respective elements of `args`.
  - Returns: Result of performing the message.
* `prependProto` - CFunction
  - Arguments: `proto`: Object
  - Description: Prepends `proto` to the receiver's protos list.
  - Returns: receiver
* `proto` - Method
  - No arguments.
  - Description: Returns the receiver's first proto, or nil if it has none.
  - Returns: Object
* `protos` - CFunction
  - No arguments.
  - Description: Returns a list containing the receiver's protos.
  - Returns: List
* `raiseIfError` = `thisContext`
* `removeAllProtos` - CFunction
  - No arguments.
  - Description: Removes all protos from the receiver.
  - Returns: receiver
* `removeAllSlots` - CFunction
  - No arguments.
  - Description: Removes all slots from the receiver.
  - Returns: receiver
* `removeProto` - CFunction
  - Arguments: `proto`: Object
  - Description: Removes all instances of `proto` from the receiver's protos list.
  - Returns: receiver
* `removeSlot` - CFunction
  - Arguments: `slot`: Sequence
  - Description: Removes a single named slot from the receiver.
  - Returns: receiver
  - Notes:
    + This does not remove the slot from any ancestor (unless the object is its own ancestor).
    + This provides no indication of whether the slot existed prior to removal; e.g., this does not raise an exception if the slot did not exist.
