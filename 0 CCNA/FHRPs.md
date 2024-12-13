First Hop Redundancy Protocols
![[Pasted image 20241203053552.png]]
預設的網路掛掉的時候FHRP可以讓其他routers當作備案

virtual ip會設在兩個routers上，產生virtual mac
預設router掛掉的時候備案router發送gratuitous arp給switches更新資訊(virtual mac address)
gratuitous arp
沒有收到arp request 直接boardcast的arp reply
![[Pasted image 20241203055202.png]]
![[Pasted image 20241203061449.png]]

### HSRP
hot standby router protocol
只用 在cisco上
版本1跟2不相容 一定要用同個版本
只使用一組virtual IP 跟virtual mac
![[Pasted image 20241203055701.png]]
![[Pasted image 20241203062324.png]]
priority越高就是預設router
preempt指令只有在priority較高的情況下才會生效
### VRRP
virtual router redundancy protocol

不限cisco設備
跟HSRP差不多只是使用的名稱不一樣
active> master
standby> backup
![[Pasted image 20241203063813.png]]

### GLBP
gateway load balancing protocol

Cisco設備專用
!!!跟前兩個不同的是同一個VLAN的設備不一定要用同個預設router，前兩個protocols只要在同個subnet下就要用同一個預設router
![[Pasted image 20241203061224.png]]

