# 🌍 インターネット越しPrism セットアップガイド

## 概要

友達の家や遠い国のPCと接続するための完全ガイド

---

## 必要なもの

1. **Trackerサーバー** (VPS/クラウド)
   - パブリックIPアドレス
   - UDP 9000番ポート開放
   - Python 3.7+

2. **クライアントPC** (複数台)
   - インターネット接続
   - Python 3.7+
   - Prism一式

---

## ステップ1: Trackerサーバー起動

### オプションA: 自分のVPSを使う

**1. VPSにSSH接続**:
```bash
ssh user@your-vps.com
```

**2. Prismをダウンロード**:
```bash
git clone https://github.com/your-repo/prism.git
cd prism/Prism
```

**3. Tracker起動**:
```bash
python signaling_server.py --host 0.0.0.0 --port 9000
```

**4. ファイアウォール開放**:
```bash
# Ubuntu/Debian
sudo ufw allow 9000/udp

# CentOS/RHEL
sudo firewall-cmd --add-port=9000/udp --permanent
sudo firewall-cmd --reload
```

**5. 確認**:
```
🌐 Prism Signaling Server
リスニング: 0.0.0.0:9000
プロトコル: UDP
✅ サーバー起動完了
```

### オプションB: 無料クラウドサービスを使う

**AWS EC2無料枠**:
1. EC2インスタンス作成（t2.micro）
2. セキュリティグループでUDP 9000開放
3. 上記手順でTracker起動

**Google Cloud Platform無料枠**:
1. Compute Engine VMインスタンス作成
2. ファイアウォールルールでUDP 9000開放
3. 上記手順でTracker起動

---

## ステップ2: クライアントPCの設定

### PC1（あなたのPC）

**1. 環境変数設定**:

**Windows**:
```cmd
set PRISM_TRACKER=your-vps.com
```

**Linux/Mac**:
```bash
export PRISM_TRACKER=your-vps.com
```

**2. サーバー起動**:
```bash
cd prism/browser
python prism_server.py --password sharethis --storage 100 --port 5000
```

**3. 確認**:
```
✅ Prism Web Server 起動完了
📝 Trackerに登録完了: 203.0.113.45:8888
🌐 NAT Traversal有効 (Tracker: your-vps.com)
```

**4. ブラウザでアクセス**:
```
http://localhost:5000
```

### PC2（友達のPC）

**同じ手順を繰り返す**:

```bash
# 環境変数（同じTrackerホスト）
set PRISM_TRACKER=your-vps.com

# 起動（同じパスワード）
python prism_server.py --password sharethis --storage 100 --port 5000
```

---

## ステップ3: 接続確認

### PC1のダッシュボードで確認

**右サイドバー「接続ピア」**:
```
👥 接続ピア

● remote_abc123...
  203.0.113.99 | 100 MB
```

### PC2のダッシュボードで確認

```
👥 接続ピア

● remote_def456...
  203.0.113.45 | 100 MB
```

✅ お互いが見えていれば成功！

---

## ステップ4: ファイル共有テスト

### PC1でファイルアップロード

1. **ファイルを選択**: 「ファイルをアップロード」ボタンをクリック
2. **アップロード**: 例：test.txt（10KB）
3. **確認**: アクティビティログに表示
   ```
   ファイルアップロード成功: test.txt
   ```

### PC2で自動受信

**アクティビティログに表示**:
```
シャード受信: +5 KB (提供中)
```

**ストレージ収支が増加**:
```
🎁 提供中: 100.0 MB → 100.005 MB
```

### PC1でダウンロードテスト

1. ファイル一覧で「ダウンロード」をクリック
2. PC2からシャードを取得
3. ファイルが復元される

✅ インターネット越しのP2P通信成功！

---

## トラブルシューティング

### 🔴 "Tracker接続タイムアウト"

**原因**: Trackerサーバーに到達できない

**確認**:
```bash
# Trackerサーバーで
netstat -an | grep 9000

# クライアントPCで
ping your-vps.com
```

**解決**:
1. VPSのファイアウォール確認
2. クラウドのセキュリティグループ確認
3. ホスト名のスペルミス確認

### 🔴 "ピアが見つからない"

**原因1**: パスワードが違う

**解決**:
```bash
# 両方のPCで同じパスワード使用
--password sharethis
```

**原因2**: Trackerホストが違う

**解決**:
```bash
# 環境変数確認
echo %PRISM_TRACKER%  # Windows
echo $PRISM_TRACKER   # Linux/Mac
```

**原因3**: 対称NATの可能性

**解決**:
- ルーターの設定を確認
- ポートフォワーディングを試す
- 別のネットワークで試す

### 🔴 "シャード送信失敗"

**原因**: NAT Hole Punchingが完了していない

**解決**:
```bash
# 60秒待つ（ピア発見に時間がかかる）
# ダッシュボードを再読み込み
```

---

## 詳細設定

### 環境変数を永続化

**Windows（システム環境変数）**:
1. 「システムのプロパティ」→「環境変数」
2. 「新規」をクリック
3. 変数名: `PRISM_TRACKER`
4. 変数値: `your-vps.com`

**Linux/Mac（.bashrc/.zshrc）**:
```bash
echo 'export PRISM_TRACKER=your-vps.com' >> ~/.bashrc
source ~/.bashrc
```

### カスタムポート使用

**Tracker側**:
```bash
python signaling_server.py --port 9999
```

**クライアント側**:
```python
# コード修正が必要
tracker_port=9999
```

### 複数Tracker使用

将来的に複数Trackerをサポート予定：
```bash
set PRISM_TRACKER=tracker1.com,tracker2.com,tracker3.com
```

---

## パフォーマンス最適化

### Trackerサーバー

**推奨スペック**:
- CPU: 1 core
- RAM: 512 MB
- 帯域: 1 Mbps
- OS: Ubuntu 20.04 LTS

**最適化**:
```bash
# スワップ無効化（SSD保護）
sudo swapoff -a

# ファイル記述子上限増加
ulimit -n 65535
```

### クライアント

**アップロード速度向上**:
- k=2, m=3（少数のシャード）
- より多くのピアに接続

**ダウンロード速度向上**:
- 並列シャード取得（将来実装）

---

## セキュリティベストプラクティス

### Trackerサーバー

1. **SSHキー認証のみ許可**:
```bash
sudo nano /etc/ssh/sshd_config
# PasswordAuthentication no
sudo systemctl restart sshd
```

2. **fail2ban導入**:
```bash
sudo apt install fail2ban
sudo systemctl enable fail2ban
```

3. **定期的なアップデート**:
```bash
sudo apt update && sudo apt upgrade -y
```

### クライアント

1. **強力なパスワード使用**:
```bash
--password "MyVerySecurePassword123!@#"
```

2. **ファイアウォール有効化**:
```bash
# Windows Defender有効
# Linuxはufwを使用
sudo ufw enable
```

---

## ステータス確認コマンド

### Trackerサーバー

**接続中のピア確認**:
```bash
# Tracker起動中のターミナルに60秒ごとに表示
📊 サーバーステータス
接続中のピア: 5
```

**手動確認**:
```bash
netstat -an | grep 9000 | grep ESTABLISHED
```

### クライアント

**ダッシュボードで確認**:
- 右上「接続ピア」の数
- アクティビティログ
- ストレージ収支

---

## 次のステップ

### 友達を招待

1. TrackerホストをシェアSend them: `your-vps.com`
2. 同じパスワードをシェア
3. セットアップ手順を送る

### コミュニティTracker

公開Trackerを立てる場合：
```bash
# ドメイン取得
tracker.prism.network

# SSL証明書（将来対応）
```

---

## FAQ

**Q: Trackerサーバーは必須？**
A: インターネット越しで接続する場合は必須です。LAN内のみなら不要。

**Q: Trackerがダウンしたら？**
A: 既に接続済みのピアとは通信継続可能。新しいピアは発見できません。

**Q: Trackerは何を見られる？**
A: ノードIDとIPアドレスのみ。ファイルの内容は見られません（暗号化済み）。

**Q: 通信料金は？**
A: クライアント側は通常のインターネット通信料金。Trackerサーバーは月額$5程度のVPSで十分。

**Q: 速度は？**
A: 両者のインターネット回線速度に依存。通常1-10 Mbps程度。

---

## まとめ

これで世界中どこからでもPrismで接続できます！

**セットアップ時間**: 約15分
**必要なスキル**: 基本的なコマンド操作
**コスト**: VPS代月額$5程度（無料枠でも可）

**Give to Get - 世界規模で！** 🌈
