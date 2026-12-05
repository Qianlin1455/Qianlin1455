<p align="center">
  <img src="./assets/profile-header.svg" alt="Qianlin — Go Backend Developer" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" />
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis" />
  <img src="https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" alt="Kafka" />
</p>

---

## 👨‍💻 About Me

- 🎓 Software Engineering Undergraduate
- 💻 Focused on **Go Backend Development**
- ⚙️ Interested in **Distributed Systems & Network Programming**
- 🤖 Exploring **AI Agent Runtime & AI Infrastructure**
- 🌱 Learning through building systems and contributing to open source.

## 🚀 Featured Projects

### 01. [Go-Server](https://github.com/Qianlin1455/Go-Server)

**Asynchronous Source Import & AI-powered Code Q&A**

A Go backend system for asynchronous GitHub repository importing and evidence-grounded code Q&A.

- Transactional Outbox + Kafka for reliable asynchronous messaging.
- Redis + MySQL for idempotency, caching and rate limiting.
- Lease Token, retry and recovery mechanisms for fault-tolerant workers.
- Evidence-based AI Q&A with server-side citation validation.

**Engineering Results**

- 8-worker stress test: 192/192 tasks completed.
- Throughput improved from 1.769 to 54.412 tasks/min after concurrency and deadlock optimizations.

`Go` `Gin` `MySQL` `Redis` `Kafka`

### 02. [Distributed KV Storage](https://github.com/Qianlin1455/Distributed_KV_Storage_System)

**Raft-based Distributed Key-Value Storage**

A C++ distributed KV store built around the Raft consensus algorithm.

- Leader Election, Log Replication and Majority Commit.
- Fast Backup and conflict resolution.
- Linearizable reads with Read Barrier.
- Request deduplication and state machine.
- Raft persistence and recovery.

`C++17` `Raft` `Protobuf` `RPC`

### 03. [MPRPC](https://github.com/Qianlin1455/MPRPC)

**Lightweight C++ RPC Framework**

A lightweight RPC framework built on TCP and Protocol Buffers.

- Custom RPC framing and serialization.
- Service and method registration.
- Synchronous and asynchronous RPC calls.
- Timeout handling and shared IO thread pool.

`C++17` `TCP` `Protobuf` `Muduo`

## 🌟 Open Source Contributions

**Apache Dubbo Admin**

[PR #1653 — Generic Invoke Improvements](https://github.com/apache/dubbo-admin/pull/1653)

- Fixed `char` default value generation.
- Improved overloaded method matching in UI Mock.
- Added Vue / MSW automated tests.
- Integrated frontend unit tests into CI.

## 🧰 Technology

| Category | Technologies |
|:--|:--|
| Languages | Go, C++17, Python |
| Backend | Gin, GORM, MySQL, Redis, Kafka |
| Networking | TCP, RPC, Protobuf, gRPC |
| Infrastructure | Linux, Docker, Git |
| Interests | Distributed Systems, Microservices, Agent Runtime |

## 📊 GitHub Statistics

<div align="center">

<img height="160" src="https://github-readme-stats.vercel.app/api?username=Qianlin1455&show_icons=true&hide_border=true&theme=transparent&rank_icon=github" />

<img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Qianlin1455&layout=compact&hide_border=true&theme=transparent" />

</div>

---

<div align="center">

**Build reliable systems. Understand how things work.**

</div>
