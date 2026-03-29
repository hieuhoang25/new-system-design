# Latency(độ trễ) vs. Throughput(thông lượng)
Ever wonderer why your app feels slow even when the bandwidth looks fine? Latency and throughput explain two very different stories of performance.
![alt text](image-202.png)
Latency measures the delay per packet. It is what users feel when they click a button. It's responsiveness(sự đáp ứng). It is the time for one request to travel from the server to the end deivice. This includes server processing time, queuing deplays, propagation through the network, transmission deplays, and the last-time connection to user's device.

Throughput measures volumne(khối lượng) per second. It is how much data successfully gets delivered in a given timeframe. Not how fast each packet moves, but how many packets flow through the pipe. Throughtput is capacity. High throughtput means the system handles the load without choking.

# Top 20 System Design Concepts 
![alt text](image-203.png)
1. Load balancing: Distributes traffic across multiple servers for reliability and availability.
2. Caching: Stores frequently accessed data in memory for faster access.
3. Database Sharding: Splits databases to handle large-scale data growth.
4. Replication: Copies data across replicas for availability and fault tolerance.
5. CAP Theorem: Trade-off between consistency, availability, and partition tolerance.
6. Consistent Hashing: Distributes load evenly in dynamic server environments.
7. Message Queues: Decouples services using asynchronous event-driven architecture.
8. Rate Limiting: Controls request frequency to prevent system overload.
9. API Gateway: Centralized entry point for routing API requests.
10. Microservices: Breaks systems into independent, loosely coupled services.
11. Service Discovery: Locates services dynamically in distributed systems.
12. CDN: Delivers content from edge servers for speed.
13. Database Indexing: Speeds up queries by indexing important fields.
14. Data Partitioning: Divides data across nodes for scalability and performance.
15. Eventual Consistency: Guarantees consistency over time in distributed databases
16. WebSockets: Enables bi-directional communication for live updates.
17. Scalability: Increases capacity by upgrading or adding machines.
18. Fault Tolerance: Ensures system availability during hardware/software failures.
19. Monitoring: Tracks metrics and logs to understand system health.
20. Authentication & Authorization: Controls user access and verifies identity securely.
# How to debug a slow API
![alt text](image-204.png)
- Start with the network: High latency? Throw a CDN in front of your static assets. Large payloads? Compress your response. There are quick win that don't require touching code.
- Check your backend code next: This is where most slowdowns hide. CPU-heavy operations should run in the background. Complicated business logic that needs simplification. Blocking synchronous call that should be async. Profile it, find the hot paths, fix them.
- Check the database: Missing indexes are the classic culprit. Also watch for N + 1 queries, where you are hammering the database hundreds of times when one batch query would do.
- Don't forget external APIs: That stripe call, that google maps request, they are outside your control. Make parallel calls where you can. Set aggressive timeouts and retries so one slow third-party doesn't tank your whole response.
- Finally, check your infrastructure: Maxed-out servers need auto-scaling. Connection pool limits need tuning. Sometimes the problem isn't your code at all, it's that you are trying to serve 10,000 requests with resources built for 100.

The key is being methodical. Don’t just throw solutions at the wall. Measure first, identify the actual bottleneck, then fix it.
