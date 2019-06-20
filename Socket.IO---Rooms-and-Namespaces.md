Socket.IO makes use of namespaces and rooms to separate connected sockets into different groups and sub-groups.  The best example is Slack, which has different channels (namespaces) and groups can be made between different users (rooms).
A namespace is connect to much like a route on an API.  A socket server can create a new namespace by providing a route off of the server URI:

```const namespace = socketIOServer.of('/namespace');```

Clients can then access this route and become a part of that namespace:

```const socketClient = socketIOClient.connect(`${SERVER_ADDRESS}/namespace`);```

Rooms operate much the same way, but provide a bit more granular control.  A server joins clients to different rooms:

```socket.join('room-name');```

Events can then be sent by passing them to the socket(s) in that room:

```socketIOserver.in('room-name').emit(...);```

The basic idea is that namespaces are more permanent locations, whereas rooms can be temporarily created, joined, left, and removed.
