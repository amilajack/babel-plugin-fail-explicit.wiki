Here is a list of the semantics of JavaScript that `babel-plugin-fail-explicit` changes:

### 1. Array access array out of bounds:
If an array index that is out of bounds is accessed, fail-explicit will throw a `TypeError`.

**Example:**
```js
const foo = []
foo[100]
// ^ TypeError: "Array[100]" is out of bounds
```

### 2. Access of non-existent property
If a non-existent property is accessed on an object array index that is out of bounds is accessed, fail-explicit will throw a `TypeError`.

**Example:**
```js
const foo = {}
foo.bar
// ^ TypeError: Property "bar" does not exist in "Object"
```

### 3. Restriction of operators to numbers and strings and types
Binary operator can only be used with numbers and strings

**Example:**
```js
// Coercion of types that are not strings or numbers:
new Array() + new Object()
// ^ Unexpected coercion of type "Array" and type "Object" using "+" operator

// Comparison of different types:
const str = 12
const num = 12
str > num
// ^ TypeError: Unexpected comparison of type "string" and type "number" using ">" operator

// Comparison of same types:
new String('aa') < 'bb' // true
'aa' < 'bb' // true

const foo = {}
const bar = []
foo >= bar
// ^ Unexpected comparison of type "Object" and type "Array" using ">=" operator
```