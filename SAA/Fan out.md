一對多
### SNS 與 SQS 的核心對比 (2/2 應考重點)

|**特性**|**SNS (Simple Notification Service)**|**SQS (Simple Queue Service)**|
|---|---|---|
|**模式**|**Push (推)**：訊息主動丟給訂閱者|**Pull (拉)**：消費者主動來領訊息|
|**持久性**|**無**：如果訂閱者不在線，訊息可能遺失|**有**：訊息會存在隊列中直到被處理|
|**主要功能**|廣播、通知、**Fan-out**|**解耦 (Decoupling)**、緩衝流量|

---

### 🌟 考試 (SAA) 必殺關鍵字：

1. **看到「Fan-out」或「One message to multiple destinations」** $\rightarrow$ 選 **SNS -> SQS**。
    
2. **看到「Decouple applications」或「Smooth out spikes in traffic」** $\rightarrow$ 選 **SQS**。
    
3. **看到「Asynchronous processing (非同步處理)」** $\rightarrow$ 通常這兩個服務都會一起出現。