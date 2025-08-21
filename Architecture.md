[インターネット]
     │
  ユーザー
     │
     ▼ (EC2のパブリックIPへアクセス)
-------------------------- AWS Cloud / VPC ---------------------------
 [パブリックサブネット]                            [プライベートサブネット]
                                                    
(1) EC2 インスタンス (t2.micro - 無料枠)      (4) RDS インスタンス (db.t3.micro - 無料枠)
     │   ├─ (A) Javaコンテナ                  │    └─ PostgreSQL / MySQL
     │   └─ (B) CloudWatch Agent              │
     │         │ (Logs/Metricsを送信)          │
     └─ (2) EC2用SG <--------------------------┘ (DBポートへの通信を許可)
          (HTTP, SSHを許可)      │
                                 ▼
                         (3) CloudWatch
                              │  ├─ Logs (ログの集約・検索)
                              │  └─ Alarms (CPU使用率などを監視)
                              │         │ (閾値を超えたら通知)
                              │         ▼
                         (5) SNS (Simple Notification Service)
                              │         │ (メールで通知)
                              │         ▼
                              └──────> [開発者]