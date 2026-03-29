# How Java Work 
![alt text](image-182.png)
Java (JVM Runtime):
- Java source code (.java) is compiled into .ckass bytecode using javac
- The class loader loads bytecode in the Java Runtime Environment (JVM)
- Bytecode is verified and executed
- JVM uses both an Interpreter and a JIT Complier, frequently used code (hot paths) is converted into native machine code, making Java faster.
# The life of a Redis Query
![alt text](image-183.png)
Redis is an in-memory database, which means all data lives in RAM for speed. However, if the server crashes or restart, data cloudbe lost. To solve this problem, Redis provides two persistence mechanisms to write data to disk:
1. AOF(Append-Only File)
When a client sends a command, Redis first executes it in memory (RAM). After that, Redis logs the command by appending it to an AOF file on disk. This ensures evert operation cna be replayed later to rebuild the dataset. Since the command is executed first and logged afterward, writes are non-blocking. The recovery process uses the event log to replay the recorded commands.
2. RDB (Redis Database)
Instead of writing every command, Redis can periodically take snapshots of the entire dataset.

The main thread forks a subprocess(bgsave) that shares all the in-memory data of the main thread. The bgsave subprocess reads the data from the main thread and writes it to the RDB file.

Redis uses copy-on-write. When the main thread modifies data, a copy of the data is created, and the process works on that so that writes don't get blocked. The snapshot is the written as an RDB file on disk, allowing Redis to quickly reload the snapshot into memory when needed.
3. Mixed Approach
In production, Redis often uses both AOF and RDB. RDB provides fast reloads with compact snapshots. AOF guarantees durability by recording every operation since the last snapshot.
