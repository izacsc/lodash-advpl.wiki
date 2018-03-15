# Docs

## Array Methods

### _.chunk(array, [size])
Creates an array of elements split into groups the length of size. If array can't be split evenly, the final chunk will be the remaining elements.

Arguments
array (Array): The array to process.
[size] (number): The length of each chunk

Returns
(Array): Returns the new array of chunks.

```xBase
_:chunk({'a', 'b', 'c', 'd'}, 2)
// => {{'a', 'b'}, {'c', 'd'}}
 
_:chunk({'a', 'b', 'c', 'd'}, 3)
// => {{'a', 'b', 'c'}, {'d'}}
```
