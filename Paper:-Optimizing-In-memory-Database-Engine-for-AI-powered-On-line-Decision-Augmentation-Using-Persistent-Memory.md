
这篇文章主要是做 PMEM 上的 AI 应用研究，我们主要关注作者实现的分布式内存数据库 FEDB（用于特征工程的内存数据库）。作者在 PMEM 上实现了一个持久化的 skiplist，并且用它和 DRAM+SSD 的传统内存数据库对比。PMEM 版本的 FEDB 可以将尾部延迟缩短 19.7%，数据库恢复时间缩短 99.7%，成本减少了 58.4%。

下面是他们整个 OLDA (在线决策扩充)系统的架构

![OLDA_SYS](https://github.com/eraft-io/eraft-io.github.io/raw/master/figures/fedb_001.png)

他们系统最核心存储就是架构里面的 In-memory Database(FEDB) 了，这种 AI 系统特征数据的量一般是很大的，而且在线业务又希望以特别快的速度访问这些数据，如果这个架构把他们的 FEDB 顶在了最前面，API Server 就直接接用户请求过来往这个数据库里面读写，压力还是很大的，这个数据库必须设计成分布式高可用的，但是论文没有提到他们的分布式方案（这不是论文重点）。他们还把冷数据通过 kafka 发送到冷库 HDFS，这个可以做极端情况下的容灾。

还有一个重要的点就是 Intel AEP 的具体用法，见下图

![aep 使用方式](https://github.com/eraft-io/eraft-io.github.io/raw/master/figures/fedb_002.png)

1. Memory Mode：在这种模式下，DRAM+AEP一起呈现为大容量内存，总容量为AEP的容量，DRAM被用作cache，对系统不可见，注意这种模式下内存是非持久性的，即断电后内容就丢失。 

2. App Direct模式：在这种模式下，AEP呈现为pmem持久性内存设备（/dev/pmem），系统看到的内存是DRAM，应用通过操作pmem设备来读写AEP。目前主流的文件系统ext4, xfs 都支持Direct Access的选项（-o dax),  当挂载完成后并且映射完地址空间后，读写就通过Load/Store的内存指令来进行，绕过了传统的文件系统或者块设备访问路径，应用程序可以直接绕过内核的系统调用直接访问到 pmem。

下面就是他们 FEDB 的架构了，看起来这个系统还是比较传统的设计方案，分布式协调走的 zookeeper。存储引擎里面有日志和快照模块，存储引擎还提供了表的概念。FEQL 层就是 Parser 解析器，这里文章中说他们定义了自己的类SQL语言 FEQL，还有 SQL 优化器，执行计划，执行器这些数据基本的功能。这个架构没啥借鉴，我们基于 multi-raft 应该可以设计出比这个更好的引擎来。

![old_arch](https://github.com/eraft-io/eraft-io.github.io/raw/master/figures/fedb_003.png)

下面这个图就是最最核心的东西了，这玩意儿是基于 PMEM 和 DRAM 设计的一个双层的持久化 skiplist 结构。我们可以看到除了部分上层指针，下面大部分数据都存储在 pmem 上，这样的设计是可以直接在上面设计存储引擎的，重要的数据都持久化了，我们都不需要 WAL 这种东西了，崩溃后恢复流程贼快。这个结构实现的代码在 https://github.com/4paradigm/pskiplist ，这个代码值得研究下。

![p_mem_skiplist](https://github.com/eraft-io/eraft-io.github.io/raw/master/figures/fedb_004.png)

下面就是对比了一下使用 PMEM 的方式

![pmem_usage](https://github.com/eraft-io/eraft-io.github.io/raw/master/figures/fedb_005.png)

作者实现的是第三种，他们基于 pmem 实现了一个持久性的 skiplist，还集成到了双层 skiplist 里面。他们做了和 DRAM 和 SSD 的对比实验，发现这种方法不仅消除了日志同步对性能的负面影响，还在加速了系统重启恢复的过程。

第三种也是 eraft 后续优化实现需要着重借鉴的方式。

下图是他们性能图里面一些实现方案简称的解释

![table](https://github.com/eraft-io/eraft-io.github.io/raw/master/figures/fedb_007.png)

下面是性能测试，我们可以看到第三种方式实现的是超过了内存中其他实现了，当然，完全吊打之前的磁盘数据库实现。
![lantency](https://github.com/eraft-io/eraft-io.github.io/raw/master/figures/fedb_006.png)

还有一张恢复时间测试结果

![reoovery_time](https://github.com/eraft-io/eraft-io.github.io/raw/master/figures/fedb_008.png)


- 论文地址: https://www.comp.nus.edu.sg/~hebs/pub/ai-dcpmm-vldb21.pdf
- Pmem 官网: https://pmem.io
- 阿里云持久化内存使用: https://help.aliyun.com/document_detail/188251.html


 
