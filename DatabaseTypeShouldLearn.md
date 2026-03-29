# Database Types
![alt text](image-209.png)
1. Relational: Traditional row-and-column databaese, great for structured data and transactions.
2. Columnar: Optimized for analytics, storing data by columns for fast aggregations.
3. Key-value: Stores data as simple key-value pairs, enabling fast lookups.
4. In-memory: Stores data in RAM for ultra-low latency lookups, ideal for caching or session management.
5. Wide-column: handles massive amounts of semi-structered data across distributed modes.
6. Time-series: Specialized for metrics, logs, and sensor data with time as a primary demension.
7. Immutable ledger: ensures tamper-proof, cryptographically verfifiable transaction logs.
8. Graph: Models complex relationships, perfect for social networks and fraud detection.
9. Document: Flexiable JSON-like storage, greate for modern apps with evolving schemas.
10. Geospatial: Manages localtion-aware data such as maps, routes, and spatial queries.
11. Text-search: Full-text indexing and search with ranking, filters, and analytics.
12. Blob: Stores unstructure objects like images, videos, and files.
13. Vector: Powers AI/ML apps by enabling similarity search across embeddings.

# Apache Kafka vs. RabbitMQ

Kafka nad RabbitMQ both handle messages, but they solve fundamentally different problems. Understanding the difference matters when designing distributed systems.
![alt text](image-210.png)

Kafka is a distributed log. Procedures append messages to partitions. Those messages stick around based on retention policy, not because someone consumed them. Consumers pull messages at their own page using offsets. You can rewind, replay, reprocess everything. It is designed for high throughput event streaming where multiple consumers need the same data independently


