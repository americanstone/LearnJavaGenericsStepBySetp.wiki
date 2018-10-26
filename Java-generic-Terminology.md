## notes when I was trying to understand and master java genric :) at least I tried!!
### the generic type information is not available at runtime
it is impossible
```
public foo(Consumer<T> consumer) {
   Type type = consumer.getGenericTypeParameter()
}
```

### Are There Any Situations Where Generic Type Information is Available at Runtime?
There is one situation where a generic type is available at runtime. This is when a generic type is part of the class signature like so:

```
public class CatCage implements Cage<Cat>
```
By using reflection, we get this type parameter:

```
(Class<T>) ((ParameterizedType) getClass()
  .getGenericSuperclass()).getActualTypeArguments()[0];
```
### Type 

Type is the common superinterface for all types in the Java programming language. These include raw types, parameterized types, array types, type variables and primitive types

### TypeVariable

TypeVariable is the common superinterface for type variables of kinds. A type variable is created the first time it is needed by a reflective method, as specified in this package. If a type variable t is referenced by a type (i.e, class, interface or annotation type) T, and T is declared by the nth enclosing class of T (see JLS 8.1.2), then the creation of t requires the resolution (see JVMS 5) of the ith enclosing class of T, for i = 0 to n, inclusive. Creating a type variable must not cause the creation of its bounds. Repeated creation of a type variable has no effect.


### ParameterizedType 

ParameterizedType represents a parameterized type such as Collection<String>.
A parameterized type is created the first time it is needed by a reflective method, as specified in this package. When a parameterized type p is created, the generic type declaration that p instantiates is resolved, and all type arguments of p are created recursively. See TypeVariable for details on the creation process for type variables. Repeated creation of a parameterized type has no effect.

Instances of classes that implement this interface must implement an equals() method that equates any two instances that share the same generic type declaration and have equal type parameters.


### type parameter 

```
class name<T1, T2, ..., Tn> { /* ... */ }
```

### Type Parameter and Type Argument Terminology

Many developers use the terms "type parameter" and "type argument" interchangeably, but these terms are not the same. When coding, one provides type arguments in order to create a parameterized type. Therefore, the T in Foo<T> is a type parameter and the String in Foo<String> f is a type argument. This lesson observes this definition when using these terms.

### Use bounded wildcards to increase API flexibility

```
public <T extends Shape> void addIfPretty(List<? super T> list, T shape) { … }
```
```
TreeSet(Comparator<? super E> c) 
```
This can be done by a Comparator<String>, but a Comparator<Object> will do just as well. This code allows any applicable comparator to be used.

```
public void drawAll(List<Shape> shapes) {
    for (Shape s: shapes) {
        s.draw(this);
   }
}
```

always use following wildcard with bound 

```
public void drawAll(List<? extends Shape> shapes) {
    ...
}
```

Now drawAll() will accept lists of any subclass of Shape, so we can now call it on a List<Circle> if we want


### what's the differences between Collection<?> and Collection`<T>`

you cannot just shove objects into a collection of unknown type

```
static void fromArrayToCollection(Object[] a, Collection<?> c) {
	for (Object o : a) {
		c.add(o); // compile-time error`
	}
}
```

```
static <T> void fromArrayToCollection2(T[] a, Collection<T> c) {
	for (T o : a) {
		c.add(o); // Correct
	}
}
```
### when should I use generic methods, and when should I use wildcard types?
The return type doesn't depend on the type parameter, nor does any other argument to the method (in this case, there simply is only one argument). This tells us that the type argument is being used for polymorphism; its only effect is to allow a variety of actual argument types to be used at different invocation sites. If that is the case, one should use wildcards. Wildcards are designed to support flexible subtyping, which is what we're trying to express here.
Collection libraries
```
interface Collection<E> {
    public boolean containsAll(Collection<?> c);
    public boolean addAll(Collection<? extends E> c);
}
```
We could have used generic methods here instead:
```
interface Collection<E> {
    public <T> boolean containsAll(Collection<T> c);
    public <T extends E> boolean addAll(Collection<T> c);
    // Hey, type variables can have bounds too!
}
```
1.https://docs.oracle.com/javase/tutorial/java/generics/index.html
2.https://docs.oracle.com/javase/tutorial/extra/generics/index.html

angelikalanger's generics FAQ

http://www.angelikalanger.com/GenericsFAQ/JavaGenericsFAQ.html

https://stackoverflow.com/questions/3486689/java-bounded-wildcards-or-bounded-type-parameter

* Do use bounded type parameters/wildcards, they increase flexibility of your API
* If the type requires several parameters, you have no choice but to use bounded type parameter
* if the type requires a lowerbound, you have no choice but to use bounded wildcard
* "Producers" have upperbounds, "consumers" have lowerbounds
* Do not use wildcard in return types
* You always want to use Comparable<? super T>.
* In general, if you have an API that only uses a type parameter T as an argument, its uses should take advantage of lower bounded wildcards (? super T). Conversely, if the API only returns T, you'll give your clients more flexibility by using upper bounded wildcards (? extends T).

### what is self type and how it useful
https://www.sitepoint.com/self-types-with-javas-generics/
