### 1. Use exceptions only for exceptional conditions
* The exception-based idiom is far slower than the standard one
* Not only does the exception-based loop obfuscate the purpose of the code and reduce its performance, but it’s not guaranteed to work.
* Exceptions are, as their name implies, to be used only for exceptional conditions; they should never be used for ordinary control flow.
* A well-designed API must not force its clients to use exceptions for ordinary control flow.


- - - -
### 2. Use checked exceptions for recoverable conditions and runtime exceptions for programming errors
* Java provides three kinds of throwables: checked exceptions, runtime exceptions, and errors. 
* Use checked exceptions for conditions from which the caller can reasonably be expected to recover.
* By throwing a checked exception, we force the caller to handle the exception in a catch clause or to propagate it outward. Each checked exception that a method is declared to throw is therefore a potent indication to the API user that the associated condition is a possible outcome of invoking the method.
* There are two kinds of unchecked throwables: runtime exceptions and errors. <br/>
  They are identical in their behavior: both are throwables that needn’t, and generally shouldn’t, be caught.
* Use runtime exceptions to indicate programming errors.
* If we believe a condition is likely to allow for recovery, use a checked exception; if not, use a runtime exception. If it isn’t clear whether recovery is possible, you’re probably better off using an unchecked exception.
* There is a strong convention that errors are reserved for use by the JVM to indicate resource deficiencies, invariant failures, or other conditions that make it impossible to continue execution. Given the almost universal acceptance of this convention, it’s best not to implement any new Error subclasses.
* All of the unchecked throwables we implement should subclass RuntimeException (directly or indirectly). 
* Not only shouldn’t we define Error subclasses, but with the exception of AssertionError, we shouldn’t throw them either.
* Throw checked exceptions for recoverable conditions and unchecked exceptions for programming errors. When in doubt, throw unchecked exceptions. Don’t define any throwables that are neither checked exceptions nor runtime exceptions. Provide methods on your checked exceptions to aid in recovery.


- - - -
### 3. Avoid unnecessary use of checked exceptions
* Overuse of checked exceptions in APIs can make them far less pleasant to use. 
* If a method throws checked exceptions, the code that invokes it must handle them in one or more catch blocks, or declare that it throws them and let them propagate outward. Either way, it places a burden on the user of the API. The burden increased in Java 8, <b>as methods throwing checked exceptions can’t be used directly in streams </b>
* The easiest way to eliminate a checked exception is to return an optional of the desired result type <br/>
  Instead of throwing a checked exception, the method simply returns an empty optional. <br/>
  The disadvantage of this technique is that the method can’t return any additional information detailing its inability to perform the desired computation. Exceptions, by contrast, have descriptive types, and can export methods to provide additional information.
* Checked exceptions can increase the reliability of programs; when overused, they make APIs painful to use. <br/>
  If callers won’t be able to recover from failures, throw unchecked exceptions. <br/>
  If recovery may be possible and you want to force callers to handle exceptional conditions, first consider returning an optional. Only if this would provide insufficient information in the case of failure should you throw a checked exception.


- - - -
### 4. Favor the use of standard exceptions
* Reusing standard exceptions has several benefits. <br/>
  Chief among them is that it makes your API easier to learn and use because it matches the established conventions that programmers are already familiar with. <br/>
  A close second is that programs using your API are easier to read because they aren’t cluttered with unfamiliar exceptions. <br/>
  Last (and least), fewer exception classes means a smaller memory footprint and less time spent loading classes.

* Do not reuse Exception, RuntimeException, Throwable, or Error directly. <br/>
  Treat these classes as if they were abstract  <br/>
|            Exception            |                                 Occasion for Use                              |
|:-------------------------------:|:-----------------------------------------------------------------------------:|
|    IllegalArgumentException     |                    Non-null parameter value is inappropriate                  |
|     IllegalStateException       |                Object state is inappropriate for method invocation            |
|      NullPointerException       |                     Parameter value is null where prohibited                  |
|    IndexOutOfBoundsException    |                      Index parameter value is out of range                    |
| ConcurrentModificationException | Concurrent modification of an object has been detected where it is prohibited |
|  UnsupportedOperationException  |                            Object does not support method                     |

* Also, feel free to subclass a standard exception if we want to add more detail, but remember that exceptions are serializable. That alone is reason not to write your own exception class without good reason.

* Consider the case of an object representing a deck of cards, and suppose there were a method to deal a hand from the deck that took as an argument the size of the hand. <br/>
  If the caller passed a value larger than the number of cards remaining in the deck, it could be construed as an <b>IllegalArgumentException</b> (the handSize parameter value is too high) or an <b>IllegalStateException</b> (the deck contains too few cards). Under these circumstances, the rule is to <b> throw IllegalStateException if no argument values would have worked, otherwise throw IllegalArgumentException.</b>


- - - -
### 5. Throw exceptions appropriate to the abstraction
* 