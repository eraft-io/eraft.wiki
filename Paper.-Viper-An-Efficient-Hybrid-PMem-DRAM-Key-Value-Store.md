#### 概述
这篇文章是 VLDB2021 的文章，作者实现了一个混合 PMem-DRAM 的 kv 数据库叫做 Viper。

Viper 性能比只使用 PMem 或者基于磁盘的 KVSs 写要快 4-18x，get 性能也有很大的提升。

#### 背景

最开始作者拿出了一批数据，对比了 DRAM、PMem、SSD 的读写带宽，以及读写延迟 (Latency) 这个延迟包括顺序和随机的读写数据。

![viper001](https://github.com/eraft-io/eraft-io.github.io/raw/master/figures/viper001.png)

从表中我们可以看到 PMem 随机读的延迟比 DRAM 高了 2.5 倍，随机写更是高了快 5 倍。虽然  Pmem 带宽比不上 DRAM，但是比 SSD 还是高出一大截的。

![viper002](https://github.com/eraft-io/eraft-io.github.io/raw/master/figures/viper002.png)

上图是 DRAM 和 PMem 多线程测试顺序和随机写的数据，可以看到，顺序写在线程数量少的时候 DRAM 和 PMem 性能差不多，线程数量多了之后才开始体现出 DRAM 的性能优势。不过对于随机写，我们可以看到线程数量少的时候 PMem 的性能就差于 DRAM，而且随着线程数量增多，这种差距会逐渐拉开。

同时，作者发现 4KB 对齐的写入可以获得最低的延迟，上图最右，所以，作者设计了如下的 PMem 存储布局。

![viper003](https://github.com/eraft-io/eraft-io.github.io/raw/master/figures/viper003.png)

每个 VPage 页面大小为 4KB

#### 架构

Viper 由三个主要的组成部分，包括持久化的 VBlocks、VPages，以及内存里面的 Offset Map。
![viper004](https://github.com/eraft-io/eraft-io.github.io/raw/master/figures/viper004.png)



#### 实验

Viper [https://github.com/hpides/viper](https://github.com/hpides/viper) 测试

拉代码
```
git clone https://github.com/hpides/viper.git
cd viper
mkdir build; cd build
cmake ..
```
这里如果国内下载依赖很慢可以修改
```
# CONCURRENTQUEUE
if (NOT ${VIPER_CONCURRENT_QUEUE_PROVIDED})
    include(FetchContent)
    FetchContent_Declare(
            concurrentqueue
            // 改成国内仓库
            GIT_REPOSITORY https://github.com.cnpmjs.org/cameron314/concurrentqueue.git
            GIT_TAG v1.0.3
    )
    FetchContent_MakeAvailable(concurrentqueue)
    target_link_libraries(viper INTERFACE concurrentqueue)
endif()
```






