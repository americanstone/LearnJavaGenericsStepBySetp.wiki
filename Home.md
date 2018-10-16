Welcome to the LearnJavaGenericsStepBySetp wiki!

understand some basic java generic Terminology

Type - Type is the common superinterface for all types in the Java programming language. These include raw types, parameterized types, array types, type variables and primitive types

TypeVariable - TypeVariable is the common superinterface for type variables of kinds. A type variable is created the first time it is needed by a reflective method, as specified in this package. If a type variable t is referenced by a type (i.e, class, interface or annotation type) T, and T is declared by the nth enclosing class of T (see JLS 8.1.2), then the creation of t requires the resolution (see JVMS 5) of the ith enclosing class of T, for i = 0 to n, inclusive. Creating a type variable must not cause the creation of its bounds. Repeated creation of a type variable has no effect.


ParameterizedType - ParameterizedType represents a parameterized type such as Collection<String>.
A parameterized type is created the first time it is needed by a reflective method, as specified in this package. When a parameterized type p is created, the generic type declaration that p instantiates is resolved, and all type arguments of p are created recursively. See TypeVariable for details on the creation process for type variables. Repeated creation of a parameterized type has no effect.

Instances of classes that implement this interface must implement an equals() method that equates any two instances that share the same generic type declaration and have equal type parameters.


type parameter 

class name<T1, T2, ..., Tn> { /* ... */ }

Type Parameter and Type Argument Terminology:

 Many developers use the terms "type parameter" and "type argument" interchangeably, but these terms are not the same. When coding, one provides type arguments in order to create a parameterized type. Therefore, the T in Foo<T> is a type parameter and the String in Foo<String> f is a type argument. This lesson observes this definition when using these terms.

Quotes from Effective Java 2nd Edition, Item 28: Use bounded wildcards to increase API flexibility:

public <T extends Shape> void addIfPretty(List<? super T> list, T shape) { … }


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

public void drawAll(List<Shape> shapes) {
    for (Shape s: shapes) {
        s.draw(this);
   }
}
always use following wildcard with bound 
Now drawAll() will accept lists of any subclass of Shape, so we can now call it on a List<Circle> if we want
public void drawAll(List<? extends Shape> shapes) {
    ...
}