# Welcome to the eraft wiki!

eraft
Raft library implemented by C++, inspired by etcd golang version

Overview
Raft is a protocol with which a cluster of nodes can maintain a replicated state machine. The state machine is kept in sync through the use of a replicated log. For more details on Raft, see "In Search of an Understandable Consensus Algorithm" (https://raft.github.io/raft.pdf) by Diego Ongaro and John Ousterhout.

## Links

- [how to build](https://github.com/eraft-io/eraft/wiki/1.how-to-build-eraft)
- [kvserver boot flow](https://github.com/eraft-io/eraft/wiki/2.kvserver-boot-flow)
- [leader election flow](https://github.com/eraft-io/eraft/wiki/3.Leader-election-flow)
- [log replication](https://github.com/eraft-io/eraft/wiki/4.Log-replication-flow)
- [Cluster membership changes](https://github.com/eraft-io/eraft/wiki/4.Cluster-membership-changes)