Here is a list of the semantics of JavaScript that `babel-plugin-fail-explicit` changes:

### 1. Array access array out of bounds:

If an array index that is out of bounds is accessed, fail-explicit will throw a `TypeError`.

Example:
```js
const foo = []
foo[100]
// ^ TypeError: "Array[100]" is out of bounds
```