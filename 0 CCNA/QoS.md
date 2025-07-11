### IP Phone
Voice vlan有tag不過不是走trunk
Voice vlan跟Data Vlan分開
![[Pasted image 20250711172359.png]]
![[Pasted image 20250711172428.png]]
### PoE
![[Pasted image 20250711172809.png]]
power policing:預防PD有太多電力
![[Pasted image 20250711172844.png]]
![[Pasted image 20250711173022.png]]
![[Pasted image 20250711173055.png]]
## QoS
![[Pasted image 20250711173232.png]]
避免不同功能的流量搶頻寬，透過QoS來處理不同種類的封包
### Queuing-Tail Drop
封包先進先出FIFO，太多封包在排隊排出去的就會掉包
Tail drop會導致TCP global synchronization
![[Pasted image 20250711173847.png]]
排隊太多>掉包>重新發包>降速>調加速度>網路再度阻塞
![[Pasted image 20250711171749.png]]
![[Pasted image 20250711171925.png]]
![[Pasted image 20250711172036.png]]
![[Pasted image 20250711172057.png]]
![[Pasted image 20250711171758.png]]
![[Pasted image 20250711171811.png]]
