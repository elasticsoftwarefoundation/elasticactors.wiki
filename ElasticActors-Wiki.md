Welcome to the ElasticActors wiki!

ElasticActors is an Framework to build highly scalable concurrent application while working with a very straightforward programming model: the Actor Model. When working with actors, all interactions are modelled as messages sent from one actor to another. Each message can update the internal state of an actor and trigger other messages to be sent or other actor to be created.

ElasticActors differs from other Actor Frameworks (such as Akka or Erlang OTP) in that it doesn't implement the Supervisor pattern for fault tolerance but instead makes all it's actors persistent by default. So if an actor node crashes, the ElasticActors Runtime will just continu executing the actor logic on another server in the cluster (after the necessary failover logic has been performed).

In order to be able to provide this functionality the ElasticActors runtime need 4 infrastructure components to function:

1. Serialization Framework: ElasticActors must know how to serialize and deserialize the actor state
1. Persistent Actor Store: A key-value store that stores the serialized bytes for each actor
1. Message Bus: For intra-node communication within a cluster
1. Cluster Membership Protocol: Discover other nodes in the cluster and provide scale-out failover events

All of these four components are pluggable but currently ElasticActors supports the following implementations out of the box:

1. Serialization Framework: [Jackson](https://github.com/FasterXML/jackson)
1. Persistent Actor Store: [Cassandra](https://github.com/apache/cassandra)
1. Message Bus: [RabbitMQ](http://www.rabbitmq.com/)
1. Cluster Membership Protocol: [Shoal](https://shoal.java.net/)

Read more details in the following pages

[[What are ElasticActors?|]]
  
