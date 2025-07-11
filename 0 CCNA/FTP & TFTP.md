## TFTP

![[Pasted image 20250707221618.png]]
TFTP使用UDP69port
沒有加密、沒有帳密、不保證傳輸可靠度
![[Pasted image 20250707221741.png]]
![[Pasted image 20250707221854.png]]
雖然TFTP不是TCP他還是有內建的連接機制

TFTP TID(Transfer Identifier)
![[Pasted image 20250707222251.png]]
TFTP其實只有第一次傳輸的Des是用69port，Source是隨機的，傳過去後的Server端Source也是隨機的，後面用來傳資訊的port就固定是那2個隨機的TID

## FTP

![[Pasted image 20250707225643.png]]
FTP control用port21 data用port20
有帳密、沒加密
FTPS=+SSH的加密版本
SFTP是另一個新的protocol 無關
FTP比TFTP能做到更多事，EX:可以看有什麼檔案

![[Pasted image 20250707230009.png]]
FTP Control Connections (TCP20)
在建立TCP之後

FTP  Data Connections (TCP21)
在跑Data連接時Control連接也同時在跑沒有關
Active Mode:
![[Pasted image 20250707230434.png]]
預設的
Server發起的

Active Mode:
![[Pasted image 20250707230635.png]]
客戶端發起的

![[Pasted image 20250707230942.png]]

## Cisco IOS File System

![[Pasted image 20250707231124.png]]
show file systems 

![[Pasted image 20250707231255.png]]
K9表示支持加密功能像SSH
show version
show flash

![[Pasted image 20250707231352.png]]
用TFTP貼檔案
copy tftp: flash:

![[Pasted image 20250707231447.png]]
升版本boot system
存檔 write memory
重開 reload
![[Pasted image 20250707231548.png]]

![[Pasted image 20250707231643.png]]