> The **arrayRemoveItem()** method removes first accurance of item from an array.
> The arrayRemoveItem() method removes item from array that is passed as first parameter.

#### Syntax
```js
Mint.utils.arrayRemoveItem(array, itemToRemove);
```

#### Parameters
* **array** - array in which item is searching.
* **itemToRemove** - (object) item of array that should be removed.

#### Examples

```js
var array = [1, 3, 8];
Mint.utils.arrayRemoveItem(array, 3); // array == [1, 8]
```