```text
[開発者のPC] -> [GitHub] -> [GitHub Actions]
                              │
                              ├─ 1. Dockerイメージをビルド
                              │
                              ├─ 2. ECR へプッシュ
                              │
                              └─ 3. SSHでEC2に接続し、コンテナを再起動
```