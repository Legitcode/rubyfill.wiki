##Methods

1. [compact](https://github.com/Legitcode/rubyfill/wiki/Arrays#compact)
2. [select](https://github.com/Legitcode/rubyfill/wiki/Arrays#select)
3. [include](https://github.com/Legitcode/rubyfill/wiki/Arrays#include)
4. [flatten](https://github.com/Legitcode/rubyfill/wiki/Arrays#flatten)
5. [any](https://github.com/Legitcode/rubyfill/wiki/Arrays#any)
6. [empty](https://github.com/Legitcode/rubyfill/wiki/Arrays#empty)
7. [first](https://github.com/Legitcode/rubyfill/wiki/Arrays#first)
8. [last](https://github.com/Legitcode/rubyfill/wiki/Arrays#last)
9. [find](https://github.com/Legitcode/rubyfill/wiki/Arrays#find)

###compact

Removes all undefined, null, or empty strings from an array
```js
[1, 2, undefined, 3, "", null, 4].compact
-> [1, 2, 3, 4]
```

###select

Returns a new array of all values for which the predicate returns true
```js
[1, 2, 3, 4, 5].select(value => value % 2 === 0);

-> [2, 4]
```

###include

Returns true if value is in array, otherwise returns false.
```js
[1, 2, 3, 4, 5].include(4);

-> true
```

###flatten

Flattens a deeply nested array of arrays
```js
[1, [2, 3, [4, 5, 6]]].flatten;

-> [1, 2, 3, 4, 5, 6]
```

###any

Returns true if an array is not empty
```js
[1].any
-> true

[].any
-> false

[null, undefined, ""].any
-> false
```

###empty

Returns true if an array is empty (or if it only contains null, undefined, or empty strings)
```js
[].empty
-> true

[1].empty
-> false

[null, "", undefined].empty
-> true
```

###first

Gets first x items from an array

```js
var array = ["t", "e", "s", "t"];
array.first() // -> ['t']
array.first(2) // -> ['t', 'e']

```

###last

Gets last x items from an array

```js
var array = [1,2,3,4];
array.last() // -> [4]
array.first(2) // -> [3,4]

```

###find

Finds the first value in array for which the predicate returns true, otherwise returns undefined

```js
[1, 2, 3, 4].find((value) => v === 3)
-> 3

[1, 2, 3, 4].find((value) => v === 9)
-> undefined
```