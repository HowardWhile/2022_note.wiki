# kafka
## windows 上使用kafka
https://ithelp.ithome.com.tw/articles/10217344

- **Address**

```c++
10.176.44.171:9092
10.176.44.172:9092
10.176.44.173:9092
```

- **topic**

`gl-cnc-vibration`



### 訂閱

```powershell
cd ~/scoop/apps/kafka/current/bin/windows/
./kafka-topics.bat --list --bootstrap-server 10.176.44.171:9092
```



### 發送訊息

```powershell
cd ~/scoop/apps/kafka/current/bin/windows/
./kafka-console-consumer.bat --bootstrap-server 10.176.44.171:9092 --topic gl-cnc-vibration --from-beginning
./kafka-console-consumer.bat --bootstrap-server 10.176.44.171:9092 --topic gl-cnc-vibration
```



## C# kafka

https://github.com/confluentinc/confluent-kafka-dotnet/

![image-20220819165958322](C:\Users\HOW\AppData\Roaming\Typora\typora-user-images\image-20220819165958322.png)

```c#
var conf = new ProducerConfig { BootstrapServers = this.tbox_address.Text };
using (var p = new ProducerBuilder<Null, string>(conf).Build())
{
	p.Produce(this.tbox_topic.Text, new Message<Null, string> { Value = this.tbox_message.Text });
	p.Flush(TimeSpan.FromSeconds(10));
}
```

# [Home](Home)