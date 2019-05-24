### Stack
In the Stack data structure, values are held in nodes containing a value and a reference to the next node in the stack.  The stack itself also has a reference to the top of the stack.  As nodes are added (`push`), they are added to the front, moving the rest of the stack after it.  If an item is removed from the stack (`pop`), then the node at the front will be returned.  This is the First In Last Out principle.

### Queue
Queues use nodes that have a value and a reference to the next node in the queue, and the Queue itself has references to the nodes at the front and the rear.  Queues function similarly to a Stack, with the primary difference being that a Queue follows the First In First Out principle.  As nodes are added (`enqueue`), they are placed at the rear of the queue, and when removed (`dequeue`), the item in the front is removed.

### ---
Both Stacks and Queues make use of a (`peek`) method for checking the top or front of that structure.  That node is checked before performing other methods to ensure that nodes exist in the structure, and to avoid errors.