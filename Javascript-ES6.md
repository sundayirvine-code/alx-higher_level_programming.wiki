ECMAScript 2015 was the second major revision to JavaScript. It is also known as ECMAScript 6 or ES6.  
### New Features in ES6
- [Let Keyword](#let-keyword)
- [Const Keyword](#const-keyword)
- [Arrow Functions](#arrow-functions)
- [The `...` Spread Operator](#spread-operator)
- For/ of 
- Map Objects
- set Objects
- Classes
- Promises
- Symbol
- Default Parameters

#### Let Keyword
The let keyword allows you to declare a variable with block scope. Before ES6 (2015), JavaScript had `Global Scope` and `Function Scope`. With let, Variables declared inside a `{ }` block cannot be accessed from outside the block   
```JavaScript
var x = 10;
// Here x is 10
{
  let x = 2;
  // Here x is 2
}
// Here x is 10
```
Variables defined with let cannot be Redeclared in the same block. Redeclaring a variable inside a block will not redeclare the variable outside the block:
```JavaScript
let x = 10;
// Here x is 10

{
let x = 2;
// Here x is 2
}

// Here x is 10
```
Variables defined with let must be Declared before use. Variables defined with let are also hoisted to the top of the block, but not initialized. This means that using a let variable before it is declared will result in a `ReferenceError`:

#### Const Keyword
JavaScript const variables must be assigned a value when they are declared
```JavaScript
const PI = 3.14159265359;
```
Variables defined with const cannot be Redeclared in the same scope. Redeclaring an existing var or let variable to const, in the same scope, is not allowed:
```JavaScript
var x = 2;     // Allowed
const x = 2;   // Not allowed

{
let x = 2;     // Allowed
const x = 2;   // Not allowed
}

{
const x = 2;   // Allowed
const x = 2;   // Not allowed
x = 2;         // Not allowed
var x = 2;     // Not allowed
let x = 2;     // Not allowed
}
```
Variables defined with const cannot be Reassigned 
```JavaScript
const PI = 3.141592653589793;
PI = 3.14;      // This will give an error
PI = PI + 10;   // This will also give an error
``` 
Variables defined with const have Block Scope. Redeclaring a variable with const, in another scope, or in another block, is allowed: 
```JavaScript
const x = 10;
// Here x is 10

{
const x = 2;
// Here x is 2
}

// Here x is 10
```
Always declare a variable with const when you know that the value should not be changed. Use const when you declare:  
- A new Array
- A new Object
- A new Function
- A new RegExp  

For objects an arrays, the const keyword defines a constant reference to a value. Because of this, you can change the elements of a constant array and the properties of a constant object.
```JavaScript
// You can create a constant array:
const cars = ["Saab", "Volvo", "BMW"];

// You can change an element:
cars[0] = "Toyota";

// You can add an element:
cars.push("Audi");

//But you can NOT reassign the array
cars = ["Toyota", "Volvo", "Audi"];    // ERROR
```
```JavaScript
// You can create a const object:
const car = {type:"Fiat", model:"500", color:"white"};

// You can change a property:
car.color = "red";

// You can add a property:
car.owner = "Johnson";

// But you can NOT reassign the object
car = {type:"Volvo", model:"EX60", color:"red"};    // ERROR
```
Variables defined with const are also hoisted to the top, but not initialized.
Meaning: Using a const variable before it is declared will result in a `ReferenceError`
```JavaScript
alert (carName);
const carName = "Volvo";
```  

#### Arrow Functions
Arrow functions allows a short syntax for writing function expressions.  
You don't need the `function` keyword, the `return` keyword, and the curly brackets.  
If you have parameters, you pass them inside the parentheses:
```JavaScript
// ES5
var x = function(x, y) {
   return x * y;
}

// ES6
const x = (x, y) => x * y;
```
Arrow functions do not have their own this. They are not well suited for defining object methods.  
Arrow functions are not hoisted. They must be defined before they are used.  
Using const is safer than using var, because a function expression is always a constant value.  
You can only omit the return keyword and the curly brackets if the function is a single statement. Because of this, it might be a good habit to always keep them:
```JavaScript
const x = (x, y) => { return x * y };
```
In fact, if you have only one parameter, you can skip the parentheses as well
```JavaScript
let hello = val => "Hello " + val;
``` 

In regular functions the `this` keyword represented the object that called the function, which could be the window, the document, a button or whatever. With arrow functions the `this` keyword always represents the object that defined the arrow function. With an arrow function this represents the owner of the function.  
```HTML
<button id="btn">Click Me!</button>

<p id="demo"></p>

<script>
let hello = "";

hello = function() {
  document.getElementById("demo").innerHTML += this;
}

//The window object calls the function:
window.addEventListener("load", hello);

//A button object calls the function:
document.getElementById("btn").addEventListener("click", hello);
</script>
```
returns two different objects (window and button)

```HTML
<button id="btn">Click Me!</button>

<p id="demo"></p>

<script>
let hello = "";

hello = () => {
  document.getElementById("demo").innerHTML += this;
}

//The window object calls the function:
window.addEventListener("load", hello);

//A button object calls the function:
document.getElementById("btn").addEventListener("click", hello);
</script>
```
returns the window object twice, because the window object is the "owner" of the function.

#### Spread Operator
The ... operator expands an iterable (like an array) into more elements:
```JavaScript
const q1 = ["Jan", "Feb", "Mar"];
const q2 = ["Apr", "May", "Jun"];
const q3 = ["Jul", "Aug", "Sep"];
const q4 = ["Oct", "Nov", "May"];

const year = [...q1, ...q2, ...q3, ...q4];
console.log(year)
// ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun', 'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'May']

const numbers = [23,55,21,87,56];
let maxValue = Math.max(...numbers);
console.log(maxValue)
//87
```