### 1. User Pool (用戶池) —— 「你的護照」

它是一個**用戶目錄**，負責處理註冊、登入與管理用戶資料。

- **功能：** 提供註冊/登入介面、MFA 驗證、忘記密碼等。
    
- **認證方式：** 支持帳號密碼，或是整合 Facebook、Google、SAML 等第三方登入。
    
- **回傳結果：** 登入成功後會回傳 **JSON Web Tokens (JWT)**，證明你已經「驗身成功」。
    
- **用途：** 用來存取**你自己寫的後端服務** (例如 API Gateway)。
    

### 2. Identity Pool (身分池) —— 「你的簽證」

它負責**授權**，把用戶換成一組可以去存取 AWS 資源的「權限」。

- **功能：** 提供**臨時且限時的 AWS 憑證 (STS)**，讓用戶可以直接呼叫 AWS 服務。
    
- **對象：** 同時支持**已認證用戶** (來自 User Pool, Google 等) 以及**匿名訪客** (Guest)。
    
- **背後原理：** 它會將用戶映射到特定的 **IAM Role**。
    
- **用途：** 用來直接存取 **AWS 原生服務** (例如：讓用戶直接上傳照片到 S3，或讀寫 DynamoDB)。
    

---

### 3. 快速對照表 (2/2 應考必備)

| **比較項目** | **User Pool (CUP)**       | **Identity Pool (Federated Identities)** |
| -------- | ------------------------- | ---------------------------------------- |
| **主要目的** | **身份驗證 (Authentication)** | **資源授權 (Authorization)**                 |
| **存放內容** | 使用者帳號、密碼、個人資料             | 換取 AWS 臨時憑證的「規則」                         |
| **回傳格式** | JWT Tokens                | AWS Credentials (Access Key/Secret)      |
| **適合對象** | 你的網站會員                    | 需要直接操作 S3/DynamoDB 的 App                 |
### 🌟 考試 (SAA) 怎麼選？

1. **關鍵字：Sign-up/Sign-in (註冊/登入)** $\rightarrow$ 選 **User Pool**。
    
2. **關鍵字：Access S3/DynamoDB directly (直接存取資源)** $\rightarrow$ 選 **Identity Pool**。
    
3. **關鍵字：Unauthenticated guest access (匿名/訪客存取)** $\rightarrow$ 必選 **Identity Pool**。
    

**兩者通常一起使用：** 用戶先去 User Pool 拿「護照」(JWT)，再拿這本護照去 Identity Pool 換領對應 S3 權限的「簽證」(AWS Credentials)。