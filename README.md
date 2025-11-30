# Prism - P2P相互バックアップネットワーク

**脱クラウド、脱サブスクリプション。市民によるクラウドストレージ。**

## 概要

Prismは、Google DriveやiCloudに代わる、P2P型の分散ストレージシステムです。
ユーザー同士でストレージ容量を貸し借りし、暗号化されたデータを安全に保管します。

### 核心技術

- **消失訂正符号 (Erasure Coding)**: データを数学的に分割し、一部が失われても復元可能
- **自動修復**: ノードの離脱を検知し、自動的に冗長性を維持
- **エンドツーエンド暗号化**: データは暗号化されてから分散されるため、他人には読めない

## アーキテクチャ

```
[ユーザーA のPC]
    ↓ (暗号化 + 分割)
[15個のデータ片]
    ↓ (P2P配布)
[ユーザーB, C, D... のPC] ← どの10個でも復元可能
```

## ビジネスモデル

### Freeプラン
- 保存先: 100% 他人のPC
- 容量: 自分が貸し出した分と同じだけ使える
- 義務: ストレージの提供が必要

### Proプラン (月額500円)
- 保存先: 50% P2P + 50% 運営の信頼サーバー
- 絶対消えない保証
- ストレージ提供義務なし

## 開発ロードマップ

### フェーズ1: プロトタイプ ✅ 完了
- [x] ファイル暗号化
- [x] 消失訂正符号による分割
- [x] データ復元
- [x] ローカルテスト

### フェーズ2: LAN内実験 ✅ 完了
- [x] ソケット通信実装
- [x] ノード検出機能（ブロードキャスト）
- [x] LAN内でのP2P転送
- [x] 分散ストレージマネージャー
- [x] ヘルスチェック機能

### フェーズ3: アルファ版（次の目標）
- [ ] 中央マッチングサーバー
- [ ] インターネット越しのP2P通信（NAT越え）
- [ ] 自動修復システム
- [ ] Web UI

### フェーズ4: 有料化
- [ ] アンカーノード (信頼サーバー) 実装
- [ ] 課金システム
- [ ] ユーザー認証

## 技術スタック

- **言語**: Python 3.8+
- **暗号化**: `cryptography` (AES-256)
- **消失訂正**: `pyeclib` or `zfec`
- **通信**: `socket`, `asyncio`
- **将来**: Web UI (Flask/FastAPI)

## 使い方

### 依存関係インストール
```bash
cd prism/Prism
pip install -r requirements.txt
```

### フェーズ1: ローカルテスト（暗号化・分割・復元）
```bash
# デモを実行
python demo.py

# CLIツールとして使用
python prism.py split myfile.pdf -o ./shards -p mypassword
python prism.py reconstruct ./shards myfile -o restored.pdf -p mypassword
```

### フェーズ2: P2P分散ストレージ
```bash
# Prismノードを起動
python prism_cli.py --password mysecret --storage 100

# ノード起動後のコマンド例
prism> upload myfile.pdf         # ファイルをP2Pネットワークに保存
prism> list                       # 保存済みファイル一覧
prism> peers                      # 接続中のピア一覧
prism> health                     # シャード健康状態チェック
prism> status                     # ノードステータス
prism> quit                       # 終了
```

### 個別モジュールのテスト
```bash
# P2Pノード検出テスト
python p2p_node.py

# シャード転送テスト（受信側）
python p2p_transfer.py

# シャード転送テスト（送信側、別ターミナルで）
python p2p_transfer.py sender
```

## ライセンス

MIT License - 自由に使用・改変可能

## 貢献

このプロジェクトは「巨大テック企業に依存しない未来」を目指しています。
バグ報告、機能提案、プルリクエスト歓迎！
