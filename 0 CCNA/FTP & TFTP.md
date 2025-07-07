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

