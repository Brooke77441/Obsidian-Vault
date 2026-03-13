下 `ethtool -m` 之外，妳要會看數字。

- **dBm (分貝毫瓦)**：這是衡量光強度的單位。
    
- **重要邏輯：它是「負數」。**
    
    - **0 dBm**：非常強的光（通常是發射端）。
        
    - **-3 到 -10 dBm**：健康的接收範圍。
        
    - **-20 到 -30 dBm**：訊號微弱，可能會開始噴 Error。
        
    - **-40 dBm**：基本上就是**斷線 (Light out)**。

show interfaces transceiver
查看特定連接埠（例如第 1 埠）的詳細光訊號 (最常用！)
show interfaces gigabitEthernet 1/0/1 transceiver diagnostic

|**檢查項目**|**Linux 指令**|**Cisco 指令**|
|---|---|---|
|**看 IP 位址**|`ip addr`|`show ip interface brief`|
|**看光纖 RX/TX**|`ethtool -m [ethX]`|`show int [int_id] transceiver diag`|
|**看鄰居 (LLDP/CDP)**|`lldpctl`|`show cdp neighbors` / `show lldp neighbors`|
|**看日誌**|`journalctl -xe`|`show logging`|
|**看硬體序列號**|`dmidecode -s system-serial-number`|`show inventory`|
