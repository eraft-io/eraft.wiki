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

下图 VPage 里面具体怎么存储数据条目的示例
![viper005](https://github.com/eraft-io/eraft-io.github.io/raw/master/figures/viper005.png)

客户端请求写一个新的 Block 流程

![viper006](https://github.com/eraft-io/eraft-io.github.io/raw/master/figures/viper006.png)

viper put 操作具体的算法描述

![viper007](https://github.com/eraft-io/eraft-io.github.io/raw/master/figures/viper007.png)

Viper 对比 pmemkv FASTER uTree PMem-RocksDB 的一些数据结果

![viper008](https://github.com/eraft-io/eraft-io.github.io/raw/master/figures/viper008.png)

![viper009](https://github.com/eraft-io/eraft-io.github.io/raw/master/figures/viper009.png)

![viper010](https://github.com/eraft-io/eraft-io.github.io/raw/master/figures/viper010.png)

![viper011](https://github.com/eraft-io/eraft-io.github.io/raw/master/figures/viper011.png)

![viper012](https://github.com/eraft-io/eraft-io.github.io/raw/master/figures/viper012.png)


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

...

# VIPER PLAYGROUND
if (${VIPER_BUILD_PLAYGROUND})
    add_executable(playground playground.cpp)
    # 注意加上 -mlcwb
    target_compile_options(playground PRIVATE -march=native -mlcwb -pthread)
    message(STATUS "Build type: ${CMAKE_BUILD_TYPE}")
    if (CMAKE_BUILD_TYPE MATCHES Release)
        message(STATUS "BUILDING RELEASE")
        target_compile_options(playground PRIVATE -O3 -Ofast -mtune=native)
    endif()

    target_link_libraries(playground viper pthread)
endif()

```






