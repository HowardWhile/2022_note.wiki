# Windows

## 遠端桌面多開的方法

https://weirenxue.github.io/2021/06/13/rdp_windows_10_multi/

[RDPWrap](https://github.com/stascorp/rdpwrap/releases)

### 連線數量的問題?

![image-20220119162404159](pic/Windows/image-20220119162404159.png)



http://blog.itpub.net/9252210/viewspace-590677/

增加连接数量，即设置可连接的数量多些默认情况下允许远程终端连接的数量是2个用户，我们可以根据需要适当增加远程连接同时在线的用户数。

单击`开始→运行`，输入`gpedit.msc`打开组策略编辑器窗口，依次定位到`计算机配置→管理模板→Windows 组件→遠程桌面服務→連接→限制連接的數量`，再双击右侧的“限制连接数量”，将其TS允许的最大连接数设置大一些即可。**記得要重新開機**

![image-20220119162519352](pic/Windows/image-20220119162519352.png)

