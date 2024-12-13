Open Shortest Path First
使用Shortest Path First/Dijkatra's演算法
![[Pasted image 20241126035859.png]]
Distance Vector: routing by rumor  按數量
Link state: 創造一個connectivity map 網路地圖
每個router會按照這個地圖計算出最好的路線
使用更多CPU不過反應速度更快

3種版本
OSPFv1-沒在用
OSPFv2-for IPv4
OSPFv3-for IPv6也可用在IPv4v4)

LSAs(Link State Advertisements)
flood LSAs生成LSDB
30mins
LSDB(Link State Database)

#### Areas
Area裡的routers分享一樣的LSDB
所有的area都要連到beckbone area(area 0)
同個subnet要在同個area

internal routers
![[Pasted image 20241126065145.png]]
area border routers(ABRs)
連接多個areas的routers
所有OSPF areas最少要有一個ABR連到backbone area
![[Pasted image 20241126065525.png]]
建議最多只連2個areas

backbone routers
連接backbone area的routers
![[Pasted image 20241126065447.png]]

ASBR(autonomous system boundary router)
連接外部網路的router
過使用預設default-information originate指令


intra-area route
連到相同area的路徑
![[Pasted image 20241126065801.png]]
interarea route
連到不同area的路徑
![[Pasted image 20241126065929.png]]

#### Syntax
R1(config)# router ospf 1(Process ID)
OSPF porcess ID是locally significant
不同process ID的routers可以當OSPF neighbors
R1(config-router)#network 10.0.12.0 0.0.0.3(wildcard masks) area 0
![[Pasted image 20241126070958.png]]

R1(config-router)#passive-interface
停止送hello訊息
會繼續送LSAs
當沒有OSPF neighbors的時候記得要使用這個指令

預設網路
先新增網路
R1(config)#ip route
![[Pasted image 20241126072303.png]]
R1(config-router)#default-information originate
->新增LSA然後flood他

show ip protocols跟router-id
![[Pasted image 20241126072750.png]]

其他指令
![[Pasted image 20241126073010.png]]