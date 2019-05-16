Using buffers is a method of storing data in memory until it is ready to be processed.  Buffers contain a data set with values that represent binary data.  In Node, the values are stored as integers between 0 and 255 to represent the memory allocation of the data.  Typically this translates to specific character codes of the data.  These codes are defined by the type of encoding the data is parsed with.  On most browsers and web applications, this is the UTF-8 encoding.
```
let buffer = Buffer.from('buffered string');
console.log(buffer); // <Buffer 62 75 66 66 65 72 65 64 20 73 74 72 69 6e 67>
console.log(buffer.toString()); // 'buffered string'
```  
