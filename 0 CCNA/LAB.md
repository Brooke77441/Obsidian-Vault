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

|類型|編號範圍|寫法|特色|
|---|---|---|---|
|**Standard ACL**|1–99|`access-list 10 permit 192.168.1.0 0.0.0.255`|只看來源 IP|
|**Extended ACL**|100–199|`access-list 110 permit tcp 192.168.1.0 0.0.0.255 any eq 80`|可看來源、目的、通訊協定、port|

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
