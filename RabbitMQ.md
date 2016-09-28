> RibbitMQ 官网

[http://www.rabbitmq.com/](http://www.rabbitmq.com/ "http://www.rabbitmq.com/")

> Redis Desktop Manager 桌面管理工具

[https://redisdesktop.com/](https://redisdesktop.com/ "https://redisdesktop.com/")

> RabbitMQ Web 管理工具

[http://www.rabbitmq.com/management.html](http://www.rabbitmq.com/management.html "http://www.rabbitmq.com/management.html")

> NuGet

    Install-Package RabbitMQ.Client

> CSDN RabbitMQ从入门到精通

[http://blog.csdn.net/column/details/rabbitmq.html](http://blog.csdn.net/column/details/rabbitmq.html "http://blog.csdn.net/column/details/rabbitmq.html")

> RabbitMQ持久化机制

[http://www.tuicool.com/articles/6nIBBjN](http://www.tuicool.com/articles/6nIBBjN "http://www.tuicool.com/articles/6nIBBjN")

> RabbitMQ 官网Git地址

- [https://github.com/rabbitmq](https://github.com/rabbitmq "https://github.com/rabbitmq")
- Get Start代码：[https://github.com/rabbitmq/rabbitmq-tutorials](https://github.com/rabbitmq/rabbitmq-tutorials "https://github.com/rabbitmq/rabbitmq-tutorials")


> RabbitMQ 服务端启动

    rabbitmq-service install
	rabbitmq-service enable
	rabbitmq-service start

> 查看状态

    rabbitmqctl status

> Note没有连接上

显示node没有连接上，需要到C:\Windows目录下，将.erlang.cookie文件，拷贝到用户目录下 C:\Users\{用户名}，这是Erlang的Cookie文件，允许与Erlang进行交互

> RabbitMQ Server显示用户名

    rabbitmqctl list_users

> 创建用户并分配权限

    rabbitmqctl  add_user  yy  hello!
	rabbitmqctl  set_permissions  yy  ".*"  ".*"  ".*"
	rabbitmqctl  set_user_tags yy administrator
上面的一条命令添加了一个名为yy的用户，并设置了密码hello！，下面的命令为用户yy分别授予对所有消息队列的配置、读和写的权限。

> 删除默认的guest用户

    rabbitmqctl delete_user guest

> 修改密码

    rabbitmqctl change_password {username}  {newpassowrd}

> 查看所有的消息队列，以及里面的消息个数

    rabbitmqctl list_queues

> 列出所有的绑定

    rabbitmqctl list_bindings

> 消息响应忘掉了BasicAck这个方法,这个错误很常见,但是后果很严重. 当客户端退出时,待处理的消息就会被重新分发,但是RabitMQ会消耗越来越多的内存,因为这些没有被应答的消息不能够被释放。调试这种case，可以使用rabbitmqct打印messages_unacknoledged字段

    rabbitmqctl list_queues name messages_ready messages_unacknowledged
	Listing queues ...
	hello    0       0
	...done.

> 注意事项

1. 队列的名称只能有一个，不能重名，定义了之后进行属性修改不成立，RabbitMQ不允许我们使用不同的参数重新定义一个已经存在的同名队列
2. RabbitMQ消息模型的核心思想就是生产者不会将消息直接发送给队列。


> RabbitMQ 管理界面

- RabbitMQ还有一个管理界面，通过该界面可以查看RabbitMQ Server 当前的状态，该界面是以插件形式提供的，并且在安装RabbitMQ的时候已经自带了该插件。需要做的是在RabbitMQ控制台界面中启用该插件，命令如下：

    `rabbitmq-plugins enable rabbitmq_management`

- 现在，在浏览器中输入 http://server-name:15672/ server-name换成机器地址或者域名，如果是本地的，直接用localhost（RabbitMQ 3.0之前版本端口号为55672）在输入之后，弹出登录界面，使用我们之前创建的用户登录。

> 通过一个无参数的queueDeclare()方法为我们创建一个非持久的、唯一的、能自动删除的队列与队列名称

`String queueName = channel.QueueDeclare().QueueName;`

queueName包含一个随机队列名称，比如它可能看起来像 amq.gen-dZSkuRBpSTpuHBlQBXc1rQ 的随机串 。



> Exchange

- 列出Exchange命令

    `rabbitmqctl list_exchanges`

- 4种类型：direct、topic、headers、fanout
	- direct：
	- topic：
	- headers：
	- fanout：

> 持久的、自动删除的

- 当把Exchange和Queues设置成持久的、自动删除的时候，当里面有消息的时候数据会持久而不会自动删除，当数据发送出去后，则会自动删除

