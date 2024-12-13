# Rapid STP
從時間制變成bridge-bridge handshake mechanism，比較有效率
跟STP一樣是為了避免第二層loop
RSTP跟經典STP可相容，兩者有接在一起的port會運行STP(較慢)
BPDU的Protocol: 2 經典STP是0
經典STP只有ROOT BRIDGE會送BPDU
RSTP每個SWITCH都會送他們自己的BPDU
經典STP過20秒沒收到別的SWITCH的BPDU才會認為段連
RSTP花6秒
![[Pasted image 20241120053407.png]]
#### cost
![[Pasted image 20241120050154.png]]
10 Tbps cost 2
#### STP States
![[Pasted image 20241120050321.png]]
![[Pasted image 20241120050410.png]]
Blocking跟disabled= Discarding
刪掉Listening
#### RSTP Ports
non-designated port變成有兩種
1. alternate port
![[Pasted image 20241120051135.png]]
2. backup port
只有出現hub時才會用到
同一個switch上有D時
![[Pasted image 20241120051952.png]]
#### RSTP Types
有3種link types
通常不用設定會自己偵測
1. Edge= 接在end host上
跟經典STP的portfast一樣的功能
**Syntax: spanning-tree portfast**
2. point-to-point 直接連在兩個swithes，使用full-duplex
**Syntax: spanning-tree link-type point-to-point**
3. Shared 連在hub上，使用half-duplex
**Syntax: spanning-tree link-type shared**
 
#### RSTP 內建function
下面兩個功能都是為了讓blocking/discarding port更快變成forwaeding
1. UplinkFast
2. BackboneFast
![[Pasted image 20241120051507.png]]
3. PortFast

## STP Toolkit
### PortFast

為了bypass總共30秒的listening learning步驟 
標準來說不會configure在trunk port上
只用在End hosts或Routers(access link)
Syntax:
1. Interface config mode(individual port):
SW1(config-if)# interface g0/1
SW1(config-if)# spanning-tree portfast
In the running-config: spanning-tree portfast edge
2. Global config mode:
SW1(config)# spanning-tree portfast default
In the running-config: spanning-tree portfast edge default
3. 停用特定port(不用加edge關鍵字)
SW1(config-if)# spanning-tree portfast disable
4. show spanning-tree interface g0/1 detail
5. show running-config interface g0/1
跟portfast一樣 edge是optional

有兩種portfast mode
1. edge
2. network(use for Bridge Assurance CCNA不會用到)
在Trunk port 上用Portfast
1. Port連在virtualization server with virtual machines(VMs) in different VLANs
2. Port連在router via router-on-a-stick(ROAS)
Syntax: SW1(config-if)# spanning-tree portfast trunk
In the running-config: spanning-tree portfast edge trunk

### BPDU Guard & BPDU Filter
#### BPDU Guard
: 自動停用port如果接收到BPDU(避免未授權的裝置(switch)成為network的一部分來保護STP結構
怎麼執行:
BPDU Guard-enabled port會繼續送BPDUs
但是當接收到BPDUs
(不應該接收到BPDUs因為End hosts不會執行STP跟傳送BPDUs, 代表被接上swith)
進入error-disabled狀態
停用port不會再傳收data或BPDUs(停用網路)
不會影響到原先的網路結構
不一定要跟Portfast一起設定不過這兩個功能常一起使用(both enhance STP's functionality on ports for end hosts)

Syntax:
1. per-port
SW1(config-if)# interface g0/1
SW1(config-if)# spanning-tree bpduguard enable
2. global config (default) 
SW1(config)# spanning-tree portfast bpduguard default
!!!重要:當預設BPDU GUARD的時候跟PORTFAST不同不是預設在全access port而是PORTFAST-ENABLED port
3. 停用特定port(不用加edge關鍵字)
SW1(config-if)# spanning-tree bpduguard disable
4. do show spanning-tree interface g0/1 detail

重新啟用err-disabled port
· 先解決問題不然還是會變disabled
1. Manual: use **shutdown** and **no shut down** to reset
2. Automatic: **ErrDiasble Recovery**
Syntax: show errdisable recovery 
SW1(config)# errdisable recovery cause bpduguard
調整間隔時間: SW1(config)# errdisable recovery interval *時間*
#### BPDU Filter
: Stops a port from sending BPDUs or processing received BPDUs

前情提要: 連接到end hosts的switch port每隔2秒會持續送BPDUs
不管有沒有啟用 PortFast BPDU Guard
![[Pasted image 20241119005856.png]]
BPDU Filter 停止port傳送BPDUs
跟BPDU Guard不同, 收到BPDU的時候不會停止port

兩種啟用方式
1. Per-port: SW1(config-if)# spanning-tree bpdufilter enable
· Port不會送BPDUs
· 會忽視收到的BPDUs
· 等於停用STP on the prt 所以使用上要小心
PortFast可能會暫時造成looop而BPDU Filter可能會造成永久loop
2. global config (default) 
SW1(config)# spanning-tree portfast [edge] bpdufilter default
BPDU Filter跟BPDU Guard一樣是設在PORTFAST-ENABLED port上
3. 停用特定port
SW1(config-if)# spanning-tree bpdufilter disable

作者推薦的設定
BPDU Filter只用global config mode
![[Pasted image 20241119011822.png]]
