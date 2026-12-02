# PDF文書のRAG検索プロトタイプ

[![CI](https://github.com/wongi-jeong/java-kotlin-mcp-server-prototype/actions/workflows/ci.yml/badge.svg)](https://github.com/wongi-jeong/java-kotlin-mcp-server-prototype/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
![Kotlin](https://img.shields.io/badge/Kotlin-2.4-7F52FF?logo=kotlin&logoColor=white)
![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-PostgreSQL-4169E1?logo=postgresql&logoColor=white)

PDF文書を対象にしたRAG（検索拡張生成）の検索部分を、一から実装したプロトタイプです。PDFを置くと自動で埋め込みを作ってPostgreSQL（pgvector）に保存し、質問に近い箇所を取り出します。埋め込みはOllamaでローカルに生成するため、文書を外部のサービスに送りません。検索はMCP（Model Context Protocol）のツールとして公開し、AIアシスタントから呼び出せます。

| 項目 | 内容 |
|---|---|
| 期間 | 2026年6月（約3週間） |
| 位置づけ | 研修期間中に、RAGとMCPの学習のために一人で作った試作 |
| 担当 | 設計から実装、Dockerでの実行環境まですべて |

韓国語版: [README.ko.md](README.ko.md)

![pdf_searchツールの呼び出し](docs/demo-1.png)

## 見てほしいところ

コード内のコメントは韓国語です。

| 場所 | 内容 |
|---|---|
| [VectorStoreService.java](java-server/src/main/java/com/example/mcp/VectorStoreService.java) | ベクトル検索とキーワード検索を組み合わせるハイブリッド検索 |
| [PdfParserService.java](java-server/src/main/java/com/example/mcp/PdfParserService.java) | 段落と文の区切りを保つチャンク分割 |
| [MinioWebhook.kt](kotlin-server/src/main/kotlin/com/example/mcp/MinioWebhook.kt) | ファイルの追加と削除を受け取り、索引を更新する処理 |
| [DEPLOYMENT.md](DEPLOYMENT.md) | 本番環境向けの権限分離と通信の設定（韓国語） |

## 作った理由

研修でAIと業務システムの連携を扱うことになり、RAGの仕組みを資料で読むだけでなく、実際に作って理解するために始めました。社内文書の検索を想定し、文書の分割、埋め込み、保存、検索までを一から実装しています。MCPは、作った検索をAIアシスタントから試すための入口として使いました。サンプルのPDFは架空の内容で、実在の企業のデータは含みません。

## 仕組み

`pdfs`バケットにPDFを置くと、MinIOがWebhookでサーバーに知らせます。サーバーはPDFを取得し、チャンクに分けて埋め込みを作り、pgvectorに保存します。PDFを削除すると、対応する索引も消えます。

| サービス | 役割 |
|---|---|
| mcp-server（Kotlin、Ktor） | 検索をMCPのツールとして公開。ツールは`pdf_search`、`echo`、`add` |
| minio | PDFの保管。追加と削除をWebhookで通知 |
| ollama | 埋め込みの生成（`nomic-embed-text`、768次元） |
| pgvector（PostgreSQL） | 埋め込みの保存と検索（HNSWインデックス） |
| caddy | 本番環境でのHTTPS終端。ローカルでは使わない |

MCPの入出力はKotlin、検索と索引のロジックはJavaで書き、2つのモジュールに分けています。

## 工夫した点

### ベクトル検索だけでは拾えない語をキーワードで補う

型番や固有名詞のような語は、意味の近さだけでは拾いにくいものです。そこでキーワード検索の結果も取得し、RRF（Reciprocal Rank Fusion）で順位を統合しています。意味の近さを主、キーワードの一致を補助として重みをつけました。

### 日本語のキーワード検索

日本語は単語の間に空白がないため、空白で区切る方法ではキーワードを取り出せません。漢字とかなが続く部分は2文字ずつに分け、その一致数で判定しています。

### 関係のない結果を返さない

質問と関係の薄いチャンクを返すと、AIの回答が不正確になります。類似度が基準に満たない結果は除外し、キーワードがはっきり一致した結果だけは残すようにしました。基準値は`min_score`で調整できます。

### ファイルを置くだけで索引を更新

利用者が索引の作成を意識しなくて済むように、保存用のツールは設けていません。ファイルの追加と削除をWebhookで受け取り、索引を自動で更新します。

### 権限を分ける

サーバーは読み取り専用のアカウントでストレージに接続します。アップロード用のアカウントは別に作り、管理者アカウントは初期設定にだけ使います。本番環境ではストレージのポートを外部に公開しません。

## 検索の例

```text
# 意味とキーワードの両方で一致（日本語の質問）
pdf_search(query="残業アラートメールは誰に届きますか？", top_k=2)

[pdfs/samples/acme_timetrack_manual_ja.pdf | chunk #0 | score 0.71 | match hybrid]
受信者の権限が「総務」または「システム」のとき全部門の情報が、
「所属長」のとき自部門の情報のみが送信されます。

# 韓国語の質問で日本語の文書を取得
pdf_search(query="야간 근무 시간은 어떻게 집계돼?", top_k=1)

[pdfs/samples/acme_timetrack_manual_ja.pdf | chunk #0 | score 0.63 | match vector]
設定した開始・終了の間の労働時間を「深夜」時間として集計します。

# 関係のない質問は除外
pdf_search(query="会社の駐車場ルール", min_score=0.6)
→ 検索結果がありません。
```

スコアとチャンク番号は一例で、環境によって変わります。

![検索結果にもとづく回答](docs/demo-2.png)

## 使用技術

| 領域 | 技術 |
|---|---|
| 検索と索引 | Java 21, PostgreSQL, pgvector（HNSWインデックス） |
| MCPサーバー | Kotlin 2.4, Ktor 3.4, MCP Kotlin SDK 0.13 |
| 埋め込み | Ollama（nomic-embed-text） |
| ストレージ | MinIO（S3互換） |
| 実行環境とCI | Docker Compose, Caddy, GitHub Actions |

## 動かし方

DockerとDocker Compose v2が必要です。次のコマンドで、設定ファイルの生成から起動、サンプルPDFの登録、動作確認までを行います。初回は埋め込みモデルの取得に数分かかります。

```bash
bash scripts/quickstart.sh
```

起動後は、MCPクライアントを `http://localhost:3001/mcp` に接続します。

| ツール | 引数 | 説明 |
|---|---|---|
| `pdf_search` | `query`（必須）、`top_k`（既定5）、`min_score`（既定0.6） | ハイブリッド検索 |
| `echo` | `message` | 入力をそのまま返す（接続確認用） |
| `add` | `a`、`b` | 2つの数の和（接続確認用） |

<details>
<summary>手動で起動する</summary>

```bash
cp .env.example .env
docker compose up -d --build pgvector ollama minio minio-init mcp-server
```

ローカルでは`docker-compose.override.yml`が自動で読み込まれ、MinIOを`localhost`に公開します。MinIOのコンソールは `http://localhost:9001` です。

</details>

<details>
<summary>うまく動かないとき</summary>

| 症状 | 原因と対処 |
|---|---|
| `password authentication failed for user "postgres"` | `.env`のパスワードを変えたが、ボリュームが古いパスワードで初期化されている。ボリュームを作り直すか、`ALTER USER`でパスワードを変更 |
| `min_score`などの引数が効かない | クライアントが古いツール定義を保持している。クライアントを接続し直す |
| 最初の検索がタイムアウトする | Ollamaのモデルの読み込みに時間がかかっている。少し待って再実行 |
| MinIOのコンソールに接続できない | `docker compose port minio 9001`でポートの公開を確認 |

</details>

## リポジトリの構成

```
kotlin-server/                # MCPサーバー、ツール、Webhook（Kotlin）
java-server/                  # 埋め込み、保存、検索のロジック（Java）
docker-compose.yml            # 全体の構成（本番基準）
docker-compose.override.yml   # ローカル用の上書き設定
minio/provision.sh            # バケット、ポリシー、アカウントの初期設定
scripts/                      # 起動と動作確認のスクリプト
pdfs/samples/                 # 架空のサンプルPDF
DEPLOYMENT.md                 # 本番環境向けの設定（韓国語）
```

## 今後の課題

- 自動テストの追加。現在は動作確認用のスクリプトのみ
- 検索精度の定量的な評価
