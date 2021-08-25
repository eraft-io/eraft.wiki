add spdlog to project

#### add spdlog lib
```
git clone --branch v1.9.2 https://github.com.cnpmjs.org/gabime/spdlog.git
cd spdlog && mkdir build && cd build
cmake .. && make -j && make install

```
TODO: add this to dockerfile

#### usage

// Must: define SPDLOG_ACTIVE_LEVEL before `#include "spdlog/spdlog.h"`

```
#define SPDLOG_ACTIVE_LEVEL SPDLOG_LEVEL_TRACE 
#include "spdlog/spdlog.h"
#include "spdlog/sinks/stdout_sinks.h"

void source_info_example()
{
    auto console = spdlog::stdout_logger_mt("console");
    spdlog::set_default_logger(console);
    spdlog::set_pattern("[source %s] [function %!] [line %#] %v");

    SPDLOG_LOGGER_INFO(console, "log with source info"); // Console: "[source example.cpp] [function source_info_example] [line 10] log with source info"
    SPDLOG_INFO("global log with source info"); // Console: "[source example.cpp] [function source_info_example] [line 11] global logger with source info"

    console->info("source info is not printed"); // Console: "[source ] [function ] [line ] source info is not printed"
}
```