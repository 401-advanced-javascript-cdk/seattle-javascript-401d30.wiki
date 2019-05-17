A linked list is a method of sorting data.  They operate much like arrays, however they do have some differences.  One of the biggest differences is that linked lists don't need a solid block of memory to implement.  Where an array needs to partition out a large chunk of continuous memory, the values for a linked list can be dotted across the whole memory space.  Other than this big difference, methods for linked lists can be created that emulate the functionality of array methods.

### Nodes
This is done through the use of a concept called nodes.   In JavaScript, nodes are objects that hold two types of data: an assigned value to hold, and a value (or values) that points to other nodes in the list.  The first node in the list is assigned as the head, to make entry into the list possible.  Nodes are created with a constructor function or class.  At the end of the list, the final node will point to `null`, signifying the end of the list.

### Singly Linked List
This implementation can iterate from the front of the list to the back.

```
// constructor for Singly Linked List
class SinglyLinkedList {
  constructor(node) {
    if (!this.head) {
      this.head = node;
  }
}
```
---
```
// node constructor for SLL
class Node {
  constructor(value) {
  this.value = value;
  this.next = null;
}
```
