The first thing after you get this code is build (todo: build page url), after that, you need to study the startup process of kvserver.

![1.bootflow](https://lanshiren.oss-cn-beijing.aliyuncs.com/eraft/eraft-kvserver-bootflow.svg)

In this program, we have three threads - (main thread、raft worker thread、storeworker thread), the figure(1) above shows
the start-up process of our whole program.
