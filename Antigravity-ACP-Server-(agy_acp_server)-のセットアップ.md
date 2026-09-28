# Antigravity ACP Server (`agy_acp_server`) のセットアップ

Google Antigravity は、ACP (Agent Client Protocol) に対応した公式の ACP Server を提供しています。

`agy_acp_server` を利用すると、ZedなどのACP対応クライアントや、自作のACPクライアントからAntigravity Agentを操作できます。

> **Note**
>
> `agy_acp_server` は MCP Server ではなく **ACP Server** です。
>
> 通常の `agy` CLI の `--input-format=stream-json` / `--output-format=stream-json` とは別のインターフェースです。

## 公式配布元

Google Antigravity のACP Serverは、ACP Registryに `antigravity-acp` として登録されています。

登録情報:

```text
Name: Google Antigravity
Author: Google LLC
Binary: agy_acp_server.par
```

macOS / Linux / Windows向けのバイナリが提供されています。

最新バージョンとダウンロードURLはACP Registryを参照してください。

```text
https://github.com/agentclientprotocol/registry/blob/main/antigravity-acp/agent.json
```

---

## macOSへのインストール

### 1. CPUアーキテクチャを確認

```bash
uname -m
```

Apple Silicon:

```text
arm64
```

Intel Mac:

```text
x86_64
```

---

## Apple Silicon Mac

インストール先を作成します。

```bash
mkdir -p ~/.local/share/antigravity-acp
cd ~/.local/share/antigravity-acp
```

ACP Registryで指定されているmacOS ARM64版をダウンロードします。

```bash
curl -L \
  https://dl.google.com/agy-extensions/releases/macos/agy-acp-server-1.2.1-darwin-arm64.zip \
  -o agy-acp.zip
```

展開します。

```bash
unzip agy-acp.zip
```

実行権限を付与します。

```bash
chmod +x agy_acp_server.par
```

確認:

```bash
./agy_acp_server.par --help
```

---

## Intel Mac

Intel Macの場合はx86_64版を使用します。

```bash
mkdir -p ~/.local/share/antigravity-acp
cd ~/.local/share/antigravity-acp

curl -L \
  https://dl.google.com/agy-extensions/releases/macos/agy-acp-server-1.2.1-darwin-x86_64.zip \
  -o agy-acp.zip

unzip agy-acp.zip
chmod +x agy_acp_server.par
```

---

## macOS Gatekeeperで実行できない場合

macOSによって実行がブロックされる場合があります。

ダウンロード元がGoogle公式の `dl.google.com` であることを確認した上で、必要に応じてquarantine属性を削除します。

```bash
xattr -cr ~/.local/share/antigravity-acp
```

その後、再度実行します。

```bash
~/.local/share/antigravity-acp/agy_acp_server.par
```

---

# PATHから利用する場合

Google公式の配布では、`agy_acp_server.par` を `/usr/local/bin` や `~/.local/bin` にインストールする手順は特に提供されていません。

ACPクライアントから絶対パスで直接起動しても問題ありません。

```text
~/.local/share/antigravity-acp/agy_acp_server.par
```

PATHから呼びたい場合は、任意でsymlinkを作成できます。

```bash
mkdir -p ~/.local/bin

ln -s \
  ~/.local/share/antigravity-acp/agy_acp_server.par \
  ~/.local/bin/agy_acp_server
```

`~/.local/bin` がPATHに入っていない場合:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

確認:

```bash
which agy_acp_server
```

```bash
agy_acp_server --help
```

> このsymlinkによるPATHへの追加はGoogle公式のインストール手順ではなく、ローカルで使いやすくするための任意設定です。

---

# 基本的な使い方

`agy_acp_server` は通常の対話CLIではありません。

例えば、

```bash
agy_acp_server
```

を実行した後に、

```text
このコードを修正して
```

と入力して使うものではありません。

ACPクライアントから、stdin/stdout経由でJSON-RPCを送信して利用します。

```text
ACP Client
    │
    │ JSON-RPC / stdio
    ▼
agy_acp_server
    │
    ▼
Google Antigravity
```

---

# ACPの基本フロー

典型的な通信フローは次のようになります。

```text
initialize
    ↓
authenticate
    ↓
session/new
    ↓
session/prompt
    ↓
session/update
    ↓
session/prompt response
```

## initialize

最初にACP接続を初期化します。

例:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": 1,
    "clientCapabilities": {}
  }
}
```

Agent側からcapabilityや利用可能な認証方法が返されます。

---

# 認証

Antigravityの認証はGoogleアカウント等を利用します。

ACPクライアントは `initialize` で返された認証方式を確認して認証処理を行います。

Google Antigravityでは、個人GoogleアカウントによるOAuthなどが利用できます。

認証後にセッションを開始します。

---

# セッション作成

例:

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "session/new",
  "params": {
    "cwd": "/Users/yourname/projects/example",
    "mcpServers": []
  }
}
```

`cwd` にはAgentに操作させるプロジェクトの絶対パスを指定します。

---

# Prompt送信

作成された `sessionId` を利用します。

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "session/prompt",
  "params": {
    "sessionId": "<SESSION_ID>",
    "prompt": [
      {
        "type": "text",
        "text": "このプロジェクトの構造を解析してください"
      }
    ]
  }
}
```

処理中の出力やTool Callなどは `session/update` として通知されます。

---

# Node.js / TypeScriptから利用する

ACPのJSON-RPCを直接実装することもできますが、ACP公式SDKを利用できます。

```bash
npm install @agentclientprotocol/sdk
```

`agy_acp_server` は子プロセスとして起動します。

概念的には:

```ts
import { spawn } from "node:child_process";

const agent = spawn(
  `${process.env.HOME}/.local/share/antigravity-acp/agy_acp_server.par`,
  [],
  {
    stdio: ["pipe", "pipe", "inherit"],
  },
);
```

そのstdin/stdoutをACP Clientに接続します。

構成:

```text
Node.js / TypeScript
        │
        │ spawn
        ▼
agy_acp_server.par
        │
        ▼
Google Antigravity
```

---

# `agy stream-json` との違い

Antigravity CLIには次のようなheadlessインターフェースもあります。

```bash
agy \
  --input-format=stream-json \
  --output-format=stream-json
```

これはAntigravity独自のstream-jsonプロトコルです。

一方、

```text
agy_acp_server.par
```

はACP標準プロトコルを使用します。

```text
agy stream-json

Application
    │
    │ Antigravity独自NDJSON
    ▼
agy
```

```text
agy_acp_server

Application
    │
    │ ACP / JSON-RPC
    ▼
agy_acp_server
    │
    ▼
Antigravity
```

複数のCoding Agentを同じクライアントから扱う場合は、ACPを利用することでAgent間のインターフェースを共通化しやすくなります。

---

# Devin ACPとの関係

DevinのACPと基本的な使い方は同じです。

例えば:

```text
Devin

ACP Client
   ↓
devin acp
```

Antigravity:

```text
Antigravity

ACP Client
   ↓
agy_acp_server.par
```

どちらも基本的には、

```text
initialize
session/new
session/prompt
session/update
session/cancel
```

といったACPの共通インターフェースを利用できます。

そのため、ACP Client部分を共通化し、起動するAgentだけを切り替える構成にできます。

```text
              ┌─ devin acp
ACP Client ───┤
              ├─ agy_acp_server.par
              └─ その他ACP Agent
```

---

# バージョン更新

`agy_acp_server` はACP Registryで配布バージョンが更新されるため、最新バージョンはRegistryを確認してください。

```text
https://github.com/agentclientprotocol/registry/blob/main/antigravity-acp/agent.json
```

固定バージョンのURLをスクリプト等へ埋め込む場合は、Antigravity ACP Server更新時にURLも更新する必要があります。

---

## References

- Google Antigravity IDE Extensions  
  https://antigravity.google/docs/ide/extensions/

- ACP Registry / Google Antigravity  
  https://github.com/agentclientprotocol/registry/blob/main/antigravity-acp/agent.json

- Agent Client Protocol  
  https://agentclientprotocol.com/