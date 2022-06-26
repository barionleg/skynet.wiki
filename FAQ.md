## 安装问题
1. Skynet 应当使用哪个版本的 Go 进行编译？
   * 当前使用 Go 1.0.2 进行开发。
2. Skynet 支持 Windows 吗？
   * 当前不支持 windows，守护进程的工作方式，以及服务接受信号控制采用 unix/linux/osx 的方式。如果你能够让它在 Windows 上运行起来，我们很乐意接受 pull-requests。
installation problem
Which version of Go should Skynet be compiled with?
Currently developing with Go 1.0.2.
Does Skynet support Windows?
Windows is currently not supported, the way daemons work, and the way services receive signal control using unix/linux/osx. If you can get it working on Windows, we'd love to accept pull-requests.
## 基础
1. 什么是 Skynet？
   * 它是一个用于构建高可用服务和集群的框架。它允许客户端不再担心服务在哪里，是否已经宕机，它们会自动平衡其内部的连接池，以便适配集群中的变化。
Base
What is Skynet?
It is a framework for building highly available services and clusters. It allows clients to stop worrying about where the service is and if it has gone down, and they automatically balance their internal connection pool to adapt to changes in the cluster.
contribute
## 贡献
1. 我能为 Skynet 做贡献吗？
    * 当然可以，请 fork 版本库并提交 pull-request。
Can I contribute to Skynet?
Sure, please fork the repository and submit a pull-request.


