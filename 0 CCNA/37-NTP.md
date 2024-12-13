network time protocol
每個裝置都有internal clock
預設時區是UTC(coordinated universal time)
show clock
show clock detail
預設是用內建的hardware calendar(不太準)
![[Pasted image 20241210080415.png]]
clock set
calendar set
指令用privileged-exec mode不是global config
![[Pasted image 20241210080831.png]]

![[Pasted image 20241210081305.png]]
SYNTAX:
![[Pasted image 20241210081634.png]]
#### 同步
software clock跟hardware calendar可以分開設定不過沒人會這樣做，都會設成同步
clock update-calendar (calendarg設成clock)
clock read-calendar (clock設成calendar)
![[Pasted image 20241210081344.png]]
#### 設定時區
clock timezone
![[Pasted image 20241210081445.png]]

夏季時間
clock summer-time
![[Pasted image 20241210081523.png]]

### NTP
同步網路時間
![[Pasted image 20241210081944.png]]
windowsCMD
![[Pasted image 20241210082018.png]]
NTP servers也可以是clients
NTP servers離reference clock越遠stratum越高
**NTP使用UDP port123**
![[Pasted image 20241210082143.png]]
**Reference clocks**
![[Pasted image 20241210082234.png]]
**reference clocks是stratum0(第0層)**
第一層stratum1 同時也是primary servers
![[Pasted image 20241210082846.png]]
最多15層超過就不可靠
![[Pasted image 20241210082655.png]]
Secondary servers同時執行server跟client mode
![[Pasted image 20241210082948.png]]

#### NTP Configuration
R1連到網路
R1會選最快的回應的當作同步時間的網路(會自動變更)
手動設定的話在結尾加上prefer就好
ntp server
![[Pasted image 20241214061034.png]]
show ntp associations
![[Pasted image 20241214061420.png]]
有* 代表被選中作為同步時間的IP

show ntp status
![[Pasted image 20241214061738.png]]
do show clock detail
![[Pasted image 20241214061826.png]]
設定R2把R1當作reference
然後R2的stratum層級+1
![[Pasted image 20241214062651.png]]
設定R3把R1+R2當作reference
R3選擇了R1因為R1的層級比較低，離網路比較近
![[Pasted image 20241214062936.png]]
如果沒有網路沒有NTP server只有clients
還是可以讓同網路的routers設定同步時間
ntp master
R1把自己
![[Pasted image 20241214063630.png]]
127.127.1.1是loopback address:內部設備用的
lookback address跟loopback interface是不一樣的
預設的ntp master stratum是8

symmetric active mode:
ntp peer
同層級的設定peer
![[Pasted image 20241214064157.png]]

NTP Authentication(驗證)
![[Pasted image 20241214064759.png]]
![[Pasted image 20241214064853.png]]
![[Pasted image 20241214064949.png]]