> The **isFunction()** method determines whether the tested object is Function.

#### Syntax
```js
var testedObject = new function(){};
var isFunction = Mint.utils.isFunction(testedObject);
```

#### Parameters
* **value** - (object) An object for check.

#### Return Value
**true** if the tested object is Function; otherwise, **false**.

#### Examples

```js
function test(){ };
Mint.utils.isFunction(test);       // true
Mint.utils.isFunction("a");        // false
Mint.utils.isFunction(null);       // false
Mint.utils.isFunction([1, 2, 3]);  // false
```