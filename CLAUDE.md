# WuppieFuzz - CLAUDE.md

## プロジェクト概要

WuppieFuzz は TNO が開発したカバレッジ誘導型 REST API ファザー。LibAFL 上に構築された Rust プロジェクト。
論文: "WuppieFuzz: Coverage-Guided, Stateful REST API Fuzzing" (arXiv:2512.15554v1)

最終目標: **論文の内容に基づき、このコードを正確に再現実装する。**

## ビルド・テスト・lint コマンド

```bash
# ビルド
cargo build

# 全テスト実行
cargo test --workspace --verbose

# 単一テスト実行
cargo test <テスト名>

# フォーマットチェック
cargo fmt --check

# lint
cargo clippy -- -D warnings

# ドキュメント生成
cargo doc --no-deps
```

## アーキテクチャ

### 2フェーズ構成

1. **Phase 1: Seed Corpus 生成** - OpenAPI スペックから依存関係グラフを構築し、初期コーパスを生成
2. **Phase 2: Fuzzing Loop** - LibAFL の HavocScheduledMutator (31個の Mutator) で変異 → 実行 → カバレッジフィードバック

### サブコマンド (main.rs)

| コマンド | 説明 |
|---------|------|
| `fuzz` | メインのファジング実行 |
| `output-corpus` | 初期コーパス生成のみ |
| `reproduce` | クラッシュ再現 |
| `verify-auth` | 認証設定確認 |
| `version` / `license` / `sbom` | 情報表示 |

### ソース構成

```
src/
├── main.rs                    # エントリーポイント (CLI コマンド分岐)
├── configuration.rs           # CLI 引数解析 (clap)
├── fuzzer.rs                  # メインファジングループ (LibAFL 統合)
├── executor.rs                # HTTP リクエスト実行 (SequenceExecutor)
├── state.rs                   # カスタム FuzzerState
├── types.rs                   # 型定義 (Feedback, Observer, Scheduler)
├── parameter_feedback.rs      # パラメータフィードバック
├── parameter_access.rs        # レスポンスからのパラメータ抽出
├── monitors.rs                # イベント監視
├── reproducer.rs              # クラッシュ再現
├── authentication/            # 認証 (Bearer, OAuth, Cookie, Custom)
├── coverage_clients/          # カバレッジ収集 (JaCoCo, LCOV, Coverband, Dummy)
├── input/                     # OpenApiInput, OpenApiRequest, ParameterContents
├── openapi/                   # OpenAPI パース・リクエスト構築・レスポンス検証
├── openapi_mutator/           # 31個の Mutator (Contents系23 + Series系8)
├── initial_corpus/            # 初期コーパス生成・依存関係グラフ
│   └── dependency_graph/      # 正規化・トポロジカルソート
└── reporting/                 # レポート・SQLite
```

### 主要な依存関係

- `libafl` / `libafl_bolts` (0.15.4) - ファジングフレームワーク
- `openapiv3-extended` (6.0.1) - OpenAPI スペック解析 (v2/v3)
- `reqwest` (0.12) - HTTP クライアント
- `z3` (0.19, bundled) - SMT ソルバー
- `petgraph` - 依存関係グラフ
- `porter-stemmer` - パラメータ名正規化

## テスト方針

- TDD で進める（テストを先に書く → 失敗確認 → 実装）
- テストは `#[cfg(test)]` モジュールで各ファイルに配置
- 共通テストユーティリティ: `src/openapi_mutator/test_helpers.rs`
- 統合テストディレクトリ (`tests/`) は現在なし

## 技術的な詳細ドキュメント

- `docs/fuzz_generation_strategy.md` - ファジング生成戦略の詳細まとめ（日本語）

## コーディング規約

- Rust Edition 2024
- `cargo fmt` に従う
- `cargo clippy` の警告をゼロに保つ
- release ビルド: LTO有効, panic=abort, opt-level=3
