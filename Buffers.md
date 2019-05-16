Using buffers is a method of storing data in memory until it is ready to be processed.  Buffers contain a data set with values that represent binary data.  In Node, the values are stored as two digit integers to represent the memory allocation of the data.  Typically this translates to specific character codes of the data.  These codes are defined by the type of encoding the data is parsed with.  On most browsers and web applications, this is the UTF-8 encoding.

Buffers can be made from a value with Buffer.from():
```
let buffer = Buffer.from('buffered string');
console.log(buffer); // <Buffer 62 75 66 66 65 72 65 64 20 73 74 72 69 6e 67>
console.log(buffer.toString()); // 'buffered string'
```  

An empty buffer of a specific length can be created with Buffer.alloc().  If just a length value is passed in, it will create a buffer of that length filled with 0's.
```
let buffer = Buffer.alloc(5);
console.log(buffer); // <Buffer 00 00 00 00 00>
```



