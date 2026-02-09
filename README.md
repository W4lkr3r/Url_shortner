# System Design Projects for Resume

## Basic Level: Core Concepts
### 1. High-Performance URL Shortener (Bitly Clone)
**Keywords:** `Consistent Hashing`, `Caching (Redis)`, `NoSQL vs SQL`, `Analytics Pipeline`
- **Description:** Design a service that handles massive read traffic with minimal latency.
- **Key Challenges:**
  - Handling hash collisions at scale.
  - Designing a low-latency redirect service.
  - Separating the critical path (redirects) from analytics processing.
- **Resume Impact:** Demonstrates understanding of caching strategies, database sharding, and separating read/write paths.

### 2. Distributed Rate Limiter
**Keywords:** `Middleware`, `Redis Lua Scripts`, `Token Bucket Algo`, `Sliding Window`
- **Description:** Build a service that limits API usage per user/IP across a distributed cluster.
- **Key Challenges:**
  - Synchronizing counters across multiple server instances.
  - Handling race conditions.
  - Latency impact on every request.
- **Resume Impact:** Shows deep understanding of concurrency control and distributed state management.

## Intermediate Level: Real-Time & Consistency
### 3. Real-Time Chat System (Discord/WhatsApp Clone)
**Keywords:** `WebSockets`, `Pub/Sub (Kafka/Redis)`, `Cassandra/ScyllaDB`, `Gateway Pattern`
- **Description:** Build a chat application supporting 1-on-1 and group messaging with persistent history.
- **Key Challenges:**
  - Maintaining millions of open WebSocket connections.
  - Handling message ordering and delivery guarantees (at-least-once vs exactly-once).
  - Designing for "last seen" and typing indicators efficiently.
- **Resume Impact:** Highlights experience with stateful connections, message queues, and high-throughput write handling.

### 4. Proximity Service (Yelp/Google Maps Backend)
**Keywords:** `Geohashing`, `QuadTrees`, `Spatial Indexing`, `PostGIS`
- **Description:** A service to find places (restaurants, drivers) near a user's location.
- **Key Challenges:**
  - Efficiently indexing 2D location data.
  - Handling frequent updates (e.g., live driver locations).
  - Sharding data based on location vs ID.
- **Resume Impact:** Shows ability to work with specialized data structures and spatial algorithms.

## Advanced Level: Complex Distributed Systems
### 5. Distributed File System (S3/Google Drive Clone)
**Keywords:** `Consistent Hashing`, `Replication`, `Erasure Coding`, `Blob Storage`
- **Description:** A system to store and retrieve large files with high durability and availability.
- **Key Challenges:**
  - Splitting large files into chunks and deduping.
  - Managing metadata separately from block data.
  - Handling prompt replication and failure recovery.
- **Resume Impact:** Demonstrates mastery of storage internals, replication strategies, and file system metadata management.

### 6. Video Streaming Platform (YouTube/Netflix Backend)
**Keywords:** `CDN Integration`, `Adaptive Bitrate Streaming`, `Transcoding Workers`, `DASH/HLS`
- **Description:** A scalable video upload and streaming service.
- **Key Challenges:**
  - Efficiently transcoding raw video into multiple formats.
  - Breaking videos into chunks for adaptive streaming.
  - Optimizing for global content delivery via CDNs.
- **Resume Impact:** Showcases understanding of large-scale media processing, asynchronous workflows, and bandwidth optimization.
