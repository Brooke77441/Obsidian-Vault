## Layer 2 discovery protocols
share info with and discover info about neighboring(connected) devices
因為是第二層所以不用IP
不過分享的資料有包括IP，還有裝置類型等
CDP是CISCO專屬
因為分享網路裝置的資訊會有資安風險，會由網路admin來決定是否使用
![[Pasted image 20241209081005.png]]
![[Pasted image 20241209081103.png]]

## CDP
CISCO設備上都預設-globally enabled by default
MAC: 0100.0CCC.CCC.
只有直接連結的設備會成為CDP鄰居，不會再forward出去
預設每60秒送一次CDP訊息
預設180斷聯
預設用version 2

![[Pasted image 20241209080852.png]]

### CDP-SYNTAX:
**show cdp**
![[Pasted image 20241209081315.png]]
**show cdp traffic**
![[Pasted image 20241209081439.png]]
**show cdp interface**
![[Pasted image 20241209081457.png]]
**show cdp neighbors**
![[Pasted image 20241209081635.png]]
Platform顯示裝置型號
**show cdp neighbors detail**
![[Pasted image 20241209081845.png]]
**show cdp entry R2-顯示各別設備**
![[Pasted image 20241209082024.png]]
![[Pasted image 20241209082038.png]]
**[no] cdp run-開或關cdpglobally**
**[no] cdp enable-開或關各別介面**
![[Pasted image 20241209080407.png]]

## LLDP
link layer discovery protocol
CISCO設備上預設關閉
一個裝置可以同時跑CDP跟LLDP不過通常只會用一個
**MAC: 0180.C200.000E**
跟CDP一樣LLDP不會再forward訊息
每30秒![[Pasted image 20241209082724.png]]送一次(CDP的一半)
120秒斷聯
![[Pasted image 20241209082724.png]]
因為預設是關閉要開的話要enble globally跟各別介面
**lldp run-開globally**
跟CDP不一樣的是在介面啟用上CDP只需要cdp enable單一指令LLDP要用兩個
**lldp transmit**
**lldp receive**
LLDP要
![[Pasted image 20241209083024.png]]
**時間設定:**
![[Pasted image 20241209083314.png]]
**show lldp**
![[Pasted image 20241209083419.png]]
**show lldp traffic**
![[Pasted image 20241209083445.png]]
**show lldp interface**
![[Pasted image 20241209083520.png]]
**show lldp neighbors**
![[Pasted image 20241209083736.png]]
**show lldp neighbors detail**
layer 3 的switch 用 BR顯示(跟CDP不同 CDP會顯示S)
![[Pasted image 20241209083852.png]]
**show lldp entry SW1**
![[Pasted image 20241209084200.png]]
![[Pasted image 20241209084215.png]]
基本跟CDP差不多

**補充資訊:**
![[Pasted image 20241209084504.png]]
![[Pasted image 20241209084518.png]]
### QUIZ
![[Pasted image 20241209090039.png]]
