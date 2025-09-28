## 🔑 三大功能快速比較表

|功能|主要用途|依賴條件|配在哪裡|違規行為處理|
|---|---|---|---|---|
|**Port Security**|限制某個 **介面** 上能接多少/哪幾個 MAC|無|**介面**|Protect / Restrict / Shutdown|
|**DHCP Snooping**|阻擋 **Rogue DHCP Server**，只允許合法 DHCP 來源|無|**全域** + **VLAN** + uplink 埠 trust|丟棄不合法的 DHCP 封包|
|**Dynamic ARP Inspection (DAI)**|防止 **ARP Spoofing** (假 ARP 回應)|需要 **DHCP Snooping Database**|**全域** + **VLAN** + uplink 埠 trust|丟棄不合法 ARP 封包|

---

## 🔑 用最簡單的比喻

- **Port Security** = 門口警衛 👮
    
    - 這個插槽只能讓「固定幾個人（MAC）」進來，其他人不准。
        
- **DHCP Snooping** = 檢查發證官 🎫
    
    - 只有合法的「票務櫃檯（DHCP Server）」能發票，假櫃檯（Rogue DHCP）發的票一律丟掉。
        
- **DAI** = 驗證票根 🔍
    
    - 拿票進場的人（ARP 回應），要去查票務資料庫（DHCP Snooping Database），票不對就丟掉。
### 🔑 CCNA 必背知識（Port Security / DHCP Snooping / DAI）

#### 1. **Port Security**

- **用途**：防止未授權的裝置接到 switch port（存取控制）。
    
- **核心概念**：限制 **MAC 位址** 數量與類型。
    
- **重要指令**：
    
    - `switchport port-security`
        
    - `switchport port-security maximum <N>`
        
    - `switchport port-security violation {protect | restrict | shutdown}`
        
    - `switchport port-security mac-address sticky`
        
- **考點**：
    
    - Sticky → 自動學習 MAC，並存成靜態條目。
        
    - 違規模式 → Shutdown 最常考。
        
    - 必須先 `switchport mode access` 才能設定。
        

---

#### 2. **DHCP Snooping**

- **用途**：防止 Rogue DHCP Server（惡意發 IP）。
    
- **核心概念**：區分 **trusted / untrusted** port。
    
- **重要指令**：
    
    - `ip dhcp snooping`
        
    - `ip dhcp snooping vlan <vlan-id>`
        
    - `ip dhcp snooping trust`
        
- **考點**：
    
    - 預設所有 port 都是 **untrusted**。
        
    - Client request 走 untrusted 沒問題，Server reply 必須走 trusted port。
        
    - Snooping 會建立 **binding table**（IP ↔ MAC ↔ VLAN ↔ Port）。
        

---

#### 3. **Dynamic ARP Inspection (DAI)**

- **用途**：防止 ARP spoofing / poisoning。
    
- **核心概念**：驗證 **ARP 對應是否正確**（比對 DHCP Snooping table 或靜態 ARP ACL）。
    
- **重要指令**：
    
    - `ip arp inspection vlan <vlan-id>`
        
    - `ip arp inspection trust`
        
- **考點**：
    
    - 預設所有 port **untrusted**。
        
    - Untrusted port 送出的 ARP 會被檢查（source MAC ↔ IP 是否和 DHCP Snooping table 相符）。
        
    - DAI 依賴 DHCP Snooping → 沒 Snooping，DAI 沒資料可查。
        

---

### 🎯 如何判斷考題在考哪個功能？

1. **題目提到「限制幾個 MAC」** → 一定是 **Port Security**。  
    （重點：maximum、sticky、違規模式）
    
2. **題目提到「Rogue DHCP Server」或「binding table」** → 一定是 **DHCP Snooping**。  
    （重點：trusted/untrusted）
    
3. **題目提到「ARP spoofing」或「驗證 ARP 對應」** → 一定是 **DAI**。  
    （重點：依賴 DHCP Snooping binding）
    

---

### 💡 背法建議

- **Port Security → MAC 數量控制**
    
- **DHCP Snooping → DHCP server 控制**
    
- **DAI → ARP 映射驗證（依靠 Snooping）**
    

把它們串起來記：  
👉 Port Security → 控裝置  
👉 DHCP Snooping → 控 IP 發放  
👉 DAI → 控 ARP 映射