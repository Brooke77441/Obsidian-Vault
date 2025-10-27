## NAT
1️⃣ 指定 inside / outside

`int g0/0  ip nat inside int s0/0/0  ip nat outside`

2️⃣ 建立 access-list 指定內部來源

`access-list 1 permit 192.168.1.0 0.0.0.255`

3️⃣ 加上 NAT 規則（PAT 例子）

`ip nat inside source list 1 interface s0/0/0 overload`

4️⃣ 驗證

`show ip nat translations show ip nat statistics`
## ACL

### 🧩 ACL 類型

| 類型               | 編號範圍    | 寫法                                                           | 特色                |
| ---------------- | ------- | ------------------------------------------------------------ | ----------------- |
| **Standard ACL** | 1–99    | `access-list 10 permit 192.168.1.0 0.0.0.255`                | 只看來源 IP           |
| **Extended ACL** | 100–199 | `access-list 110 permit tcp 192.168.1.0 0.0.0.255 any eq 80` | 可看來源、目的、通訊協定、port |

### 📍 方向：in / out

- `in` = 進入該介面
    
- `out` = 離開該介面
    

🧠 **考試必背關鍵句：**

> 標準 ACL 放在離目的地「最近」的介面。  
> 擴充 ACL 放在離來源「最近」的介面。

---

### 💡 常見考題情境：

| 類型                           | 題目說明                                                                                                                   |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| 限制某個主機不能上外網                  | `access-list 10 deny host 192.168.1.10`  <br>`access-list 10 permit any`  <br>`int g0/0`  <br>`ip access-group 10 out` |
| 允許內網主機訪問 Web（TCP 80）但不能 ping | `access-list 101 permit tcp 192.168.1.0 0.0.0.255 any eq 80`  <br>`access-list 101 deny icmp any any`                  |
| 阻擋外網到內部伺服器                   | Extended ACL，方向是 inbound 在外網介面                                                                                         |

---

### 🧩 驗證指令：

`show access-lists show ip interface`
## Port Security
switchport port-security mac-address sticky
## DHCP Snooping
1️⃣ 開啟 DHCP Snooping 全域功能
SW1(config)# ip dhcp snooping
2️⃣ 指定要保護的 VLAN
SW1(config)# ip dhcp snooping vlan 10
3️⃣ 設定信任埠（通往 DHCP Server 或上層 Switch）
SW1(config-if)# interface gigabitEthernet 0/1
SW1(config-if)# ip dhcp snooping trust
4️⃣ 限制非信任埠可接受的封包速率（防 DoS）
SW1(config-if)# interface gigabitEthernet 0/2
SW1(config-if)# ip dhcp snooping limit rate 10
### 🧾 驗證指令（必背兩個）

`show ip dhcp snooping show ip dhcp snooping binding`
## 📘 DAI 

假設環境：

`DHCP Server → SW1 → PC`

### ✅ 基本設定步驟：

1️⃣ 開啟 DHCP Snooping（DAI 依賴這個）
SW1(config)# ip dhcp snooping
SW1(config)# ip dhcp snooping vlan 10
2️⃣ 開啟 DAI 保護的 VLAN
SW1(config)# ip arp inspection vlan 10
3️⃣ 設定信任介面（通往其他 switch 或 DHCP server）
SW1(config-if)# interface gigabitEthernet 0/1
SW1(config-if)# ip arp inspection trust
4️⃣ （選擇性）限制非信任埠的 ARP 封包速率
SW1(config-if)# interface gigabitEthernet 0/2
SW1(config-if)# ip arp inspection limit rate 15
### 🧾驗證指令（CCNA 會考的 show）
show ip arp inspection
show ip arp inspection vlan
show ip arp inspection statistics
show ip dhcp snooping binding

## 🧩 Port Security 

## ⚙️ 二、設定步驟（這幾行一定要背）


1️⃣ 介面要先設成 access mode（Port Security 不能用在 trunk）
SW1(config)# interface fastEthernet 0/1
SW1(config-if)# switchport mode access

2️⃣ 啟用 Port Security
SW1(config-if)# switchport port-security

3️⃣ 限制最多允許的 MAC 數量（預設是 1）
SW1(config-if)# switchport port-security maximum 1

4️⃣ 啟用 Sticky MAC（自動學習並綁定）
SW1(config-if)# switchport port-security mac-address sticky

5️⃣ 選擇違規模式（Violation Mode）
SW1(config-if)# switchport port-security violation {protect | restrict | shutdown}
## 🧠 三、違規模式（CCNA 必考！）

|模式|封包是否丟掉|記錄 Log|介面是否關閉|備註|
|---|---|---|---|---|
|**Protect**|✅ 丟掉|❌ 不記錄|❌ 不關|最輕微，幾乎沒反應|
|**Restrict**|✅ 丟掉|✅ 有 log + SNMP trap|❌ 不關|比 protect 強|
|**Shutdown**|✅ 丟掉|✅ 有 log|✅ 介面 down (err-disabled)|預設模式|

📌 **CCNA 考題常問：**

> Default violation mode 是哪一個？  
> ✅ 答：**Shutdown**

---

## 🧾 四、驗證指令（一定要會）

show port-security
show port-security interface fa0/1
show running-config interface fa0/1
## 🧹 五、修復方式（遇到 Shutdown 模式被關）

如果介面被封鎖（err-disabled）：

`SW1(config)# interface fa0/1 SW1(config-if)# shutdown SW1(config-if)# no shutdown`

（或用全域指令讓 switch 自動復原 ↓）

`SW1(config)# errdisable recovery cause psecure-violation SW1(config)# errdisable recovery interval 30`

---

## 🧩 六、CCNA 實戰例題（LAB 常見）

🔹 題目示例：  
「允許介面 Fa0/1 只接受一台 PC，若有第二台裝置接入則停用該埠。」

✅ 正確設定：
int fa0/1
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation shutdown
# 🧭 **3.3 Configure and verify IPv4 and IPv6 static routing**

|類別|意思|指令|驗證方式|備註|
|---|---|---|---|---|
|**3.3.a Default route**|沒有更特定路由時走的預設路線|`ip route 0.0.0.0 0.0.0.0 <next-hop>`  <br>`ipv6 route ::/0 <next-hop>`|`show ip route` / `show ipv6 route`|通常在接外網或 ISP 的 router 上設定|
|**3.3.b Network route**|指向整個網段的靜態路由|`ip route 192.168.2.0 255.255.255.0 10.0.0.2`|`show ip route`|最常見的 static route|
|**3.3.c Host route**|指向單一主機（/32）|`ip route 192.168.2.5 255.255.255.255 10.0.0.2`|`show ip route`|表示只這台主機走該路|
|**3.3.d Floating static**|備援路由（比 OSPF 度量值高）|`ip route 0.0.0.0 0.0.0.0 10.0.0.2 10`|`show ip route`|最後的數字是 **AD**（Administrative Distance），越高越不優先|

---

# 🐙 **3.4 Configure and verify single area OSPFv2**

| 類別                                     | 意思                          | 指令                                                     | 驗證方式                                 | 備註                                                     |
| -------------------------------------- | --------------------------- | ------------------------------------------------------ | ------------------------------------ | ------------------------------------------------------ |
| **3.4.a Neighbor adjacencies**         | 建立 OSPF 鄰居關係                | `router ospf 1`  <br>`network <IP> <Wildcard> area 0`  | `show ip ospf neighbor`              | 兩台 router 的 **area、subnet mask、hello/dead timer** 必須一致 |
| **3.4.b Point-to-point**               | 通常是兩台 router 直連             | `int s0/0/0`  <br>`ip ospf network point-to-point`（可選） | `show ip ospf interface`             | 若是 Serial 介面會自動判定為 point-to-point                      |
| **3.4.c Broadcast (DR/BDR selection)** | 多台 router 在同一網段時會選 DR / BDR | 不需設定，但要知道原理                                            | `show ip ospf neighbor` 看誰是 DR / BDR | **Priority 高者當 DR**，相同則比 **Router ID**                 |
| **3.4.d Router ID**                    | 唯一識別 OSPF router            | `router ospf 1`  <br>`router-id 1.1.1.1`               | `show ip ospf`                       | 若沒設定，會自動取最高 loopback IP；再沒就最高實體介面 IP                   |