<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
    <img alt="Qianlin profile header" src="./assets/header-dark.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <sub><i>Build reliable backend systems, one clean abstraction at a time.</i> · <a href="https://github.com/Qianlin1455">@Qianlin1455</a></sub>
</p>

---

### 🚀 Featured Projects

#### [Go-Server](https://github.com/Qianlin1455/Go-Server) — 基于 GitHub 源码导入的异步 AI 问答服务
`Go` · `Gin` · `GORM` · `MySQL` · `Redis` · `Kafka` · `Docker`
- **异步一致性：** 基于 **Kafka + MySQL Transactional Outbox** 实现仓库源码版本化异步导入，保障任务投递与状态一致。
- **并发与幂等控制：** 结合 MySQL 唯一约束、Redis `SETNX`、**Lease Token** 与 CAS 状态机，解决重复提交、任务租约与异常接管问题。
- **高可用与证据问答：** 实现支持 `Retry-After` 的指数退避重试、Worker 优雅关闭，以及基于 `EvidenceID` 校验的源码证据问答。

#### [Distributed_KV_Storage_System](https://github.com/Qianlin1455/Distributed_KV_Storage_System) — 基于 Raft 的分布式 KV 存储系统
`C++17` · `Protobuf` · `Raft`
- 独立实现 Raft 核心协议（Leader 选举、日志复制、多数派提交、Fast Backup 与快照接口）。
- 基于 `fsync` + `rename` 实现日志与元数据原子持久化，支持客户端请求幂等去重与线性一致性读。

> 其他底层练习：[MPRPC](https://github.com/Qianlin1455/MPRPC)（基于 TCP + Protobuf 的轻量级 C++ RPC 框架）

### 🌱 Open Source

- **Apache Dubbo Admin** — 贡献泛化调用参数校验及 `Long` 精度修正相关 PR（已合入）

### 📫 Contact

- **Email:** your-email@example.com
