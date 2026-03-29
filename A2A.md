# MCP Versus A2A Protocol
The Model Context Protocol(MCP) connect AI agents to external data sources, such as databases, APIs, and files, via an MCP server, thereby enriching their responses with real-world context.
![alt text](image-174.png)
Google's Agent to Agent (A2A) Protocol enables AI agents to communicate and collaborate, allowing them to delegate tasks, share results, and enhance each other's capabilities.

MCP and A2A can be combined into a holistic architecture.  Here's how it can work:
1. Each AI agent (using tools like Langchain with GPT or Claude) connects to external tools via MCP servers for data access.
2. The external tools can comprise cloud APIs, local files, web search, or communication platforms like Slack.
3. Simultaneously, the AI agents can communicate with one another using the A2A protocol to coordinate actions, share intermediate outputs, and solve complex tasks collectively.

This architecture enables both rich external context (via MCP) and decentralized agent collaboration (via A2A).

# How can Cache Systems go wrong?
![alt text](image-175.png)
1. Thunder herd problem
This happens when a large number of keys in the cache expire at the same time. Then the query requests directly hit the database, which overloads the database.

There are two ways to mitigate this issue: one is to avoid setting the same expiry time for the keys, adding a random number in the configuration; the other is to allow only the core business data to hit the database and prevent non-core data to access the database until the cache is back up.

2. Cache penetration
This happens when the key doesn’t exist in the cache or the database. The application cannot retrieve relevant data from the database to update the cache. This problem creates a lot of pressure on both the cache and the database.

To solve this, there are two suggestions. One is to cache a null value for non-existent keys, avoiding hitting the database. The other is to use a bloom filter to check the key existence first, and if the key doesn’t exist, we can avoid hitting the database.

3. Cache breakdown
This is similar to the thunder herd problem. It happens when a hot key expires. A large number of requests hit the database.

Since the hot keys take up 80% of the queries, we do not set an expiration time for them.

4. Cache crash
This happens when the cache is down and all the requests go to the database.

There are two ways to solve this problem. One is to set up a circuit breaker, and when the cache is down, the application services cannot visit the cache or the database. The other is to set up a cluster for the cache to improve cache availability.

# 8 System Design Concepts Explained in 1 Diagram
![alt text](image-176.png)

Non-functional requirements define the quality attributes of a system that ensure it performs reliably under real-world conditions. Some key NFRs, along with the implementation approach, are as follows:

1. Availability with Load Balancers
Availability ensures that a system remains operational and accessible to users at all times. Using load balancers distributes traffic across multiple service instances to eliminate single points of failure

2. Latency with CDNs
Latency refers to the time delay experienced in a system’s response to a user request. CDNs reduce latency by caching content closer to users.

3. Scalability with Replication
Scalability is the system’s ability to handle increased load by adding resources. Replication distributes data across multiple nodes, enabling higher throughput and workload.

4. Durability with Transaction Log
Durability guarantees that once data is committed, it remains safe even in the event of failure. Transaction logs persist all operations, allowing the system to reconstruct the state after a crash.

5. Consistency with Eventual Consistency
Consistency means that all users see the same data. Eventual consistency allows temporary differences, but synchronizes replicas over time to a consistent state.

6. Modularity with Loose Coupling and High Cohesion
Modularity promotes building systems with well-separated and self-contained components. Loose coupling and high cohesion help achieve the same.

7. Configurability
Configurability allows a system to be easily adjusted or modified without altering core logic. Configuration-as-Code manages infra and app settings via version-controlled scripts.

8. Resiliency with Message Queues
Resiliency is a system’s ability to recover from failures and continue operating smoothly. Message queues decouple components and buffer tasks, enabling retries.

# Top Scalability Strategies for Real-World Load
Scalability is the ability of a system to handle growth (more users, more data, and more requests) with high performance. In modern distributed systems, scalability is not a nice-to-have. Whether serving a global user base or responding to a viral spike, systems that fail to scale often fail outright.

This becomes especially critical in cloud-native environments, where usage patterns shift rapidly and infrastructure costs scale with traffic. An application that handles 1000 users today might need to serve 100K tomorrow if things work out. If that jump requires a complete redesign, it’s already too late.

Scalability is often confused with performance or elasticity. These are related but distinct concerns:

- Performance is related to how fast a system responds under a fixed load. It’s a question of latency and throughput.
- Elasticity is related to how quickly and automatically a system adapts to changing demand, often in terms of infrastructure.
- Scalability is related to how well a system maintains its characteristics as load increases. It asks: What happens when the load doubles?
In this article, we look at core strategies that are used to build scalable systems. Each technique solves a different problem, and most systems use a combination of them. Getting scalability right isn’t about choosing one pattern, but about knowing when to apply which tool, and where it might cause problems.

![alt text](image-177.png)

