# freee MCP を CLI + Agent Skill に再構築してトークン効率を改善した話

こんにちは、CTOの小笠原です。

freee が公式に公開している MCP サーバー [freee/freee-mcp](https://github.com/freee/freee-mcp) を fork して、CLI + Agent Skill アーキテクチャに再構築した [@yamitzky/freee](https://github.com/yamitzky/freee-cli) を公開しました。この記事では、なぜ MCP ではなく CLI + Skill という構成を選んだのか、その背景と実装について紹介します。

## freee MCP について

freee 社は、AI エージェントから freee API を操作するための MCP（Model Context Protocol）サーバーを公式に公開しています。会計・人事労務・請求書・工数管理・販売の 5 つの API に対応しており、Claude Desktop や Claude Code から freee の操作ができるようになっています。

公式にこうした連携ツールを公開してくださっている freee 社には感謝しています。実際に使ってみて「AI から会計ソフトを操作できる」という体験は素晴らしいものでした。

ただ、実際に日常的に使ってみると、いくつかの課題を感じるようになりました。

## MCP で感じた課題

### トークン効率

MCP サーバーは、ツール定義（ツール名・パラメータスキーマ）をエージェントのコンテキストに公開します。freee API のようにエンドポイントが多い API では、ツール定義だけでかなりのトークンを消費します。さらに、API レスポンスは JSON がそのままエージェントに返るため、大量のフィールドを含む freee API のレスポンスはコンテキストウィンドウを圧迫します。

### 権限制御の難しさ

Claude Code では、外部ツールの実行を permission wildcards で制御できます。たとえば `curl https://api.example.com/read*` のように、特定パターンのコマンドだけを許可できます。

しかし MCP ツールの場合、この仕組みが使いづらいです。「取引の参照は自動許可するが、作成・削除は都度確認」といった細かい制御をしたくても、MCP のツール名ベースでは実現が難しい状況でした。

## CLI + Agent Skill という選択肢

こうした課題を感じていたところ、Notion が [makenotion/skills](https://github.com/makenotion/skills) で公開している `ntn` CLI + Skills の構成を知りました。

この構成は以下のような設計になっています：

- Skill（SKILL.md）: CLI の使い方と API リファレンスを Markdown で記述。エージェントのコンテキストに最小限の情報だけを注入する
- CLI（`freee` コマンド）: 実際の API 呼び出しは CLI 経由で行う。`--help`, `--spec` で API 仕様をオンデマンドで取得できる

この設計の肝は、API スキーマ全体をエージェントのコンテキストに載せないことです。必要な情報は CLI の自己文書化コマンドでその都度取得する。これにより初期コンテキストが軽くなり、トークン消費を大幅に削減できます。

この構成を freee API にも適用できるのではないか、という仮説から [@yamitzky/freee](https://github.com/yamitzky/freee-cli) を作りました。

### アーキテクチャ

```mermaid
sequenceDiagram
    participant User as ユーザー
    participant Claude as Claude Code
    participant Skill as Agent Skill<br/>(API リファレンス)
    participant CLI as freee CLI<br/>(ローカル)
    participant API as freee API

    User->>Claude: リクエスト<br/>「取引一覧を取得して」

    Note over Claude,Skill: 1. SKILL からリファレンスを取得
    Claude->>Skill: freee-cli-skill 呼び出し
    Skill-->>Claude: API リファレンス注入<br/>(エンドポイント、パラメータ仕様)

    Note over Claude,CLI: 2. CLI で API を実行
    Claude->>CLI: freee accounting get deals<br/>type==income limit==10

    Note over CLI,API: 3. freee API への通信
    CLI->>API: GET /api/1/deals<br/>Authorization: Bearer xxx
    API-->>CLI: JSON レスポンス

    CLI-->>Claude: コンパクトなテーブル出力
    Claude-->>User: 結果を整形して表示
```

Skill が API リファレンスを段階的にコンテキストに注入し、CLI が認証・リクエスト検証・API 呼び出しを担当します。それぞれが役割を分担することで、トークン効率とユーザー体験の両立を狙っています。

## 実装のポイント

### コマンド体系と権限制御

コマンド体系を `freee <service> <method> <path>` に設計しました。

```bash
freee accounting get deals          # 取引一覧を取得
freee accounting post deals key=val # 取引を作成
freee hr get employees              # 従業員一覧を取得
```

service は `accounting`, `hr`, `invoice`, `pm`, `sm` の 5 つに対応しています。

この設計により、Claude Code の permission wildcards で細かい制御が可能になります：

```
freee accounting get*    → 会計の参照系を自動許可
freee accounting post*   → 会計の作成系は都度確認
freee hr*                → 人事労務系はすべて都度確認
```

### コンパクト出力

MCP では API レスポンスの JSON がそのままエージェントに渡されますが、CLI ではコンパクトなテーブル形式に変換して出力します。

```
# MCP（JSON そのまま）
{"deals": [{"id": 1, "company_id": 12345, "issue_date": "2025-01-15", "type": "income", "ref_number": "", "status": "settled", ...（数十フィールド）}, ...]}

# CLI（テーブル出力）
id    issue_date  type    amount   partner
1     2025-01-15  income  100000   株式会社A
2     2025-01-20  expense 50000    株式会社B
```

これにより、同じ情報を得るのに消費するトークン数が大幅に減ります。必要に応じて `--json` フラグで生の JSON を取得することもできます。

### セルフドキュメント

CLI 自身が API ドキュメントを持っているため、エージェントは必要に応じて仕様を確認できます：

```bash
freee accounting ls             # エンドポイント一覧
freee accounting ls deals       # キーワードで絞り込み
freee accounting docs deals     # コンパクトな API ドキュメント
freee accounting help deals     # メソッド一覧
freee accounting spec deals     # 生の OpenAPI フラグメント
```

エージェントは最初にすべての API 仕様を読み込む必要はなく、必要なエンドポイントの仕様だけをその都度取得できます。

## トークン消費の比較

同じ操作「yamitzky@jxpress.net の2026年3月に出した支払い依頼一覧を出して」を、MCP 版と CLI 版で実行し、Claude Code のセッショントークン消費を比較しました。

| | MCP 版 | CLI 版 |
|---|---|---|
| トークン消費 | 38,137 | 27,500 |
| 削減率 | - | -27.9% |

約 28% のトークン削減が確認できました。

### なぜ差が出るのか

MCP 版のツール呼び出し（6ステップ）：

1. Skill ロード
2. `freee_get_current_company`（MCP ツール）で事業所取得
3. references ディレクトリを検索
4. `accounting-payment-requests.md` を80行読み込み
5. `freee_api_get` で users 取得 → JSON 全量（約20フィールド x 34人）
6. `freee_api_get` で payment_requests 取得 → JSON 全量（約20フィールド x 6件）

CLI 版のツール呼び出し（4ステップ）：

1. Skill ロード
2. `freee accounting docs payment_requests` → コンパクトなパラメータ一覧
3. `freee accounting get users` → テーブル出力（6フィールド x 10件 + 残件数）
4. `freee accounting get payment_requests ...` → テーブル出力（6フィールド x 6件）

主な差分のポイント：

- references ファイルの読み込みが不要（CLI の `docs` コマンドで代替）
- company_id の自動注入により `freee_get_current_company` が不要
- レスポンスがコンパクトテーブル形式（トップレベルのスカラーフィールドのみ、デフォルト10件）
- MCP のツール定義スキーマがコンテキストに載らない

## まとめ

Public API を AI エージェントから使う場合、MCP は手軽に導入できる一方で、エンドポイントが多い API ではトークン効率や権限制御に課題があります。CLI + Agent Skill の構成は、コンテキストへの情報注入を最小限に抑え、コマンド体系で権限を制御できるアプローチです。

[@yamitzky/freee](https://github.com/yamitzky/freee-cli) は [freee/freee-mcp](https://github.com/freee/freee-mcp) を元にした非公式フォークです。元プロジェクトの素晴らしい仕事に感謝しつつ、CLI + Skill の可能性を探る実験的な取り組みとして公開しました。

```bash
# インストール
npm install -g @yamitzky/freee

# セットアップ
npx @yamitzky/freee configure

# Claude Code Plugin として使う
claude plugin install yamitzky/freee-cli
```

興味のある方はぜひ試してみてください。
