> The **isInteger()** method determines whether the passed value is an integer.

_For more information visit [developer.mozilla.org](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/isInteger)_

#### Syntax
```js
var isInteger = Mint.utils.isInteger(12);
```

#### Parameters
* **value** - The value to be tested for being an integer.

#### Return Value
**true** if the tested object is integer; otherwise, **false**.

#### Examples

```js
Mint.utils.isInteger(0.1);      // false
Mint.utils.isInteger(1);        // true
Mint.utils.isInteger(Math.PI);  // false
Mint.utils.isInteger(-100000);  // true
Mint.utils.isInteger(0);        // true
Mint.utils.isInteger("10");     // false
Mint.utils.isInteger(null);     // false
```
