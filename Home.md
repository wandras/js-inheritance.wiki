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
});
```
We create an instance of the newly created class, checking some properties and methods:
```js//
var p = new Person();

p.status // "alive"
p.getSex() // undefined, no condition matched with p.chromosome
p.getPlanet // "Earth"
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
```

As above, we want to check the object type as instance of its constructor and parent constructors:
```js//
w instanceof Woman // true
w instanceof Person // true
w instanceof Class // true
```




