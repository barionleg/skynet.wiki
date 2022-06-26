为了帮助模拟真实环境，设置 [Vagrant](http://vagrantup.com/) 和样例来模拟一个虚拟的部署。

[Vagrant](http://vagrantup.com/) 提供了脚本化建立和提供多个无界面 [VirtualBoxes](http://www.virtualbox.org) 的途径。

## VirtualBox
#### 安装 Virtualbox
* 可以在 [http://www.virtualbox.org](http://www.virtualbox.org) 找到

## Vagrant
##### 安装 Vagrant
* 可以在 [http://vagrantup.com](http://vagrantup.com) 找到

##### 设置 Vagrant Box
<pre>
vagrant box add lucid64 http://files.vagrantup.com/lucid64.box
</pre>

## Skynet
在例子目录，有一个 Vagrantfile 配置模拟了 5 个 主机/节点。可以在 Vagrantfile 顶部调整这个数值的变量。

##### 部署
可以在例子目录中运行下面的命令来部署全部的 5 个节点。

注意，首次运行这个时会需要相当长的事件，因为将下载 git、mercurial、go、doozer、mongodb、skynet 和它们的全部相关依赖，不过其后的启动会快很多。

<pre>
vagrant up
</pre>

如果希望独立的启动没一个实例（对于第一次启动，这是更好的方式。等待 5 个实例启动将是很长的时间。）可以指定希望启动的实例的名字（skynet1-skynet5）。

<pre>
vagrant up skynet1
vagrant up skynet1 skynet2
</pre>

##### 重启
可以使用 relaod 命令重启实例，也可以选择特定的实例重启。

<pre>
vagrant reload
vagrant reload skynet1 skynet2
</pre>

##### 关闭
可以使用 halt 命令关闭实例，也可以选择特定的实例关闭。

<pre>
vagrant halt
vagrant halt skynet1 skynet2
</pre>

##### 访问通道
可以使用 vagrant 的 ssh 命令登录进入每个 box，以便检查日志或进行调试。

<pre>
vagrant ssh skynet1
</pre>

##### 从混乱中恢复
如果感觉主机/节点已经完全被弄乱了，可以用下面的命令清除部署以便从问题中恢复：

<pre>
vagrant destroy skynet1
vagrant up skynet1
</pre>

跟之前一样，初始化将会花一些时间，所有的东西需要下载并重建（VirtualBox 不需要）。如果没有指定节点名称，那么所有的节点都将被干掉，这可能不是你所希望的。

##### 部署

Inside the top of examples/Vagrantfile you can set the branch you wish to be deployed and a boolean flag for whether to force vagrant to update your skynet repo and rebuild the services in case you want to deploy your current branch

You can also set your [Environment Variables](Environment-Variables) so that locally started services/daemons/dashboards/clients connect to your vagrant setup, so that you can utilize the doozer and mongo installs on your vagrant host. The ip addresses are 192.168.126.10\<instance\> (example: 192.168.126.101 is skynet1 the master node with mongodb and doozer installed on it)

##### Playing around with examples
In the examples directory you can find examples/service an example service which just upcases the string it's sent, and examples/testing/fibonacci/fibservice an example service that calls other instances of itself to return the number at the specified index in the fibonacci series.

Both of these are deployed as part of the vagrant example.

If you check out the examples/testing/vagranttests directory there is a script that on loop requests random data from these 2 services and validates their responses, when killed with Ctrl-C it will spit out the number of requests sent, time run, average requests per second, and the number of successful vs failed requests.

It takes a --doozer flag of the doozer instance to connect to. As well as an optional number of concurrent requests to make

<pre>
go build
./vagranttests --doozer=192.168.126.101:8046 --requests=10

============================================================================
Completed in 2144 Milliseconds, 1907.182836 Requests/s

Total Requests: 4089, Successful: 4089 (100%), Failed: 0 (0%)
</pre>

From here it's up to you, ssh in kill some services or kill -9 some services and watch them restart and continue on as if nothing happened. Use the [Sky](Sky) command to deploy new instances and watch them start taking requests, unreqister/register services, stop them etc.

Checkout the [Dashboard](Dashboard) at **http://192.168.126.101** in your browser to watch it live update as all this is taking place