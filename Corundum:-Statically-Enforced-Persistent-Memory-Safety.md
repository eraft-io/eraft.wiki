### 概述

持计划内存以快，字节寻址为优势，基于它可以构建出复杂的持久化的数据结构，他们能容忍系统失败。

传统基于 C,C++,Java,Go 语言的库，虽然简化了持久化内存编程，但是也需要开发人员学习复杂的规则来确保正确性。

为此，文章提出了 Corundum 一个基于 Rust 语言的 PM 编程接口，可以让开发这开发出安全，并且性能高于 PMDK，Atlas，Mnemosyne 和 go-pmem 等数据库。

论文地址 [https://doi.org/10.1145/3445814.3446710](https://doi.org/10.1145/3445814.3446710)

### Corundum 中重定义 Rust 中的类型，智能指针相关以及互斥锁。

![https://github.com/eraft-io/eraft-io.github.io/raw/master/figures/Corundum001.png](https://github.com/eraft-io/eraft-io.github.io/raw/master/figures/Corundum001.png)

### 实现的一些基准测试的结构，用来做对比实验

![https://github.com/eraft-io/eraft-io.github.io/raw/master/figures/Corundum002.png](https://github.com/eraft-io/eraft-io.github.io/raw/master/figures/Corundum002.png)

### Corundum 基本操作的耗时统计数据
![https://github.com/eraft-io/eraft-io.github.io/raw/master/figures/Corundum003.png](https://github.com/eraft-io/eraft-io.github.io/raw/master/figures/Corundum003.png)

### 对比其他持久化内存库(性能对比)
![https://github.com/eraft-io/eraft-io.github.io/raw/master/figures/Corundum004.png](https://github.com/eraft-io/eraft-io.github.io/raw/master/figures/Corundum004.png)

### Corundum 随着压测线程数变多的性能扩展性数据
![https://github.com/eraft-io/eraft-io.github.io/raw/master/figures/Corundum005.png](https://github.com/eraft-io/eraft-io.github.io/raw/master/figures/Corundum005.png)



