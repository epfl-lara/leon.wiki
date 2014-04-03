# Dynamic Dispatch
Dynamic dispatch is a nice extension to Leon as it increases code readability and enables support for other more complex features.

## Algebraic Data Types
Since we are working above the Z3 SMT solver, the available data-structures are quite limited. We therefore don't have much of a choice in encoding our objects as ADTs. ADTs have no concept of **this**, so we must translate dynamic dispatch to a single large match-case statement (per method) that handles the dispatching.

For example, the following program fragment
```scala
sealed abstract class List[T] {
  def size: Int
}
case class Cons[T](head: T, tail: List[T]) extends List[T] {
  def size: Int = 1 + tail.size
}
case class Nil[T]() extends List[T] {
  def size: Int = 0
}
```
  will be translated to
```scala
sealed abstract class List[T]
case class Cons[T](head: T, tail: List[T]) extends List[T]
case class Nil[T]() extends List[T]

def List.size[T](list: List[T]): Int = list match {
  case Cons(head, tail) => 1 + List.size(tail)
  case Nil() => 0
}
```
Of course this only works when the abstract class is sealed, but Z3 enforces this for ADTs in any case, so we don't lose any flexibility by requiring such a feature.

## Higher-Order Functions
We want to follow the same basic idea as in the ADT case by building a large match-case statement. This means taking all anonymous functions in the program and merging their bodies into a single function definition body and then matching on some anonymous function identifier.

The following simple program (assuming `List` type defined as above)
```scala
def map(f: Int => Int, list: List[Int]): List[Int] = list match {
  case Cons(head, tail) => Cons(f(head), map(f, tail))
  case Nil() => Nil()
}

def add1(list: List[Int]): List[Int] = map((i: Int) => i + 1, list)
```
  would be translated to
```scala
def map(f: Int => Int, list: List[Int]): List[Int] = list match {
  case Cons(head, tail) => Cons(apply(f, head), map(f, tail))
  case Nil() => Nil()
}

def add1(list: List[Int]): List[Int] = map(af1, list)

def apply(f: Int => Int, a: Int): Int = {
  if (f == af1) a + 1
  else error("Unknown function identifier " + f) // or something else...
}
```
Such a transformation remains fairly simple insofar as one must provide a different `apply` definition for each anonymous function type signature encountered in program. This could be alleviated by the introduction of the `Any` type into Leon (the splitting into multiple `apply` definitions would still need to be performed, but a different component could handle that part at a later time).

### Closure
However, when closure gets involved, things become slightly more messy. Indeed, closure requires the definition of a context variable that will be associated to the match-case inputs when performing dispatch. In order for the match-case to type check, all possible contexts must be sub-type of a general `Context` type.

If we modify the previous fragment slightly to introduce closure
```scala
def addX(x: Int, list: List[Int]): List[Int] = map((i: Int) => i + x, list)
```
  we see that our apply method must now take a context variable as input
```scala
def map(f: Context, list: List[Int): List[Int] = list match {
  case Cons(head, tail) => Cons(apply(f, head), map(f, tail))
  case Nil() => Nil()
}

def addX(x: Int, list: List[Int]): List[Int] = map(new AF1Context(x), list)

def apply(f: Context, a: Int): Int = f match {
  case AF1Context(x) => a + x
  case _ => error("Unknown context type " + f.getClass) // or something else...
}
```
Notice that we can encode the identifier of the anonymous function into the `Context` type that is given to the `apply` method to keep code simple.

Since the only sub-typing relation available in Z3 is the one found in ADTs, we have to define the `Context` type as one big ADT:
```scala
sealed abstract class Context
case class AF1Context(x: Int) extends Context
...
```

### Genericity
The astute reader will have noticed that the `map` function defined above was voluntarily restrained by making it non-generic. A more typical implementation would have the following signature:
```scala
def map[A,B](f: A => B, list: List[A]): List[B]
```

The solution presented above with the `Context` ADT cannot handle a generic `map` function since the `apply` function takes an `Int` typed parameter (whereas `list.head` has type `A`). To handle such generic typed inputs, the `Context` type must also be extended with generic type parameters, as well as the `apply` method:
```scala
sealed abstract class Context[A,B]
case class AF1Context(x: Int) extends Context[Int,Int]

def apply[A,B](f: Context[A,B], a: A): B = f match {
  case AF1Context(x) => a + x
  case _ => error("Unknown context type " + f.getClass) // or something else...
}
```
However, since our `apply` method now takes a generic input `a : A`, the line `case AF1Context(x) => a + x` no longer type checks since the `+` operator is not defined for the type `A`.

ARGH! What type parameters should AF1Context have???