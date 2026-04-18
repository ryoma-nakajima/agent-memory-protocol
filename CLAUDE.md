# AMP (Agent Memory Protocol)

## 概要

AIエージェントの記憶管理を標準化するオープンプロトコル。
MCPがツール呼び出しを標準化したように、AMPは記憶の保存・検索・共有・忘却を標準化する。

AKARI OS アーキテクチャにおいて、AMP は **Memory Layer**（記憶層）の中核プロトコルとして位置付けられる。
Pool（素材 Knowledge Store）と並んで、AKARI Core 基盤の永続層を構成する。

```
AKARI Core 基盤
  ├─ Shell（器）
  ├─ Agent Runtime（7 Reference Agents + Module-supplied Agents）
  ├─ Memory Layer  ← AMP はここ（Pool と並ぶ記憶の標準規格）
  ├─ Semantic Layer（M2C + ACE）
  └─ Protocol Suite（MCP / M2C / AMP / ACE）
```

## 関連プロジェクト

> 全リポの一覧・依存関係は **[akari-os/MAP.md](../akari-os/akari-os/MAP.md)** を参照。
> AMP は AKARI Protocol Suite の一部として、Memory Layer を担う。

## 技術スタック

- プロトコル仕様: Markdown + JSON Schema
- 型定義: TypeScript（informative）
- ライセンス: Apache 2.0

## ディレクトリ構成

```
spec/
├── v0.1/
│   ├── protocol.md      ← コアプロトコル仕様
│   ├── schema.json      ← MemoryRecord JSON Schema
│   └── ja/              ← 日本語訳
│       └── protocol.md
examples/                ← 利用例
docs/                    ← 補足ドキュメント
```

## 開発ルール

- 英語が正本、日本語は翻訳
- M2Cと用語・構造の一貫性を保つ
- JSON Schemaが protocol.md の型定義と常に一致すること
