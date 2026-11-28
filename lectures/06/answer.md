# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：

## 宿題

- 取り組んだレベル：発展
- やったこと：
  普段の開発で利用しているCodexのMCPサーバー設定方法を公式ドキュメントで調べ、演習の `app/mcp_servers.json` と比較した。

- 結果：

  | 比較項目 | 演習 | Codex |
  |---|---|---|
  | 設定形式 | JSON | TOML |
  | 設定ファイル | app/mcp_servers.json | config.toml |
  | サーバー定義 | mcpServers | mcp_servers |
  | 起動コマンド | command | command |
  | 起動引数 | args | args |
  | URL接続 | url | url |
  | 有効範囲 | 演習アプリ | ユーザー単位・プロジェクト単位 |

  Codexのユーザー単位の設定ファイルは
  `~/.codex/config.toml` にあり、
  プロジェクト単位の設定は `.codex/config.toml` に記述する。
  プロジェクト単位の設定は、信頼済みのプロジェクトで有効になる。

  演習の設定をCodex形式に変換すると、以下のようになる。

  ```toml
  [mcp_servers.glossary]
  command = "uv"
  args = ["run", "python", "-m", "app.mcp_server"]
  ```

  URLによる接続の設定例は以下のとおり。

  ```toml
  [mcp_servers.openaiDeveloperDocs]
  url = "https://developers.openai.com/mcp"
  ```

  今回は設定方法の調査と比較を行い、
  実際の接続テストは行っていない。

- 気づき・疑問：
  設定ファイルの形式は異なるが、MCPサーバーへの
  接続に必要な基本的な設定項目は共通していることが分かった。
  普段利用しているCodexでも自作のMCPサーバーを
  接続できるため、既存の業務支援ツールや
  自動化システムとの連携にも活用できそうだと感じた。
  また、プロジェクトごとに利用するMCPサーバーを
  切り替えられる点も、実際の開発に役立つと考えた。

### 調査日・参考資料

調査日：2026年11月29日

- OpenAI公式：構成リファレンス
  https://developers.openai.com/ja-JP/docs/config-file/config-reference
- OpenAI公式：Docs MCP
  https://developers.openai.com/learn/docs-mcp