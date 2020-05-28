A typical way of using jacktrip is to have one person be the server and have all other people connect to the one server as clients.  The person acting as the server then needs to make the individual connections between the clients so that everyone hears each other.  This requires some manual configuration after the connections are made which can be cumbersome.  Additionally, client-to-client communications results in double the latency since all sound must go through the one server: client 1 -> server -> client 2, or two hops.

However, if all participants launch a number of jacktrip instances, some as servers and some as clients, all communications is point-to-point, meaning that all sound goes directly between one client and one server without the additional routing through the central server.  This also eliminates the post-connection setup since no routing between clients is needed.

As an example, let's say three people want to connect with each other. Each person launches two instances of jacktrip, one as a server and one as a client.  The simplified connections would then look like:

```
person 1 client <-> person 2 server
person 2 client <-> person 3 server
person 3 client <-> person 1 server
```

Since each client-server connection is bi-directional, the people on either end of a connection can hear each other.  No routing is required because each person has a link to the other two people via this scheme.  Another benefit is that since no one is acting as the central server, any one person could quit the session without affecting the other participants.

Note that other configurations are possible.  One person could have two servers, one has two clients, and one has one of each.  It really doesn't matter as long as there are n clients and n servers for the n people participating.

The biggest down-side of this scheme is that it requires that all people acting as servers enable port forwarding on their routers.  Ideally, a STUN server would be involved to allow people to connect to each other using UDP hole punching on their routers such as is done with VoIP and other peer-to-peer applications.