Plug FW inheritance solution makes use of the prototypal chain inheritance, which is the JavaScript native method for inheritance, as intended by its creator Brendan Eich in 1993. The solution answers to specific project goals, explained elsewhere.

In this article we want to test its implementation ([/main.js](https://github.com/wandras/js-inheritance/blob/main/main.js) file in this repository).

## Class definition and instantiation
Let's define a generic class `Person`:
```js//
var Person = new Class(function() {
    this.chromosome = "XX|XY";
    var _planet = "Earth";
    
    this.init = function() {
        this.status = "alive";
    };
    this.getSex = function() {
        if (this.chromosome === "XX") {
            return "Female";
        } else if (this.chromosome === "XY") {
            return "Male";
        }
    };
    this.getPlanet = function() {
        return _planet;
    };
    this.setPlanet = function(planet) {
        _planet = planet;
    };
});
```
The first thing to notice is the use of an `init` method, which is **triggered when an instance is created.**<br />
So we want to create an instance of the newly created class, checking some properties and methods:
```js//
var p = new Person();

p.status // "alive"
p.getSex() // undefined, no condition matched with the current value of p.chromosome
p.getPlanet() // "Earth"
```

Nothing strange here, all the properties are behaving as we would expect.
To be sure of the inheritance, we make some check:

```js//
p instanceof Class // true, Class is the super-constructor
p instanceof Person // true

p.constructor === Person // true
Person.parent === Class // true, Class super-constructor is the constructor parent
```
To clarify the last comparison, it equals _true_ as `Class` is the parent constructor of all the newly-defined classes which do not inherit from another specific parent.
<br />
More explicitly, a class may also be defined by extending the `Class` super-constructor itself:
```js//
var Person = Class.extend(function() {
    /* class body */
});
```

## Extending classes
Let's extend the `Person` class with a more specific class:

```js//
var Woman = Person.extend(function() {
    this.chromosome = 'XX';
    
    this.init = function() {
        this.parent.init();
    };
    this.setAge = function(age) {
        this.age = age;
    };
    this.getAge = function() {
        return this.age;
    };
});
```
You may have noticed that inside the `init` method it has been invoked the parent initialization: the implementation always exposes the `parent` property, a reference to the parent instance. The instantiation of a  child class never triggers the parent initialization, as it happens in other languages. So if it is needed, the parent initialization must be called explicitly.
 
Let's check how an instance of `Woman` behaves:
```js//
var w = new Woman();

w.status // "alive", it has been defined by the parent init method, expliticly invoked in Woman init method
w.getSex() // "Female", infact w.chromosome is "XX"
w.getPlanet() // "Earth" as this method is inherited and bound to the parent private member _planet

w.setAge(30) // a simple setter/getter test
w.getAge() // 30, ok
```

The `w.status` property is set by the `init` method of `Person` class, so it is bound to that scope (or closure, to be more JavaScript-specific).<br />
Again, if `this.parent.init` method was not invoked inside the `Woman` class, the `w.status` property would have been undefined, as the `status` property in `Person` is not defined elsewhere out of the `init` method.<br />
The `init` method can be invoked either within the class body or over an instance:
```js//
w.init() // called to reinitialize the object
w.parent.init() // reinitialize the parent
```
A useful application of JavaScript scope-injection is the reuse of parent initialization in the scope of the child class, within the class body:
```js//
this.parent.init.call(this) // invoke the parent initialization function in the instance scope
```
The keyword ```this``` contained in the parent initialization function will point to the child instance.


## Private members and inheritance
Regarding inherited methods encapsulating private members, it is worth noticing that they operate with private members in the scope in which they have been defined, as for any class implementation of other mainstream languages:
```js//
w.setPlanet("Venus")
w.getPlanet() // "Venus"
p.getPlanet() // "Venus" even here!
```
Why the planet returned has changed even for the instance of `Person`?

Invoking `w.setPlanet()` we are editing the private member `_planet` which resides in a closure inside the parent instance.
It happens because every constructor has a `prototype`, and every child class inherits from the prototype of the parent class.<br />
The `prototype` <u>is an object</u> referenced by the constructor, therefore any changes applied to it by instances of child classes have an effect on the instance of the parent class, even future instances:

```js//
var person2 = new Person();
person2.getPlanet() // "Venus"
```

This is **the most peculiar behaviour** of JavaScript inheritance which has no symmetry in other C-like languages with a typical OOP model.
In other C-like languages, an instance of the parent would always follow the dynamic class definition, creating a new object with attributes and methods reflecting the class structure.

It is important noticing that this behaviour is not solution-specific, it would be obtained all the same from a basic prototypal inheritance built over the `prototype` chain in JavaScript.


As done above for `Person` instance, we want to check the object type as instance of its constructor and parent constructors:
```js//
w instanceof Woman // true
w instanceof Person // true
w instanceof Class // true

w.constructor === Woman // true
Woman.parent === Person // true
Woman.parent.parent === Class // true, we walked the constructor parents chain as far as the super-constructor
```
As you may have noticed, any instance holds a reference to the parent instance. Let's do a cross check:
```js//
w.parent.constructor === Person // true
w.parent.chromosome // "XX|XY", as expected
```

## Memory allocation in the prototypal chain
One of the most important benefits of the prototypal chain used in JavaScript native inheritance is the memory allocation: inherited methods and properties are not a copy, they are the same, sharing the same memory location:
```js//
w.getPlanet === p.getPlanet // true
w.getPlanet === w.parent.getPlanet // true
```
It is reached through the native prototypal chain, so that we may inspect the `__proto__` property and the original values overridden in child classes:
```js//
w.__proto__.chromosome // "XX"
w.__proto__.__proto__.chromosome // "XX|XY"
```
The above is shown to explain how the solution works; no `__proto__` property was manually set, respecting the ECMAScript 2015 standards which deprecate its use.

## Arguments management
We want to proceed creating a `Woman` sibling class, to check if there is some promiscuity of the prototypes in their inheritance tree.<br />
To check how construction arguments are managed, we add some argument:
```js//
var Man = Person.extend(function() {
    this.chromosome = "XY";
    var _job;
    var _skillLevel;
    
    this.init = function(skillLevel, job) {
        this.wage = 0;
        _skillLevel = skillLevel;
        _job = job;
    };
    this.work = function() {
        this.status = "working";
        this.wage = 200 * _skillLevel;
    };
    this.getJob = function() {
        return _job;
    };
});
```
As you can see, arguments are passed to the initialization function, which is `init`. The constructor does not receive them.<br />
Let's see how it works:
```js//
var m = new Man(7, "bricklayer")
m.status // undefined, as no parent.init method was invoked

m.getJob() // "bricklayer"
m.wage // 0

m.work()
m.status // "working"
m.wage // 1400, correct

m.getSex() // "Male", infact m.chromosome equals "XY"
m.getPlanet() // "Venus", exactly. This method references the `Person` prototype which has been changed by the `Woman` instance with w.setPlanet()
```
Does the prototype of `Man` share something with the one of `Woman` or are they kept separate, as we would expect?
```js//
m.getAge // undefined, it belongs to Woman only and no properties are received from Woman class

m instanceof Man // true
m instanceof Woman // false
m instanceof Person // true, the parent class
m instanceof Class // true

m.constructor === Man // true
m.constructor.parent === Person // true
m.constructor.parent.parent === Class // true
```

## Class reflection
Any class may be also instantiated through the `construct` static method, which arguments received are passed to the `init` method of the instance.
```js//
var n = Man.construct(4, "student");
```
Every class receives this static method from `Class` super-constructor, as well as the `Class.extend` method, which is also shared across all classes:
```js//
Man.construct === Class.construct // true
Man.extend === Class.extend // true
```
It is particularly useful when the instance must be created programatically, passing to the constructor a variable number of arguments. In such cases, the `construct` static method may be invoked through the `Function.prototype.apply` method:
```js//
var n = Man.construct.apply(this, arguments);
```
This is not feasible natively with constructor functions, which instance is callable only through the `new` keyword.