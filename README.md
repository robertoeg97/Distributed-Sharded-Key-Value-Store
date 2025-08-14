# Distributed Sharded Key-Value Store

Due to academic integrity, the project source code and detailed report are private. This public summary outlines the core objectives, challenges, and achievements. Code/reports cannot be shared, even on request.

## Project Overview

This project implements a fault-tolerant, sharded key-value store using distributed consensus and transactional protocols. The system is designed to provide strong consistency, high availability, and scalability by partitioning data (sharding) across multiple replica groups, each coordinated via a consensus protocol (Raft, in my implementation). The project is built using the [dslabs](https://github.com/emichael/dslabs) distributed systems framework.

**Key Features:**
- **Sharding:** Keys are partitioned into shards, each managed by a replica group for horizontal scalability.
- **Dynamic Reconfiguration:** Shards can be migrated between groups to balance load or handle membership changes, supporting elasticity and operational flexibility.
- **Fault Tolerance:** Each replica group uses a consensus protocol (Raft) to tolerate server and network failures, ensuring high availability.
- **Transactional Support:** Implements two-phase commit for cross-shard transactions, ensuring linearizability and deadlock-freedom for multi-key operations.
- **Configurable Shard Master:** A replicated service that manages shard-to-group assignments and supports dynamic group membership.
- **Linearizability:** All operations (including transactions) appear atomic and consistent, even under failures or reconfiguration.
- **Deadlock Avoidance:** Global lock ordering and careful protocol design prevent deadlocks during distributed transactions.
- **At-Most-Once Semantics:** Ensures client requests are executed exactly once, even in the presence of retries or failures.
- **Extensive Testing:** The system is validated under simulated failures, reconfigurations, and concurrent transactions.

## High-Level Architecture

- **ShardMaster:** Maintains the mapping of shards to replica groups and handles configuration changes (join, leave, move). Replicated using Raft for fault tolerance.
- **ShardStoreServer:** Each server runs as part of a replica group, maintaining local state and participating in consensus for operation ordering and reconfiguration. Handles shard migration and transaction coordination.
- **ShardStoreClient:** Clients interact with the system by querying the ShardMaster for configuration and sending requests to the appropriate replica group. Supports both single-key and transactional operations.
- **Consensus Layer:** Built on a Raft implementation (from a previous project), ensuring all servers in a group agree on the sequence of operations and configuration changes.
- **Transactional Layer:** Implements two-phase commit for distributed transactions, with coordinator and participant roles distributed across shards.

## Learning Outcomes

- **Distributed Consensus:** Deepened understanding of consensus protocols (Raft/Paxos) and their application in real-world systems.
- **Sharding & Scalability:** Gained experience in designing scalable, partitioned storage systems with dynamic reconfiguration.
- **Transactional Systems:** Implemented distributed transactions with two-phase commit, addressing challenges like linearizability and deadlock prevention.
- **Fault Tolerance:** Built systems resilient to server and network failures, with strong consistency guarantees.
- **System Design:** Practiced modular, testable design in a complex distributed environment.
