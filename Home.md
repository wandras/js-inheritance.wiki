Let's create a generic class:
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
We create an instance of the newly created class, checking some properties and methods:
```js//
var p = new Person();

p.status // "alive"
p.getSex() // undefined, no condition matched with p.chromosome
p.getPlanet() // "Earth"
```

Nothing strange here, all the properties are behaving as we would expect.
To be sure of the inheritance, we may do some check:

```js//
p instanceof Class // true, Class is the super-constructor
p instanceof Person // true
p.constructor === Person // true
Person.parent === Class // true, Class super-constructor is the constructor parent
```
To clarify last comparison, it is true as Class is the constructor parent of all the newly-defined classes which do not inherit from a specific parent.
<br />
More explicitly, a class may also be defined by extending the Class super-constructor itself:
```js//
var Person = Class.extend(function() {
    /* code here... */
});
```

Let's extend the Person class with a more specific class:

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
Let's check how an instance of Woman behaves:
```js//
var w = new Woman();

w.status // "alive", it has been defined by the parent init method, expliticly invoked in Woman init method
w.getSex() // "Female", and infact w.chromosome is "XX"
w.getPlanet() // "Earth" as this method is inherited and bound to the parent private member _planet

w.setAge(30) // a simple setter/getter test
w.getAge() // 30
```

Regarding inherited method with encapsulation of private members, it is useful noticing that they operate with the private members in the scope they have been defined, as for any class implementation of mainstream languages:
```js//
w.setPlanet('Venus')
w.getPlanet() // "Venus"
p.getPlanet() // "Venus" even here!
```
The `w.status` property is set by the `init` method of `Person` class, so it is bound to that scope (or closure, to be more JavaScript-specific).<br />
Again, if `parent.init` method was not invoked by the child class, the `w.status` property would have returned undefined, as no `status` property in `Person` is set out of the `init` method.

As done above for `Person` instance, we want to check the object type as instance of its constructor and parent constructors:
```js//
w instanceof Woman // true
w instanceof Person // true
w instanceof Class // true

w.constructor === Woman // true
Woman.parent === Person // true
Woman.parent.parent === Class // true, we walked the constructor parents chain as far as the super-constructor
```
As you may have noticed, any instance holds a reference to the parent instance. So we may do a cross check:
```js//
w.parent.constructor === Person // true
w.parent.chromosome // "XX|XY", as expected
```

One of the most important benefits of the prototypal chain used in JavaScript native inheritance is the memory allocation: inherited methods and properties are not a copy, they are the same and share the same memory location:
```js//
w.getPlanet === p.getPlanet // true
w.getPlanet === w.parent.getPlanet // true
```
It is reached through the native prototypal chain, so that we may check the `__proto__` property and the original values overridden in child classes:
```js//
w.__proto__.chromosome // "XX"
w.__proto__.__proto__.chromosome // "XX|XY"
```
In the implementation of the solution, no `__proto__` property was manually set, so it would be considered safe for browsers retro-compatibility, even if it was not a project constraint.

We want to proceed with a `Woman` sister class, to check if there is some promiscuity of the prototypes in their inheritance:
```js//
var Man = Person.extend(function() {
    this.chromosome = "XY";
    
    this.init = function() {
        this.
    };
});
```