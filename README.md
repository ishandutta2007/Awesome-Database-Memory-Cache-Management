# Awesome-Database-Memory-Cache-Management

# Top Database Memory & Cache Management Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on In-Memory Databases, Buffer Pool & Working Set Optimization, Distributed Caching & Eviction Engines*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Database Memory & Cache Management**. These tools maximize throughput and minimize sub-millisecond latency through intelligent working set management, WiredTiger/InnoDB buffer pool tuning, multi-threaded in-memory data structures, tiered DRAM/NVMe storage, LRU/LFU eviction policies, and distributed read-through/write-behind caching layers across relational, NoSQL, and analytical workloads.

**Examples** include MongoDB Working Set Management, Redis Enterprise, Dragonfly, Hazelcast, Memcached, Couchbase Memory-First, Aerospike, SAP HANA, VoltDB, and SingleStore (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, high-throughput in-memory key-value stores, PostgreSQL/MySQL buffer cache inspection extensions, distributed cache proxies, and embedded memory engines — ideal for backend engineers, DBAs, SREs, and high-frequency systems architects.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[MongoDB Atlas Working Set & WiredTiger Cache Management](https://mongodb.com)**  
  Managed database platform optimizing WiredTiger internal cache sizing, index residency, and hot working set memory allocation with automated vertical auto-scaling and real-time memory profiler metrics.

- **[Redis Cloud (Redis Enterprise)](https://redis.io)**  
  Enterprise-grade managed in-memory data platform featuring active-active geo-distribution, Auto Tiering (DRAM + NVMe Flash), linear scaling, and sub-millisecond cache latency.

- **[Dragonfly Cloud](https://dragonflydb.io)**  
  Fully managed, multi-threaded in-memory data store built as a drop-in replacement for Redis and Memcached with shared-nothing architecture and high memory efficiency.

- **[Hazelcast Viridian (Hazelcast Cloud)](https://hazelcast.com)**  
  Managed distributed in-memory compute and caching platform combining ultra-fast key-value data grids with real-time stream processing.

- **[Memcached Cloud / Amazon ElastiCache for Memcached](https://amazon.com)**  
  Fully managed, multi-threaded, distributed memory object caching service designed to accelerate database-driven applications with simple horizontal node scaling.

- **[Couchbase Capella (Memory-First Architecture)](https://couchbase.com)**  
  Cloud-native NoSQL database-as-a-service built on a memory-first architecture with integrated managed caching, automatic working set ejection/warmup, and sub-millisecond key-value operations.

- **[Aerospike Cloud](https://aerospike.com)**  
  Managed real-time NoSQL data platform utilizing a patented Hybrid Memory Architecture (HMA) that stores primary indexes in DRAM and data directly on NVMe SSDs for predictable sub-millisecond performance at petabyte scale.

- **[SAP HANA Cloud](https://sap.com)**  
  Enterprise in-memory column-oriented relational database management system designed to store entire operational and analytical datasets in RAM for real-time HTAP workloads.

- **[Volt Active Data (VoltDB)](https://voltactivedata.com)**  
  In-memory, ACID-compliant distributed relational database engineered for high-velocity streaming decisions, real-time telco/fintech aggregations, and zero-latency state management.

- **[SingleStore Helios](https://singlestore.com)**  
  Cloud-native distributed SQL database featuring a three-tier universal storage engine that seamlessly manages hot rowstore data in memory and warm columnstore data on disk.

## Open-Source GitHub Projects

- **[Valkey](https://github.com)**  
  High-performance, Linux Foundation-backed open-source in-memory data structure store and cache forked from Redis, supporting strings, hashes, lists, sets, streams, and clustering.

- **[Dragonfly](https://github.com)**  
  Modern, multi-threaded in-memory datastore implementing novel algorithms (dash tables, B+tree dense sets) to achieve 25x higher throughput and superior memory efficiency over legacy single-threaded caches.

- **[Memcached](https://github.com)**  
  Battle-tested, high-performance, distributed memory object caching system using slab allocation and segmented LRU eviction to alleviate relational database load.

- **[Garnet (Microsoft Research)](https://github.com)**  
  Remote cache-store built by Microsoft Research in C#/.NET offering RESP protocol compatibility, tiered storage, multi-threaded lock-free execution, and ultra-low tail latency.

- **[Apache Ignite](https://github.com)**  
  Distributed in-memory database, caching, and compute platform featuring durable memory architecture that treats RAM and disk as a unified storage layer with full ACID SQL support.

- **[Hazelcast Platform (Open Source)](https://github.com)**  
  Open-source distributed in-memory object store and compute engine designed for low-latency data caching, partitioned data grids, and microservice state sharing.

- **[KeyDB](https://github.com)**  
  High-performance, multi-threaded open-source fork of Redis maintained by Snap featuring active-active replication, FLASH storage support, and sub-millisecond key expiration.

- **[Kvrocks (Apache Kvrocks)](https://github.com)**  
  Distributed key-value NoSQL database compatible with the Redis protocol that uses RocksDB as its storage engine to drastically reduce RAM costs for datasets larger than memory.

- **[Pika](https://github.com)**  
  Redis-protocol-compatible persistent huge-storage service backed by RocksDB, engineered to handle hundreds of gigabytes of cached data without hitting DRAM memory ceilings.

- **[pg_buffercache (PostgreSQL)](https://github.com)**  
  Core PostgreSQL extension providing real-time inspection of the shared buffer cache, revealing which relations and indexes occupy RAM and their usage counts.

- **[pg_prewarm (PostgreSQL)](https://github.com)**  
  Built-in PostgreSQL module allowing DBAs to manually or automatically preload hot tables and indexes into the OS page cache or PostgreSQL shared buffers after a restart.

- **[ProxySQL](https://github.com)**  
  High-performance, protocol-aware open-source MySQL/MariaDB proxy featuring built-in query result caching, connection pooling, and read/write splitting to protect database memory.

- **[PgBouncer](https://github.com)**  
  Lightweight connection pooler for PostgreSQL that drastically reduces per-connection backend process memory overhead and prevents out-of-memory (OOM) spikes under high concurrency.

- **[ReadySet](https://github.com)**  
  Lightweight, wire-compatible SQL caching engine for PostgreSQL and MySQL that incrementally maintains materialized query results in memory without code changes.

- **[Varnish Cache](https://github.com)**  
  High-speed HTTP accelerator and reverse-proxy cache designed to serve database-backed API responses directly from RAM at tens of thousands of requests per second.

- **[Groupcache](https://github.com)**  
  Distributed caching and cache-filling library written in Go by Brad Fitzpatrick featuring peer-to-peer cache deduplication ("singleflight") to prevent thundering herds on databases.

- **[Ristretto (Dgraph)](https://github.com)**  
  High-performance, concurrent, memory-bound Go cache library utilizing TinyLFU admission and Sampled LFU eviction policies for near-optimal hit ratios.

- **[Caffeine](https://github.com)**  
  High-performance, near-optimal in-process caching library for Java 11+ using Window TinyLFU eviction to front database queries with asynchronous refresh-ahead.

- **[Moka](https://github.com)**  
  Fast, concurrent, thread-safe in-memory caching library for Rust inspired by Java's Caffeine, supporting size-aware eviction, time-to-live (TTL), and time-to-idle (TTI).

- **[Twemproxy (nutcracker)](https://github.com)**  
  Fast, lightweight proxy built by Twitter for Memcached and Redis protocols that reduces open connections to backend cache servers and handles consistent hashing shards.

### Additional Strong Open-Source Options

- **[Apache Geode](https://github.com)** — Low-latency, distributed in-memory data management system providing continuous querying, transactional consistency, and WAN replication.
- **[Infinispan](https://github.com)** — Distributed in-memory key-value data store and cache from Red Hat supporting JCache, Hot Rod, and multi-site replication.
- **[BadgerDB](https://github.com)** — Fast, embeddable key-value store written in pure Go separating keys (in memory/LSM) from values (on SSD) for minimal RAM footprint.
- **[RocksDB](https://github.com)** — High-performance embeddable persistent key-value storage engine featuring configurable block caches, bloom filters, and write buffers.
