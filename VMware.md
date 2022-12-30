# VMware
## 怎麼從WorkStation匯出可以匯入到ESXi的虛擬機

https://lin0204.blogspot.com/2018/02/workstationesxiovf-esxi.html

要先變更原先虛擬機的硬體相容性，選成對應的虛擬機版本

![image-20220118103548321](pic/VMware/image-20220118103548321.png)

![image-20220118103656310](pic/VMware/image-20220118103656310.png)

![image-20220118104006805](pic/VMware/image-20220118104006805.png)





## 怎麼匯入虛擬機到ESXi

http://webnas.bhes.ntpc.edu.tw/wordpress/wp-content/uploads/2018/10/16.ESXi%E5%8C%AF%E5%87%BA%E5%8C%AF%E5%85%A5%E8%99%9B%E6%93%AC%E6%A9%9F.pdf

![](pic/VMware/Pasted%20image%2020220119081936.png)

![image-20220119082241608](pic/VMware/image-20220119082241608.png)


## 怎麼在ESXi上裝虛擬機

http://webnas.bhes.ntpc.edu.tw/wordpress/wp-content/uploads/2018/10/11.%E4%BB%A5ESXi%E5%BB%BA%E7%AB%8B%E8%88%87%E5%AE%89%E8%A3%9D%E8%99%9B%E6%93%AC%E6%A9%9FWindows.10.pdf



## 有關ESXi的網路設定
### NAT設定
建議是使用軟路由[pfSense](pfSense.md)



## 硬體版本不支援?

![](pic/Pasted%20image%2020221230113100.png)

如果出現這個問題的畫可以這樣解決

![image-20221230113221642](pic/VMware/image-20221230113221642.png)

![image-20221230113235745](pic/VMware/image-20221230113235745.png)

跟改虛擬機的相容性