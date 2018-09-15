# Differences between Load-Balancer and Reverse-Proxy

|Load balancer|Reverse Proxy|
|-------------|-------------|
|Another useful function provided by some load balancers is **session persistence**, which means sending all requests from a particular client to the same server. |Increased scalability and flexibility |
|A load balancer can also enhance the user experience by reducing the number of error responses the client sees.|**Increased security** -Many reverse proxy servers include features that help protect backend servers from distributed denial-of-service (DDoS) attacks, for example by rejecting traffic from particular client IP addresses (blacklisting), or limiting the number of connections accepted from each client. |

# Zookeeper

**Apache ZooKeeper** is a software project of the Apache Software Foundation. It is essentially a **centralized service for distributed systems** to a hierarchical key-value store, which is used to provide a 

1. distributed configuration service
1. synchronization service
1. naming registry 

for large distributed systems. ZooKeeper was a sub-project of Hadoop but is now a top-level Apache project in its own right. ZooKeeper's architecture supports high availability through redundant services. The clients can thus ask another ZooKeeper leader if the first fails to answer. ZooKeeper nodes store their data in a hierarchical name space, much like a file system or a tree data structure. Clients can read from and write to the nodes and in this way have a shared configuration service. ZooKeeper can be viewed as an atomic broadcast system, through which updates are totally ordered. The **ZooKeeper Atomic Broadcast (ZAB) protocol** is the core of the system.

Some of the prime features of Apache ZooKeeper are:

1. **Reliable System**: This system is very reliable as it keeps working even if a node fails.
1. **Simple Architecture**: The architecture of ZooKeeper is quite simple as there is a shared hierarchical namespace which helps coordinating the processes.
1. **Fast Processing**: ZooKeeper is especially fast in "read-dominant" workloads (i.e. workloads in which reads are much more common than writes).
1. **Scalable**: The performance of ZooKeeper can be improved by adding nodes.

# Kafka

Apache Kafka is an open-source stream-processing software platform developed by the Apache Software Foundation, written in Scala and Java. The project aims to provide a 
1. unified
1. high-throughput
1. low-latency platform 
for handling real-time data feeds. Its storage layer is essentially a **massively scalable pub/sub message queue designed as a distributed transaction log**, making it highly valuable for enterprise infrastructures to process streaming data. Additionally, Kafka connects to external systems (for data import/export) via **Kafka Connect** and provides **Kafka Streams**, a Java stream processing library.