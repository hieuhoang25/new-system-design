# 1. How CQRS Work?
CQRS(Command Query Responsibility Segregation) separates write (Command) and read (Query) operations for better scalability and maintainability
![alt text](image-170.png)

Here's how it works:

1. The client sends a command to update the system state. A command handler validates and executes logic using the Domain Model

2. Changes are saved in the Write Database and can also be saved to an Event Store. Events are emitted to update the read model asynchronounsly.

3. The projections are stored in the Read Database. This database is eventually consistent with the Write Database.

4. On the query side, the client sends a query to retrieve data.

5. A query handler fetches data from the Read Database, which contains precomputed projections

6. Results are returned to the client without hitting the write model or the write database.

# 2. A cheatsheet on kubernetes

Kubernetes(K8S) is an open-source container orchestration plaform orginaly devloped by google and now maintained by the Cloud Native Computing Foundation (CNCF)

![alt text](image-171.png)

Developers working with Kubernetes create manifest files that describe their application and specify the number of instances, resource requirements, and other configurations.

Kubernetes operates using a control pane and a group of nodes.
The control plane is deployed on the master node and manages the overall state of the cluster. It consists of components like API Server, Etcd, Controller Manager and Scheduler.

Nodes are the workers in a Kubernetes cluster. Each node contains components like the Kubelet and Kube-proxy and is responsible for running the containerized applications.

Some top Kubernetes resources are Pods, Deployments. Services. and Persistent Volumes.
1. Pods encapsulate one or more containers.
2. Deployment is a higher-level abstraction that manages Pods.
3. Service is an abstraction that provides a stable way to expose and access a set of Pods.
4. Volume is a storage resource that helps retain data between pod restarts or recreations.

The Horizontal Pod Autoscaler helps scale the number of Pods in a Deployment, ReplicaSet, or StatefulSet based on observed CPU utilization, memory usage, or custom metrics. It monitors resource usage and adjusts the number of replicas to match the desired resource targets.

# 3. 6 Data Structures to Save Storage
![alt text](image-172.png)
1. Bloom Filter
A probabilistic data structure used to test whether an element is a member of a set.
2. HyperLogLog
An algorithm that approximates the number of unique elements in a multi-set using minimal memory.
3. Cuckoo Filter
A space-efficient alternative to Bloom filters that supports deletion and has better lookup performance.
4. Minhash
A technique for quickly estimating the similarity between large sets using compressed hash signatures.
5. SkipList
A layered linked list structure that allows fast search, insert, and delete operations.
6. Count-Min Sketch
A probabilistic data structure that approximates the frequency of items in a large data stream
# 4. 5 Database Normal Forms Every Developer Should Know
Normalization aims to eliminate redundancy and enforce data integrity by organizing data into logical, dependency-driven forms.
![alt text](image-173.png)

1. First Normal Form (1NF): Removes repeating groups and ensures atomic values in each column.

2. Second Normal Form (2NF): Removes partial dependencies by ensuring all non-key columns depend on the full primary key.

3. Third Normal Form (3NF): Eliminates transitive dependencies, ensuring non-key columns depend only on primary keys.

4. Boyce-Codd Normal Form (BCNF): Strengthens 3NF by removing anomalies that exist due to overlapping candidate keys. If one column depends on some other column, then that “other column” must be enough to identify each row uniquely.

5. Fourth Normal Form (4NF): Ensures that a table does not mix multiple independent one-to-many relationships for the same entity.






