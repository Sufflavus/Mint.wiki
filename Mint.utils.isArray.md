> The **isArray()** method determines whether the tested object is Array.

#### Syntax
```js
var isArray = Mint.utils.isArray([]);
```

#### Parameters
* **value** - (object) An object for check.

#### Return Value
**true** if the tested object is Array; otherwise, **false**.

#### Examples

```js
Mint.utils.isArray([1, 2, 3]);      // true
Mint.utils.isArray(new array());    // true
Mint.utils.isArray("a");            // false
Mint.utils.isArray(null);           // false
```