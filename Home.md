# Welcome to the eraft wiki!

eraft
Raft library implemented by C++, inspired by etcd golang version

Overview
Raft is a protocol with which a cluster of nodes can maintain a replicated state machine. The state machine is kept in sync through the use of a replicated log. For more details on Raft, see "In Search of an Understandable Consensus Algorithm" (https://raft.github.io/raft.pdf) by Diego Ongaro and John Ousterhout.

## multi-raft base kv system architecture

![eraft kv](https://raw.githubusercontent.com/eraft-io/eraft-io.github.io/master/figures/Multi-Raft.png)

## Links

- [How to build](https://github.com/eraft-io/eraft/wiki/1.how-to-build-eraft)
- [Kvserver boot flow](https://github.com/eraft-io/eraft/wiki/2.kvserver-boot-flow)
- [Leader election flow](https://github.com/eraft-io/eraft/wiki/3.Leader-election-flow)
- [Cluster membership changes](https://github.com/eraft-io/eraft/wiki/4.Cluster-membership-changes)
- [Leadership transfer](https://github.com/eraft-io/eraft/wiki/5.Leadership-transfer)
- [Log replication](https://github.com/eraft-io/eraft/wiki/6.Log-replication-flow)
- [Recovery](https://github.com/eraft-io/eraft/wiki/7.Recovery)
- [Rate Limiter](https://github.com/eraft-io/eraft/wiki/8.Rate-Limiter)

## Contact Us

- [dev group mail list](https://github.com/eraft-io/eraft/wiki/eraft-dev-group-mail-list)

## Join Dev Group

- [current todo list](https://github.com/eraft-io/eraft/wiki/TODO-List)

