
### 1. Don’t use raw types

* Using raw types can lead to exceptions at runtime, so don’t use them. They are provided only for compatibility and interoperability with legacy code that predates the introduction of generics
> <b>Some Example terms</b>

Term   | Example
:-------------: | :-------------:
Parameterized type  | List<String>
Actual type parameter  |  String 
Generic type | List<E>
Formal type parameter | E
Unbounded wildcard type | List<?>
Raw type | List 
Bounded type parameter | < E extends Number >
Recursive type bound | <T extends Comparable<T>>
Bounded wildcard type | List<? extends Number>
Generic method | static <E> List<E> asList(E[] a)
Type token | String.class


- - - -
### 2. Eliminate unchecked warnings

* Eliminate every unchecked warning that you can. If you eliminate all warnings, you are assured that your code is typesafe, which is a very good thing. It means that you won’t get a <b>ClassCastException</b> at runtime, and it increases your confidence that your program will behave as you intended.

* If you can’t eliminate a warning, but you can prove that the code that provoked the warning is typesafe, then (and only then) suppress the warning
with an <b>@SuppressWarnings("unchecked")</b> annotation.

* Always use the <b>SuppressWarnings annotation on the smallest scope possible.</b> Typically this will be a variable declaration or a very short method or constructor. <b>Never use SuppressWarnings on an entire class.</b> Doing so could mask critical warnings.

* It is <b>illegal</b> to put a SuppressWarnings annotation on the return statement, Instead, declare a local variable to hold the return value and annotate its declaration,

* Unchecked warnings are important. Don’t ignore them. Every unchecked warning represents the <b>potential for a ClassCastException at runtime.</b>


- - - -
### 3. Prefer lists to arrays
















