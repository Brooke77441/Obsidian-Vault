# 1. VLAN + Trunk + STP
# 建 VLAN + 指定 Port
Switch> enable
Switch# configure terminal
Switch(config)# vlan 10
Switch(config-vlan)# name SALES
Switch(config-vlan)# exit

Switch(config)# interface fa0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10

# 設 Trunk
Switch(config)# interface fa0/24
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk allowed vlan 10,20

# 驗證
Switch# show vlan brief
Switch# show interfaces trunk
Switch# show spanning-tree

# 2. Router on a Stick (Inter-VLAN Routing)
Router> enable
Router# configure terminal

Router(config)# interface g0/0.10
Router(config-subif)# encapsulation dot1Q 10
Router(config-subif)# ip address 192.168.10.1 255.255.255.0
Router(config-subif)# no shutdown

Router(config)# interface g0/0.20
Router(config-subif)# encapsulation dot1Q 20
Router(config-subif)# ip address 192.168.20.1 255.255.255.0
Router(config-subif)# no shutdown

# 驗證
Router# show ip interface brief
Router# ping 192.168.10.2

# 3. Static Route + OSPF
# Static Route
Router(config)# ip route 0.0.0.0 0.0.0.0 192.168.1.1

# OSPF 單區域
Router(config)# router ospf 1
Router(config-router)# router-id 1.1.1.1
Router(config-router)# network 192.168.1.0 0.0.0.255 area 0

# 驗證
Router# show ip route
Router# show ip ospf neighbor

# 4. ACL
# Standard ACL
Router(config)# access-list 1 permit 192.168.10.0 0.0.0.255
Router(config)# interface g0/0
Router(config-if)# ip access-group 1 in

# Extended ACL
Router(config)# access-list 100 permit tcp 192.168.10.0 0.0.0.255 any eq 80
Router(config)# interface g0/0
Router(config-if)# ip access-group 100 in

# 驗證
Router# show access-lists
Router# ping 8.8.8.8

# 5. NAT
# PAT (最常考)
Router(config)# access-list 1 permit 192.168.1.0 0.0.0.255
Router(config)# ip nat inside source list 1 interface g0/0 overload

Router(config)# interface g0/0
Router(config-if)# ip nat inside
Router(config)# interface s0/0
Router(config-if)# ip nat outside

# 驗證
Router# show ip nat translations
Router# ping 8.8.8.8

# **CCNA 必背速查表（IEEE + Bytes + Wi-Fi）**

---

## **1️⃣ Layer 2 / 交換協議**

|協議 / 標準|IEEE 編號|功能 / 記憶|
|---|---|---|
|VLAN Tagging|802.1Q|Q → VLAN 標籤|
|STP|802.1D|D → STP、防 Loop|
|Rapid STP|802.1w|w → fast converge|
|MSTP|802.1s|s → multiple STP|
|EtherChannel|802.3ad / 802.1AX|聚合多線路|

---

## **2️⃣ Ethernet / Layer 1**

|名稱|IEEE / 規格|Bytes / 記憶|
|---|---|---|
|MAC Address|—|6 bytes (48 bits)|
|Ethernet Header|802.3 / II|14 bytes (6 dst + 6 src + 2 type)|
|FCS (CRC)|—|4 bytes|
|VLAN Tag|802.1Q|4 bytes|
|IPv4 Header|—|20 bytes (選項才加長)|
|IPv6 Header|—|40 bytes|
|TCP Header|—|20 bytes (選項才加長)|
|UDP Header|—|8 bytes|

---

## **3️⃣ Wireless / Wi-Fi 標準**

|標準|頻段|最高速率|備註|
|---|---|---|---|
|802.11a|5 GHz|54 Mbps|老牌|
|802.11b|2.4 GHz|11 Mbps|老牌|
|802.11g|2.4 GHz|54 Mbps|與 a 同速，但 2.4GHz|
|802.11n|2.4/5 GHz|600 Mbps|MIMO，多路徑抗干擾|
|802.11ac|5 GHz|1.3 Gbps+|MU-MIMO|
|802.11ax|2.4/5 GHz|10 Gbps+|Wi-Fi 6|

### IEEE 802.11 標準主要差異

這張表格列出了 CCNA 考試中你必須掌握的 Wi-Fi 標準重點：

| 標準           | 頻段              | 最大理論速度   | 關鍵技術/備註                                                         |
| ------------ | --------------- | -------- | --------------------------------------------------------------- |
| **802.11b**  | 2.4 GHz         | 11 Mbps  | 速度最慢，已淘汰。                                                       |
| **802.11g**  | 2.4 GHz         | 54 Mbps  | 相容於 802.11b，較為普及。                                               |
| **802.11n**  | 2.4 GHz & 5 GHz | 600 Mbps | 俗稱 **Wi-Fi 4**，支援 MIMO 技術，是第一個同時支援 2.4G 和 5G 的標準。               |
| **802.11ac** | 5 GHz           | 6.9 Gbps | 俗稱 **Wi-Fi 5**，只使用 5 GHz 頻段，速度更快。有MU-MIMO                       |
| **802.11ax** | 2.4 GHz & 5 GHz | 9.6 Gbps | 俗稱 **Wi-Fi 6**，速度更快，並引入 **OFDMA** 等技術，大幅提升在多裝置環境下的網路效率。有MU-MIMO |
## **4️⃣ Wi-Fi 加密**

| 名稱   | 類型 / 備註             |
| ---- | ------------------- |
| WEP  | RC4，不安全，64/128 bits |
| WPA  | TKIP，暫時加密，仍舊弱       |
| WPA2 | AES- / CCMP，現行標準    |
| WPA3 | SAE，最新標準            |

> 記憶法：**WEP → WPA → WPA2 → WPA3**, TKIP → AES → SAE

---

## **5️⃣ 2.4 GHz 重疊信道**

- 不重疊信道：**1 / 6 / 11** → 減少干擾
    
- 5 GHz → 幾乎不重疊，不需固定頻道
    

---

### **6️⃣ 小技巧總結**

1. Layer 2 → Q / D / w / s
    
2. Ethernet / IP / TCP / UDP Bytes → 6 / 14 / 4 / 20 / 40 / 20 / 8
    
3. Wi-Fi 標準 → a/b/g/n/ac/ax + 頻段 + 速率
    
4. 加密 → WEP → WPA → WPA2 → WPA3
    
5. 2.4GHz → 1 / 6 / 11，不重疊

## **1️⃣ Layer 2 / Ethernet**

- **必背：**
    
    - Ethernet Header：14 bytes
        
        - 目的 MAC 6 bytes
            
        - 來源 MAC 6 bytes
            
        - Type 2 bytes
            
    - VLAN Tag（802.1Q）：4 bytes（可在 Type 後面）
        
    - FCS：4 bytes（CRC 校驗）
        
- **不必背：** 每個欄位 bit 細節（如 DSAP/SSAP，只有很細的考試才問，CCNA 不會）
    

---

## **2️⃣ Layer 3 / IP**

- **必背：**
    
    - IPv4 Header 最小 20 bytes
        
        - 常考欄位：Source IP / Destination IP / Protocol / TTL
            
    - IPv6 Header 40 bytes
        
        - 常考欄位：Source IP / Destination IP / Next Header / Hop Limit
            
- **可選背：** Version、IHL、Flags、Fragment Offset → CCNA 少考
    

---

## **3️⃣ Layer 4 / Transport**

- **必背：**
    
    - TCP Header 最小 20 bytes
        
        - 常考欄位：Source Port / Destination Port / Sequence / ACK / Flags
            
    - UDP Header 8 bytes
        
        - Source Port / Destination Port / Length / Checksum
            
- **不必背：** 每個位元順序，CCNA 只會問 Header 哪些欄位是用來判斷什麼（例如 port 判定服務）
    

---

### **小結**

✅ **要背的重點**

- Header 總長度（bytes）
    
- 常用欄位名稱及功能
    
- 哪些欄位會影響路由、轉發、封包篩選
    

❌ **不用背的**

- 每個 bit 的排列或選項細節
    
- Fragmentation 細節（只有 CCNP 或更高會考）