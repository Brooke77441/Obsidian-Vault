
### SAA 必背：四種 DR 策略對比（按成本與速度排序）

考試很喜歡考這四個的選擇，請記住這個順序：

|**策略名稱**|**英文**|**比喻**|**核心特點 (考試關鍵字)**|**恢復時間 (RTO)**|**成本**|
|---|---|---|---|---|---|
|**備份還原**|**Backup & Restore**|備份帶子|資料存在 S3，發生災難才開始蓋房子（蓋環境）。|最久 (Hours)|最低|
|**長明火**|**Pilot Light**|熱水器火苗|**核心基礎在 AWS**，EC2 平常是 **Stopped** 狀態。|分鐘 (Minutes)|低|
|**溫備份**|**Warm Standby**|備用小車|**縮小版**的環境一直在跑（如 1 台實例），隨時可擴大。|極短 (Minutes)|中|
|**多點活動**|**Multi-Site (Hot)**|雙引擎|AWS 跟本地同時處理流量（Active-Active）。|幾乎即時|最高|

---

### 3. 為什麼這題選 B 而不是 C？

- **B (Pilot Light)：** 強調「重新創建環境後，**停止 (Stop)** 實例」。只有在壞掉時才啟動。這最省錢，因為停止的 EC2 只要付硬碟費，不用付運算費。
    
- **C (Warm Standby)：** 強調「10% 的流量一直在跑」。既然有流量在跑，代表伺服器是 **Running** 狀態。這叫「溫」備份，因為引擎已經發動了，只是轉速很低。
    

---

### 🌟 2/2 考試必殺技巧：

1. **看到「Stop instances / Turn on when needed」** $\rightarrow$ 選 **Pilot Light**。
    
2. **看到「Minimum capacity / Smallest scale / Running some traffic」** $\rightarrow$ 選 **Warm Standby**。
    
3. **看到「Longest RTO / Restore from S3」** $\rightarrow$ 選 **Backup and Restore**。
    
4. **看到「Zero downtime / Active-Active」** $\rightarrow$ 選 **Multi-site**。