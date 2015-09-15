##Methods

1. compact
2. select
3. include

###compact

Removes all undefined, null, or empty strings from an array
```js
[1, 2, undefined, 3, "", null, 4].compact
-> [1, 2, 3, 4]
```

###select

Returns a new array of all values for which the predicate returns true
```js
[1, 2, 3, 4, 5].select(value => value === 2);

-> [2, 4]
```

##include

Returns true if value is in array, otherwise returns false.
```js
[1, 2, 3, 4, 5].include(4);

-> true
```
