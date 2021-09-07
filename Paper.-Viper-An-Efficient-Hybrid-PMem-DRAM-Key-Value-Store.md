这篇文章是 VLDB2021 的文章，作者实现了一个混合 PMem-DRAM 的 kv 数据库叫做 Viper。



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






