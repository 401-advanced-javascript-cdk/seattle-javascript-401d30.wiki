### Stack
In the Stack data structure, values are held in nodes containing a value and a reference to the next node in the stack.  The stack itself also has a reference to the top of the stack.  As nodes are added (`push`), they are added to the front, moving the rest of the stack after it.  If an item is removed from the stack (`pop`), then the node at the front will be returned.  This is the First In Last Out principle.
##### Basic Stack Methods
* `push(node)` -- Pushes a node to the top of the stack
* `pop()` -- Removes the top node from the stack and returns it
* `peek()` -- Returns a reference to the top node of the stack

### Queue
Queues use nodes that have a value and a reference to the next node in the queue, and the Queue itself has references to the nodes at the front and the rear.  Queues function similarly to a Stack, with the primary difference being that a Queue follows the First In First Out principle.  As nodes are added (`enqueue`), they are placed at the rear of the queue, and when removed (`dequeue`), the item in the front is removed.
##### Basic Queue Methods
* `enqueue(node)` -- Adds a node to the rear of the queue
* `dequeue()` -- Removes the node to the front of the queue and returns it
* `peek()` -- Returns a reference to the front node

### ---

Both Stacks and Queues make use of a (`peek`) method for checking the top or front of that structure.  That node is checked before performing other methods to ensure any nodes exist in the structure, and to avoid errors.

### Example Structures
##### Nodes for Stacks or Queues
```
class Node {
  constructor(value) {
    this.value = value;
    this.next = null;
  }
}
```
##### Stack
```
class Stack {
  constructor() {
    this.top = null;
  }
}
```
##### Queue
```
class Queue {
  constructor() {
    this.front = null;
    this.rear = null;
  }
}
```

}