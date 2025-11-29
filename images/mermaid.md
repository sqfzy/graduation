# system architecture
```mermaid
graph TD
    %% 定义样式
    classDef rust fill:#dea,stroke:#333,stroke-width:2px;
    classDef substrate fill:#eef,stroke:#333,stroke-width:2px;
    classDef data fill:#ffe,stroke:#333,stroke-width:1px,stroke-dasharray: 5 5;

    subgraph Client_Side ["客户端层 (Rust/WebAssembly)"]
        direction TB
        AdminClient["管理端 (Admin)"]:::rust
        StudentClient["学生端 (Student)"]:::rust
        TeacherClient["教师端 (Teacher)"]:::rust
        
        CryptoLib[("Monero-rs Crypto Lib<br/>(RingCT/MLSAG)")]:::rust
        
        StudentClient -.->|"调用"| CryptoLib
        Note1["本地生成环签名<br/>计算 Key Image"] --- StudentClient
    end

    subgraph Blockchain_Side ["Polkadot / Substrate 节点"]
        direction TB
        RPC["RPC / WebSocket 接口"]:::substrate
        
        subgraph Runtime ["Runtime Modules (Pallets)"]
            EvaluationPallet["评价业务 Pallet<br/>(任务管理/数据存储)"]:::substrate
            VerifierPallet["环签名验证 Pallet<br/>(Crypto Verifier)"]:::substrate
        end
        
        subgraph Storage ["链上状态"]
            TaskStore[("评价任务表")]:::data
            KeyImageStore[("已用 Key Image 记录<br/>防重放数据库")]:::data
            ReviewStore[("评价内容账本")]:::data
        end
    end

    %% 交互连线
    AdminClient -->|"1. 发布任务 & 公钥集"| RPC
    StudentClient -->|"2. 提交评价交易 (含签名)"| RPC
    TeacherClient -->|"3. 查询评价数据"| RPC

    RPC --> EvaluationPallet
    
    EvaluationPallet -->|"调用验证"| VerifierPallet
    VerifierPallet -->|"读写检查"| KeyImageStore
    EvaluationPallet -->|"存储数据"| ReviewStore
    EvaluationPallet -->|"更新状态"| TaskStore
```

# sequence diagram
```mermaid
sequenceDiagram
    autonumber
    participant Admin as 教务管理员
    participant Student as 学生客户端 (Rust/Wasm)
    participant Chain as Polkadot节点 (Runtime)
    participant Teacher as 教师/公示端

    Note over Admin, Chain: 阶段一：初始化 (Setup)
    Admin->>Chain: 1. 发布评价任务 (TaskID)<br/>上传该课程所有学生的公钥集合 (Ring Members)
    Chain->>Chain: 存储任务及公钥环状态
    Chain-->>Admin: 确认发布成功

    Note over Student, Chain: 阶段二：匿名评价 (Evaluation)
    Student->>Chain: 2. 获取任务信息 & 公钥环 (Get Ring Keys)
    Chain-->>Student: 返回公钥列表 [PK_1, PK_2, ... PK_n]
    
    rect rgb(240, 248, 255)
        Note right of Student: 客户端本地计算 (Off-chain)
        Student->>Student: 3. 选择自己的私钥 SK_i
        Student->>Student: 4. 生成评价内容 Hash (Message)
        Student->>Student: 5. 计算 Key Image = I = x * H(P) <br/> (作为防重复的唯一标识)
        Student->>Student: 6. 生成环签名 Sigma (包含 I, Ring, Message)
    end

    Student->>Chain: 7. 发送交易: { 评价密文, 环签名 Sigma, Key Image }

    rect rgb(255, 240, 240)
        Note right of Chain: 链上验证 (On-chain Verification)
        Chain->>Chain: 8. 检查 Key Image 是否已存在于存储中?
        alt Key Image 已存在
            Chain-->>Student: ❌ 错误：检测到重复评价 (Double Spending)
        else Key Image 是新的
            Chain->>Chain: 9. 验证环签名 Sigma 是否有效?
            alt 签名无效
                Chain-->>Student: ❌ 错误：签名验证失败
            else 验证通过
                Chain->>Chain: 10. 保存 Key Image (标记为已用)
                Chain->>Chain: 11. 存储评价数据
                Chain-->>Student: ✅ 评价提交成功
            end
        end
    end

    Note over Teacher, Chain: 阶段三：审计与查看 (Audit)
    Teacher->>Chain: 12. 请求查看某课程评价
    Chain-->>Teacher: 返回所有通过验证的评价列表
    Teacher->>Teacher: 13. 本地解密并统计 (无法通过数据反推学生ID)
```

# encrypted voting flow
```mermaid
graph TB
    %% ================= 样式定义 =================
    classDef actor fill:#e1bee7,stroke:#4a148c,stroke-width:2px,color:black,rx:5,ry:5;
    classDef chain fill:#e3f2fd,stroke:#0d47a1,stroke-width:2px,color:#01579b,shape:cylinder;
    classDef secret fill:#ffebee,stroke:#b71c1c,stroke-width:1px,stroke-dasharray: 5 5,color:#b71c1c;
    classDef algo fill:#fff9c4,stroke:#fbc02d,stroke-width:1px,color:black,shape:rect;
    classDef logic fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px,color:black,shape:rhombus;
    classDef note fill:#fafafa,stroke:#9e9e9e,stroke-width:1px,stroke-dasharray: 2 2,color:#616161,shape:note;

    %% ================= 布局结构 =================
    
    %% --- 角色层 ---
    Origin("Admin / CreatePollOrigin"):::actor
    Voter("Voter / Public"):::actor

    %% --- 1. 初始化阶段 ---
    subgraph P1 ["Phase 1: Setup"]
        direction TB
        GenKey["生成一次性密钥对<br/>sk, pk"]:::secret
        InitTx["Tx: 创建投票<br/>CreatePoll(pk)"]:::algo
    end

    %% --- 链上存储 (状态 1) ---
    subgraph Chain1 ["区块链状态"]
        PollState1["Poll Info<br/>Status: Open<br/>PubKey: pk"]:::chain
    end

    %% --- 2. 投票阶段 (核心加密逻辑) ---
    subgraph P2 ["Phase 2: Secure Voting"]
        direction TB
        subgraph CryptoEngine ["客户端加密引擎"]
            direction TB
            Rand(("生成随机数 r")):::secret
            ECDH["ECDH 密钥协商<br/>Key = KDF(r * pk)"]:::secret
            AEAD["AEAD 加密<br/>Input: Key, Vote<br/>Output: Cipher, Tag"]:::algo
            Pack["打包 Payload<br/>R = r*G, Cipher, Tag"]:::note
        end
        RingSign["生成环签名<br/>Sig = RingSign(Payload)"]:::secret
        VoteTx["Tx: 提交投票<br/>CastVote(Payload, Sig)"]:::algo
    end

    %% --- 链上存储 (状态 2) ---
    subgraph Chain2 ["区块链存储"]
        VotePool["密文池<br/>List: (R, Cipher, Tag)..."]:::chain
    end

    %% --- 3. 计票与结果上链 ---
    subgraph P3 ["Phase 3: Tally & Result"]
        direction TB
        FetchVotes["管理员: 读取所有密文"]:::algo
        
        subgraph DecryptLogic ["本地解密逻辑"]
            RecoverKey["恢复密钥<br/>Key = sk * R"]:::secret
            VerifyMAC{"MAC 校验<br/>Verify(Tag)?"}:::logic
            Decrypt["解密选票"]:::algo
            Count["统计票数"]:::algo
        end
        
        ResultTx["Tx: 提交结果 & 公布私钥<br/>SubmitResult(Yes:10, No:5, sk)"]:::algo
    end

    %% --- 链上存储 (状态 3) ---
    subgraph Chain3 ["最终状态"]
        FinalState["Poll Result: Yes/No<br/>Revealed Sk: sk<br/>Status: Closed"]:::chain
    end

    %% --- 4. 全民验证 ---
    subgraph P4 ["Phase 4: Public Verification"]
        VerifyUser["用户: 下载 sk & 密文"]:::algo
        Replay["重放解密逻辑<br/>验证链上结果是否准确"]:::logic
    end

    %% ================= 连线逻辑 =================
    
    %% P1 Flow
    Origin --> GenKey --> InitTx --> PollState1

    %% P2 Flow
    PollState1 -.->|"读取 pk"| ECDH
    Voter --> Rand --> ECDH --> AEAD --> Pack --> RingSign --> VoteTx
    VoteTx --> VotePool

    %% P3 Flow
    VotePool -.->|"读取密文"| FetchVotes
    Origin -.->|"使用 sk"| RecoverKey
    FetchVotes --> RecoverKey --> VerifyMAC
    
    VerifyMAC -- "❌ 校验失败" --> Drop["丢弃无效票"]:::secret
    VerifyMAC -- "✅ 校验通过" --> Decrypt --> Count --> ResultTx
    
    ResultTx --> FinalState

    %% P4 Flow
    FinalState -.->|"读取结果 & sk"| VerifyUser
    VotePool -.->|"读取原始密文"| VerifyUser
    VerifyUser --> Replay
```
