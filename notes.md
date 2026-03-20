types of website
 static
  store set of content

  dynamic
   content update according to your configure

  w3c-world wide web
  website is a collection of webpages

  how to chosse one or two
   1.based on the useage & requi
   2.backend changes updated data
   3.based on the content
   4.based on the response you get
   5.based o the server config
   7.user friendly -- anyone can use== ux

website  server   backend






media query

// `@media` is a CSS at-rule that is used to apply styles based on specific conditions, such as the
// size of the viewport or the device being used to view the webpage. It allows you to create
// responsive designs that adapt to different screen sizes and devices.
'@media'


<table>

tr

thead

td

form controls:
1.button
2.checkbox
3.radiio button
4.search
5.date
6.time
7.text

align-item:flex-start;


save fn
update fn
delete fn

cmd
create
read
update
delete


cookies(4kb):
cookies are small text files stored in your browser by website you visit.they help websites remember information about you between visits

cokies= user identity and authentication between browser and server

web Storage (5mb)
web storage= frontend application state & user preferences

1.local storage
2.session storage

local
1.local storage is a web storage feature that allows websites to store data in the browser with no expiration time.

2.this mean that the remains available even after the user closes ans reopens the browser or the system is restarted.

3.ti is typically used to save the long-term data such as user perferences,theme, or login tokens

session storage
1.session storage is also a browser -based storage method,but it only store data for the duration of a single browser tab session
2.once the tab is closed. all session storage data is automatically deleted.
3.it is usefull for storing temporary data like form inputs or navigation steps thst dont need to persist beyond the current session,tabs- each tab has it own session.

Git:(tool)
git is the distributed version control system thst helps you track changes in your code, save different version of your projects, and work with
others without overwritting each other work. it allow you to create branches, expriment safely and easily go back to older version whenever needed.

Git -> tool for version control(local machine),

github -> website(by microsoft) to store & manage git reposiories online.

Git Code Commit

push=upload
pop= delete
pull = download

Fundamental commands

1.get init - initialize a remote repo

2.git add - add files to staging

3.git commit - save changes to local repo

4.git status - show files changes

5.git clone - copy a remoote repo

6.git push - upload commits to remote

7.git pull - download and merge from remote

8.get branch - show branches

9.git checkout - swtich branches

10.git remote -v-show connnected remote repo




JS

javascript is a programming language used to make webpages interactive and dynamic.
its works mainly in the web browser and is one of the core technologies of the web.



Js syntax symbols:
1.[]
Array
2.{}
Object
3.()
Function
4.[{}]
arrat of object


Javascript three way to declare variable:

let=block scoped variable
var= function scoped variable (old method)
const= block scoped constant variable

scope:
      the area in a program where a variable can be accessed or used in a program.

1. let (block scope)
let is a block-scoped variable.

It can only be accessed inside the block {} where it is declared.

Block include:
-if
-for
-while
-functions

example:
 if (true) {
    let a = 10;
    console.log(a); // 10
}

console.log(a); // Error

2. -var (function scope)
A variable declared using a var is available througtout the entire function in which is declared.

var does not follow block {} scope. //impor
it  ignore if, for, and while blocks and can be accessed outside them.
    
    if (true) {
    var b = 20;
}

console.log(b); // 20

 even though b is inside if, it can be accessed outside because var ignores block scope.  
     

     if (true) {
    var b = 20;
    console.log(b);
}

ooutput:20

3.--const (constant & block scope)
Const is also block scoped like let.

the value of a const variable cannot be reassigned after it is created.

Example:
const c= 30;
c=40; //error

but objects /arrays inside const can still be modified.

Example:
const arr = [1,2,3];
arr.push(4); // allowed


debugging:
console.log(variable)

print statement in document page:
document.write(variable);


JS hosting
a variable can be accessed without being defined,
to avoid hositing we use //use strict

Hoisting means JavaScript moves variable and function declarations to the top of their scope before execution.
Because pf hoisting , sometimes a variable can be accessed before it is defined.

Example:
console.log(a);
var a = 10;

output:undefined
beacause here var,let,const are not declared

USE STRICT:
It is used to enforce strict rules in javsscript amd avoid bad codimg practices.

Example:
"use strict";

x = 10; // Error

Without strict mode:

example:
x = 10;
console.log(x); // works but bad practice

output;
With strict mode:
ReferenceError: x is not defined



data types in js

1.Primitive
2.non-primitive


1.Primitive data types

a.string: texual data
b.Number: Integers, floating-point numbers
c.Boolean :Logical values (true or false)
d.undefined: varible declared with no value assigned

string=""

Boolean = true / false( 1/0)

number = 123

undefined= let x;
           console.log(x);



2.NOn-primitive data types


a.Object:key-value pairs.{}
b.Array: Indexed collection.[]
c.Function: Reusable blocks of code.()


object: let user={
   name:"john",
   age:25                here name,age is key, value pair
};   


arrray: let nums=[10,20,30]

function : function greet(){
   console.log("hello");
}

FUNCTION:
  * function in javscript is the block of code designed to perform  specific task

   * it runs only when it called invoked

syntax:
     function functionName(){
        //code to execute
     }

Example:
     
     function greet(){
        console.log("hello pavithra")  ;     
     }
     greet();

arrow function:
     Arrow function is a short and modern way to write function in javascript
     it uses the arrow symbol =>

syntax:
 (parameters)=>{
    /code
 }


Normal function:
 function add(a,b){
    return a+b;

 }

arrow function:
 let add=(a,b)=>{
    return a+b;
     }

short arrow function:

if there is only one line you can write it shorter.

let add=(a,b)=> a+b;
console.log(add(5,3));


Array Methods

1.length
2.push
3.pop
4.shift
5.unshift
6.concact
7.filter
8.map
9.sort



Date - 4th march 2026

1. push() - Adds an item to the end of an array
2. pop() - Removes an item from the end
3. Unshift - Adds an item to the beginnning
4. shift() - Removes an item from the beginning
5. splice() - Adds/Removes elements (modifies original)
6. reverse() - Reverses the array
7. sort() - Sorts array (alphabetically by default)
8. slice() - Copies a portion of the array (does NOT change original)
9. find() - Returns the first element that matches the condition
10. findIndex() - Same as find() , but returns index instead of value
11. filter() - Returns new array with only the elements that match the condition
12. includes() - Checks if a value exists
13. map() - creates a new array by modifying each elements.it is mostly used in various things like angularjs,react
14. concat() - 

push() - add an item to the end of the array.
example:
let arr = [1,2,3];
arr.push(4);

output:
[1,2,3,4]


pop()- removes an item from the end

example:
let arr = [1,2,3];
arr.pop();

output:
[1,2]

unshift()-add item at the beginning of the array.

example:
let arr=[2,3]
arr.unshifft(1)

output:
[1,2,3]

shift - removes an item fron the begining of the array.

example:
let arr=[1,2,3];
arr.shift();

output:
[2,3]

splice()- add or removes or replace the elements from the array(modifies the original array).

output:



map-creates a new array by modifying each elements.it is mostly used in various things like angularjs,react

 syntax:
      array.prototype.map()
          |
          name of the array

let nums1 = [1,2,3];
let result=nums1.map(n => n*2);
console.log(result)

    


filter- return elements that match a conditions.

let nums=[3,8,9,10,12,5,7]
let even=nums.filter(n => n%2==0);
console.log(even);


sort: used to arrange elements in specific oder.

let numbers = [5, 2, 4, 10, 3];
numbers.sort((a, b) => a - b);
console.log(numbers);

here important note:
Negative	-keep order
Positive	-swap
   0     -no change


Opeators=
1.Arithemetic operators =used for mathematical calcultions.

operators | Description   | Example           |Result

a. +        Addition        5+3           =    8
b.-         Subtraction     5-3           =    2
c.*       add and assign    
d./
e.%
f.**
g.++
h.--


2.Assignment operators = use dto  ompare two values

operators   | Description   | EXample    |equivalent to
a. =          Assignment      x=10        x=10
b.+=          add and assign  x+=5        x=x+5
c.-=      subtract and assign x-=5        x=x-5
d.*=      multiply and assign x*=5        x=x*5
e./=        divide and assign x/=5        x=x/5
f.%=     module and assign    x%=5        x=x%5
g.**=    exponentiation assign x**=2      x=x**2


3.



march 9

JS events

1.onclick()
2.onsubmit()
3.onkeypress()


setInterval()
     - Repeatedly executes a function ar specified  interval(millisecond)  untill it stopped.

march 16

JS promise

1.A Promise is a special Javascript pbject used to handle SYNCHRONOUS OPERATIONS.

2.A promise has three status:
//pending - operation stills running
Resolved (fullfilled) - operation successfull
Rejected - operation failed

3.A promise always return a result eventually (success or failure).

4.resolve() and reject() are functions used to change the state of a promise.
resolve() -success
reject() - failure

5.we access the result of a promise using:
 .then() - runs when promise is resolved.
 .catch() - runs when promise is rejected.


 React JS

 1.ReactJs is a javascript library used for building user interface.
 2.It is mainly used to create reusable UI component.
 3.Reaact uses a virtual DOM to efficient update the UI
4.It provide high performance because only necesssary part of UI is updated.
5.React is commonly used for building single page Application(SPA).
6.It follows a component based architecture, where UI is divided into small reusable parts.
7.React also support server side renderning (SSR) using framework like next.js.


Setup

1.Navigate to project folder/directory
cmd:cd foldername

2.how to create react setup
cmd:npx create-react-app(reactproject)

3.how to create react project
cmd:npx create-react-appI(reactproject)
note: project name should be in small name

4.run/execute the project
cmd:npmz
