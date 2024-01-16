# OOP Principles of Abstraction and Encapsulation

This lecture focuses on the first two principles of object oriented programming, namely **abstraction** and **encapsulation**.
Moreover, we shall start introducing the concept of **effect-free programming** using **immutable** objects,
as well as instilling good coding practices.

## Java: a Statically-Typed Language

Students who have been programming with Python or Javascript will be facing their first hurdle when crossing over to *strongly-typed*
languages like C or Java.
Every *variable* and *value* is associated with a *type*.

> *Q1*:
> A *value* is an evaluation of an *expression*.
> What makes up an expression?

> *Q2*:
> What are the three things we can we do to a value in a program? *A value can be...*

## Function as an Abstraction

You will realize from the start of the lecture that the course focuses very heavily on writing functions (or methods).
Our first refresher example already exemplifies this.
To solve the problem of finding the Euclidean distance between two points, you would have to first think of how to *abstract out*
(or *abstract away*) the technicalities of distance computation and provide this abstraction as a *service* to the caller of the
function.

You will need to consider the following:

- What is the *name* of the function;
- What should the caller provide as *input (together with the associated types)* to the function;
- What is the *return value (as well as type of this value)* output from the function.

Our very first solution utilizes the *data-process* model to devise a solution where the function is seen as a process that takes in data to perform the desired computation and return the result.

This could either be in the form of

```
double distanceBetween(double px, double py, double qx, double qy) { ... }
```
or
```
double distanceBetween(Point p, Point q) { ... }
```

> *Q3*: 
> What is the advantage of using the latter definition as compared to the first one?

## Object-oriented Modeling

From using the *data-process* model to formulate the solution for distance computation, we moved on to *object-oriented modeling*.

We say that an object is an *abstraction* of closely-related *data* and *behaviour*.

In terms of *data abstraction*, a `Point` abstracts away the details of how the *x* and *y* values are stored. 

In terms of *behavioural abstraction*, a `Point` abstracts away the details of how it computes the distance between itself and
another point.

> *Q4*:
> Besides `Point` and `Circle`, give another example of a class, together with the abstractions of *data* and *behaviour*.
> Think of another class with a *has-a relationship* to this first class as its data abstraction, and provide relevant
> abstractions of *behaviour*.

## Abstraction and the Abstraction Barrier

An abstraction barrier sits between a class (called the *implementer*) and the user of this class (called the *client*).
The implementer abstracts away the internal data representation, as well the detailed implementation of each function (e.g. distance
computation) from the client.
The only way that a client can communicate with the implementer is through *services* that the latter provides.
These include the way an object of the implementer can be constructed (i.e. the *constructor*) and other *instance methods* the implementer provides.

> *Q5*:
> Provide another way to represent the x- and y- coordinates of `Point`.
> Modify the `distanceTo` method so as to make use of this new representation.
> Will this affect how the client uses `Point`?


## Encapsulation

While abstraction is about hiding implementation details, *encapsulation* is the principle that restricts access.
In terms of data, the implementer should *always* restrict client access to these data.
In terms of functionality, the implementer can restrict access to certain methods, thereby not allowing the client to call these
methods. 

In line with encapsulation, restricted data should not be made accessible using getter methods, e.g. `getX()` and `getY()` in
the `Point` class.  Doing this violates the guiding principle of *Tell, Don't Ask*.

> *Q6*:
> Would getter methods still be useful in a class?
> When would `getX()` and `getY()` in the Point class be useful, and how should they rightly be defined so as not to violate
> *Tell, Don't Ask*?


## Effect-Free Programming

Before we start talking about effect-free programming, consider a `Point` object defined below:

```Java
Point p = new Point(1.0, 1.0);
Point q = p;
```

> *Q7*:
> By making modifications to the `Point` class, how do you test if *p* and *q* refer to the same point, or different points with the
> same *x* and *y* values?

As you shall see, effect-free programming is the over-arching theme of CS2030.
Our journey towards effect-free programming begins with the definition of *immutable* objects, and we achieve this by making object properties `private final`.

> *Q8*:
> In the context of effect-free programming, does it matter if *q* and *p* point to the same point or different points?

## Top-Down Design vs Bottom-Up Implementation

*Top-down design* involves breaking a large-scale problem into smaller, manageable sub-problems, which are in turn broken down into yet smaller sub-problems, until we attain the smallest constituents.

*Bottom-up implementation and testing* starts with the smallest constituents, having them individually implemented and tested,
before going up to the larger problems that depends on the solutions to these constituents.
This is also known as *incremental* development and testing.

> *Q9*:
> Give an example of an interesting problem with a OOP solution that requires top-down design, and bottom up implementation.

## Java API:

You have been exposed to the `sqrt` method of the `Math` class and the `add` method from the `Math` class.

> *Q10*:
> What is the difference between the specifications of the `Math` and `ArrayList`, apart from the different methods?
> How should the methods from these two classes be called?
