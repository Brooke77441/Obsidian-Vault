IP不夠所以有了IPv6，(IPv4大概有40億個IP 2^32)

IPv4: 32 bits
IPv6: 128 bits

#### Prefix
/64 prefix
![[Pasted image 20241205054033.png]]

每一組16bits 一個數字4bits
![[Pasted image 20241205054219.png]]
![[Pasted image 20241205054330.png]]

#### 16進位換算
![[Pasted image 20241205053118.png]]
![[Pasted image 20241205053206.png]]

#### 省略IPv6
開頭的0可以省略
雙冒號代表略過0000:: 一組IP只能用這種方式略過一次
總過有8組

SYNTAX:
ipv6 unicast-routing
(no) ipv6 address 
dual-stack IPv4跟IPv6可以一起設定

#### EUI-64
extended unique identifier
讓48bits的mac address變成64bits(host portion)
一個16進制的數字=4bits
1. 切一半
2. 在中間加入FFFE
3. 轉換第7個bit(1轉0，0轉1)
![[Pasted image 20241205055229.png]]
SYNTAX: ipv6 address 2001:db8::/64 eui-64

為甚麼是第七個bit(超出考試範圍)
![[Pasted image 20241205060421.png]]
### IPv6 address types
#### Global unicast address
要註冊使用
![[Pasted image 20241205061303.png]]
#### Unique local address
FD FC開頭
global id 隨機產生
可以route不過不能over public internet(internal networks可以用也可以用在subnets間)
![[Pasted image 20241205061612.png]]
#### Link local address
用ipv6 enble自動產生的IP
FE開頭 不能route
![[Pasted image 20241205062439.png]]
#### Multicast address
一對多
IPv6不用broadcast
![[Pasted image 20241205072036.png]]
![[Pasted image 20241205072059.png]]
All nodes/hosts這個功能跟broadcast一樣
IPv6: FF02::1 IPv4: 224.0.0.1
FF02-Link-local 不能route

Multicast address scopes(超出考試範圍):
![[Pasted image 20241205072400.png]]
![[Pasted image 20241205072525.png]]

#### Anycast address

![[Pasted image 20241205073200.png]]![[Pasted image 20241205073325.png]]

#### Other IPv6 address
::=不特定
::1=loopback address
![[Pasted image 20241205073406.png]]
#### Quiz
![[Pasted image 20241205075523.png]]
A: global unicast
B: FE開頭link-local
CD: unique local
ED: FF開頭 multicast
FF02:link-local
FF05:site-local


### Part 3

#### RFC5952規定
省略開頭0
用::省略全0
左邊先用::
16進位英文用小寫
![[Pasted image 20241206073256.png]]
![[Pasted image 20241206073317.png]]

#### IPv6 Header(超出考試範圍)
IPv6是fixed header format 固定40bytes
IPv4是variable header length 從20~60bytes
![[Pasted image 20241206074343.png]]
![[Pasted image 20241206074355.png]]
![[Pasted image 20241206074409.png]]
![[Pasted image 20241206074423.png]]
![[Pasted image 20241206074436.png]]
![[Pasted image 20241206074451.png]]
![[Pasted image 20241206074508.png]]'![[Pasted image 20241206074526.png]]

#### NDP
Neighbor Discovery Protocol(NDP)用在IPv6上取代ARP
NDP透過**ICMPv6**跟**Solicited-Node Multicast Address** 去學習其他hosts的MAC
1. Neighbor Solicitation(NS) = ICMPv6 Type 135 (就像ARP request)
2. Neighbor Advertisement(NA) = ICMPv6 Type 136 (就像ARP reply)
![[Pasted image 20241206075649.png]]
**NS**
ARP request: broadcast
NS: multicast
![[Pasted image 20241206080626.png]]
**NA**
![[Pasted image 20241206080853.png]]
**Neighbor table**
![[Pasted image 20241206081019.png]]
**RS/RA**
RS 送 FF02::2(routers) ICMPv6 Type133
RA 送 FF02::1(nodes) ICMPv6 Type134
![[Pasted image 20241206082031.png]]

**Solicited-Node Multicast Address:**
從unicast address變的
FF02::1:FF+unicast address倒數6個數字
![[Pasted image 20241206075128.png]]
![[Pasted image 20241206075318.png]]

#### SLAAC
另一個設定IP的方法
ipv6 address autoconfig
![[Pasted image 20241206082405.png]]
#### DAD
Duplicate Address Detection
用**NS**來檢查有沒有用重複的IP
![[Pasted image 20241206082858.png]]

#### Static Routing
![[Pasted image 20241206083051.png]]
show IPv6 route
![[Pasted image 20241206083508.png]]
![[Pasted image 20241206090351.png]]
IPv6 host route /128
IPv4 host route /32
這4個IP都是recurisve
![[Pasted image 20241206090827.png]]
floating static
提高ad 

如果用link-local要用fully specified route
![[Pasted image 20241206091222.png]]