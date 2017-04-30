When coding as a group, everyone must use the same coding styles. If everyone codes differently the code becomes ugly and hard to read. Please follow these guidelines when coding:

- Braces on the same line
```javascript
//bad
for(let i = 0; i < 11; i++)
{
    console.log(i);
}

//good
for(let i = 0; i < 11; i++) {
    console.log(i);
}
```


- Use 3 equal signs to check for equality
```javascript
//bad
if(variable1 == variable2) {}
if(variable1 != variable2) {}

//good
if(variable1 === variable2) {}
if(variable1 !== variable2) {}
```


- Put semicolons at the end of statements
```javascript
//bad
console.log('bad bad bad')

//good
console.log('good good good');
```


- Space things out (equal signs, braces, etc...
```javascript
//bad
if(variable1===variable2){
    same=true;
}

//good
if(variable1 === variable2) {
    same = true;
}
```


- Don't create lines that are too long
```javascript
//bad
console.log('ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz1234567890987654321');

//good
console.log('ABCDEFGHIJKLMNOPQRSTUVWXYZ' +
        'abcdefghijklmnopqrstuvwxyz' +
        '1234567890987654321');
```


- Use single quotes (only use double quotes in JSON files)
```javascript
//bad
console.log("Double quotes are BAD!");

//good
console.log('Single quotes are GOOD!');
```


- No trailing commas
```javascript
//bad 
let object = {
    this.first: 1,
    this.second: 2,
    this.third: 3, // <--- no need for comma here
}

//good
let object = {
    this.first: 1,
    this.second: 2,
    this.third: 3
}
```

- Don't declare variables and not use them
```javascript
//bad
let five = 5;
console.log('3 + 2 = ' + 5);

//good
let five = 5;
console.log('3 + 2 = ' + five);
```

- Use `let` for local variables and `const for global variables, constants should be in all capital letters
```javascript
//bad
var local = 'global with var';
var CONSTANT = 'global, non constant with var';

//good
let local = 'local with let';
const CONSTANT = 'constant';
```
If there is anything else to add please add it or message me on Slack about it.