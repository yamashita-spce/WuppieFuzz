# WuppieFuzz Fuzz生成戦略まとめ

## 1. 全体アーキテクチャ

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         OpenAPI スペック                                  │
│  (paths, parameters, schemas, examples, servers)                        │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    Phase 1: Seed Corpus 生成                             │
│  ┌──────────────────┐    ┌──────────────────┐    ┌──────────────────┐   │
│  │ 依存関係グラフ構築  │ → │ トポロジカルソート │ → │ パラメータ値生成   │   │
│  │ (名前の正規化)     │    │ (CRUD順)         │    │ (example/pattern) │   │
│  └──────────────────┘    └──────────────────┘    └──────────────────┘   │
│                                    │                                     │
│                                    ▼                                     │
│                         参照(OReference/IReference)の設定                 │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    Phase 2: Fuzzing Loop                                │
│                                                                         │
│   Seed Corpus ──→ HavocScheduledMutator ──→ 変異入力 ──→ 実行            │
│        ↑              (31個のMutator)              │                    │
│        │                                           ▼                    │
│        └──────── カバレッジフィードバック ←───── レスポンス検証            │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Phase 1: Seed Corpus 生成

### 2.1 依存関係グラフの構築

**目的:** エンドポイント間の「値の受け渡し」関係を発見

**処理フロー:**

```
入力: OpenAPI スペック
出力: DiGraph<Operation, ParameterMatching>

1. 各エンドポイントをノードとして追加
2. パラメータ名を正規化（stemming + コンテキスト）
3. 正規化名が一致するパラメータ間にエッジを追加
   条件: CRUD順 (POST < GET < PUT < PATCH < DELETE)
```

**関連ファイル:**
- `src/initial_corpus/dependency_graph/mod.rs` - グラフ構築
- `src/initial_corpus/dependency_graph/normalize.rs` - 正規化処理

### 2.2 リクエスト列の生成

```
入力: 依存関係グラフ
出力: Vec<OpenApiInput>

1. 連結成分に分割（関連するエンドポイント群）
2. 各成分をトポロジカルソート
3. ソート順にリクエストを並べる
```

### 2.3 パラメータ値の生成

**優先順位:**

| 順位 | ソース | 例 |
|------|--------|-----|
| 1 | `default` フィールド | `default: 0` |
| 2 | `example` フィールド | `example: "John"` |
| 3 | `pattern` (正規表現) | `pattern: "^[A-Z]{3}$"` → `"ABC"` |
| 4 | `enum` (全バリアント) | `enum: [active, inactive]` |
| 5 | 型別デフォルト値 | 下記参照 |

**型別デフォルト値:**

| 型 | 生成される値 |
|----|-------------|
| String (date) | `"1981-09-05"`, `"0000-01-01"` |
| String (datetime) | `"1981-09-05T10:00:00Z"` |
| String (email) | `"leaf@example.com"` |
| String (uuid) | `"550e8400-e29b-41d4-a716-446655440000"` |
| String (その他) | `""`, `"A"`, `"🎵"` |
| Integer | `-1`, `0`, `1`, `min`, `max` |
| Number | `-1.0`, `0.0`, `1.0`, `π` |
| Boolean | `true`, `false` |
| Array | 要素を `min_items`〜`max_items` 回繰り返し |
| Object | 各プロパティに再帰適用 |

**関連ファイル:**
- `src/openapi/examples.rs` - パラメータ値生成

### 2.4 参照の設定

依存エッジがある場合、パラメータ値を参照に変換:

```
パラメータ値 → OReference { request_index, parameter_access }

例:
  POST /stores のレスポンス "id" → GET /stores/{store_id} の "store_id"

  store_id: OReference {
    request_index: 0,
    parameter_access: Response(Body("id"))
  }
```

---

## 3. 正規化戦略

### 3.1 正規化の構造

```
正規化名 = stem(context) + "|" + stem(name)

例: "pet|id"
    ↑      ↑
  コンテキスト  パラメータ名
```

### 3.2 Stemming（語幹抽出）

Porter Stemmer を使用した英語語幹抽出:

```rust
fn stem(name: &str) -> String {
    porter_stemmer::stem(name).to_lowercase()
}
```

| 入力 | stem後 |
|------|--------|
| `widgets` | `widget` |
| `countries` | `countri` |
| `aircrafts` | `aircraft` |
| `stores` | `store` |

### 3.3 コンテキストの決定

| パラメータ種類 | コンテキスト取得元 | 例 |
|---------------|------------------|-----|
| Path | パラメータ直前のパス要素 | `/shop/pet/{name}` → `pet` |
| Query/Header/Cookie | パス最後の要素 | `/api/pets?limit=10` → `pets` |
| Body (ネストあり) | 親オブジェクトのキー | `{ "store": { "name": ... } }` → `store` |
| Body (トップレベル) | パス最後の要素 | `/stores` + `{ "name": ... }` → `stores` |

### 3.4 重複排除

コンテキストと名前の重複を排除:

```rust
// パターン1: アンダースコア/ハイフン区切り
"store_id" + context="store" → "id"

// パターン2: camelCase/PascalCase
"petId" + context="pet" → "id"
"PetID" + context="pet" → "id"
```

| 名前 | コンテキスト | 重複排除後 | 正規化 |
|------|-------------|-----------|--------|
| `store_id` | `stores` | `id` | `store\|id` |
| `petId` | `pet` | `id` | `pet\|id` |
| `PetID` | `pet` | `id` | `pet\|id` |
| `country_id` | `countries` | `id` | `countri\|id` |
| `user_name` | `user` | `name` | `user\|name` |

### 3.5 マッチング例

```yaml
# 例1: 基本的なCRUD
POST /stores:
  response: { "id": "abc123" }
  正規化: store|id

GET /stores/{store_id}:
  parameter: store_id
  正規化: store|id
→ マッチ成功!

# 例2: 複数形の吸収
POST /pets:
  response: { "id": "pet-1" }
  正規化: pet|id

GET /pet/{petId}:
  parameter: petId
  正規化: pet|id
→ マッチ成功!
```

---

## 4. Phase 2: 変異戦略

### 4.1 Mutator構成（31個）

```
havoc_mutations_openapi()
│
├── Contents系 (23個) ─ パラメータ値を変異
│   │
│   ├── ビット/バイト操作 (LibAFL)
│   │   ├── BitFlipMutator      ... 1ビット反転
│   │   ├── ByteFlipMutator     ... 1バイト反転
│   │   ├── ByteAddMutator      ... バイト加算
│   │   ├── ByteDecMutator      ... バイト減算
│   │   ├── ByteIncMutator      ... インクリメント
│   │   ├── ByteNegMutator      ... 符号反転
│   │   └── ByteRandMutator     ... ランダム値
│   │
│   ├── バイト列操作 (LibAFL)
│   │   ├── BytesCopyMutator    ... 部分コピー
│   │   ├── BytesDeleteMutator  ... 部分削除
│   │   ├── BytesExpandMutator  ... 拡張
│   │   ├── BytesInsertMutator  ... 挿入
│   │   ├── BytesSwapMutator    ... 交換
│   │   └── BytesSetMutator     ... 上書き
│   │
│   ├── ワード/Dword/Qword操作 (LibAFL)
│   │   ├── WordAddMutator      ... 2バイト加算
│   │   ├── DwordAddMutator     ... 4バイト加算
│   │   └── QwordAddMutator     ... 8バイト加算
│   │
│   ├── 興味深い値 (LibAFL)
│   │   ├── ByteInterestingMutator  ... 0, 255, -1 等
│   │   ├── WordInterestingMutator  ... 0xFFFF 等
│   │   └── DwordInterestingMutator ... 0xFFFFFFFF 等
│   │
│   └── 特殊文字列 (WuppieFuzz独自)
│       └── StringInterestingMutator
│             └── SQLi: "'", "\"", "' OR 1=1", "\"--" 等
│
└── Series系 (8個) ─ リクエスト列を変異
    │
    ├── 構造変更
    │   ├── AddRequestMutator       ... 新規リクエスト追加
    │   ├── RemoveRequestMutator    ... リクエスト削除
    │   ├── DuplicateRequestMutator ... リクエスト複製
    │   └── SwapRequestsMutator     ... 順序交換
    │
    ├── 操作変更
    │   ├── DifferentPathMutator    ... パス変更
    │   └── DifferentMethodMutator  ... HTTPメソッド変更
    │
    └── 参照操作
        ├── EstablishLinkMutator    ... 参照を確立
        └── BreakLinkMutator        ... 参照を破棄
```

**関連ファイル:**
- `src/openapi_mutator/mod.rs` - Mutator統合
- `src/openapi_mutator/*.rs` - 各Mutator実装

### 4.2 変異の適用フロー

```
fuzz_one() 呼び出し
    │
    ▼
HavocScheduledMutator が31個から1つをランダム選択
    │
    ▼
OpenApiMutator::mutate()
    │
    ├── Contents variant (23/31 ≈ 74%)
    │   │
    │   ├── 参照でないパラメータを収集
    │   ├── ランダムに1つ選択
    │   └── 型に応じて変異
    │       ├── Object → 子要素を選んで再帰
    │       ├── Array  → 要素を選んで再帰（空なら追加）
    │       ├── String → バイト列として変異 → UTF-8再構築
    │       ├── Number → 2%で特殊値、他は0〜2倍範囲
    │       ├── Bool   → 反転
    │       └── Bytes  → LibAFL mutator直接適用
    │
    └── Series variant (8/31 ≈ 26%)
        │
        └── 各mutatorのmutate()を呼び出し
```

### 4.3 Series Mutatorの詳細

| Mutator | 処理内容 | 参照への影響 |
|---------|---------|-------------|
| AddRequest | APIスペックからランダムなリクエストを末尾に追加 | なし |
| RemoveRequest | ランダムなリクエストを削除 | 削除対象への参照を破棄、以降のインデックスを調整 |
| DuplicateRequest | リクエストを複製して直後に挿入 | 以降のインデックスを+1 |
| SwapRequests | 2つのリクエストを交換 | インデックスを交換、前方参照を破棄 |
| DifferentPath | パスとメソッドを別の操作に変更 | パラメータを新スキーマに修正 |
| DifferentMethod | HTTPメソッドを変更（3戦略） | FollowSpec時はパラメータ修正 |
| EstablishLink | 名前一致で参照を確立 | 具体値をOReferenceに変換 |
| BreakLink | 参照をランダムバイトで置換 | 参照を破棄 |

### 4.4 参照の整合性維持

```
変異後の参照修正:

RemoveRequest(index=2):
  - index > 2 への参照: index -= 1
  - index == 2 への参照: 破棄（ランダムバイト）

DuplicateRequest(index=2):
  - index > 2 への参照: index += 1

SwapRequests(index1=1, index2=3):
  - index == 1 への参照: index = 3
  - index == 3 への参照: index = 1
  - 前方参照（refers_to >= appears_in）: 破棄
```

---

## 5. Phase 3: リクエスト実行

### 5.1 参照解決

```rust
// 実行時に参照を実際の値に解決
resolve_parameter_references(&parameter_feedback)

OReference { request_index: 0, access: "id" }
  → parameter_feedback.get(0, "id")
  → "store-xyz-123"
```

### 5.2 HTTPリクエスト構築

```
OpenApiRequest
    │
    ├── サーバURL取得: api.servers[0].url
    │
    ├── パスパラメータ: URL内の{name}を置換
    │   "/stores/{store_id}" → "/stores/store-xyz-123"
    │
    ├── クエリパラメータ: ?key=value形式で追加
    │
    ├── ヘッダパラメータ: HTTPヘッダに追加
    │
    ├── Cookieパラメータ: Cookieストアに追加
    │
    └── ボディ: JSON/Form/TextPlainとして送信
```

**関連ファイル:**
- `src/executor.rs` - リクエスト実行
- `src/openapi/build_request.rs` - リクエスト構築

### 5.3 実行例

```http
# 1番目のリクエスト
POST http://localhost:8080/stores HTTP/1.1
Content-Type: application/json
Accept: application/json

{"name": "My Store"}

# レスポンス
{"id": "store-xyz-123", "name": "My Store"}

# 2番目のリクエスト（参照解決後）
POST http://localhost:8080/stores/store-xyz-123/items HTTP/1.1
Content-Type: application/json
Accept: application/json

{"item_name": "A"}
```

### 5.4 フィードバック

```
レスポンス受信
    │
    ├── ステータスコード検証
    │   └── 5xx → ExitKind::Crash
    │
    ├── レスポンススキーマ検証
    │   └── 不一致 → ExitKind::Crash (設定による)
    │
    ├── パラメータフィードバック収集
    │   └── レスポンスボディから値を抽出 → 次のリクエストで使用
    │
    └── カバレッジ収集
        └── 新しいカバレッジ → コーパスに追加
```

---

## 6. データ構造

### 6.1 入力表現

```rust
// リクエスト列
pub struct OpenApiInput(pub Vec<OpenApiRequest>);

// 個別リクエスト
pub struct OpenApiRequest {
    pub method: Method,
    pub path: String,
    pub parameters: BTreeMap<(String, ParameterKind), ParameterContents>,
    pub body: Body,
}

// パラメータ値
pub enum ParameterContents {
    Object(BTreeMap<String, ParameterContents>),  // JSONオブジェクト
    Array(Vec<ParameterContents>),                 // JSON配列
    LeafValue(SimpleValue),                        // プリミティブ値
    Bytes(Vec<u8>),                                // 生バイト列
    OReference(OReference),                        // レスポンス参照
    IReference(IReference),                        // リクエスト参照
}

// 参照
pub struct OReference {
    pub request_index: usize,
    pub parameter_access: ParameterAccess,
}
```

### 6.2 YAML表現

```yaml
requests:
  - method: POST
    path: /stores
    body:
      ApplicationJson:
        object:
          name:
            leaf_value:
              String: "My Store"
  - method: GET
    path: /stores/{store_id}
    parameters:
      ? - store_id
        - Path
      : reference:
          response: 0
          parameter_access: id
```

---

## 7. 設計上の特徴

| 特徴 | 説明 |
|------|------|
| **スペック駆動** | OpenAPIから全情報を抽出、対象固有の設定不要 |
| **状態認識** | リクエスト間の依存関係をグラフ化、自動リンク |
| **2層変異** | パラメータ値（byte）とリクエスト列（構造）の両方を変異 |
| **参照整合性** | 変異後も参照の一貫性を自動維持 |
| **カバレッジ誘導** | LibAFLのフィードバック機構を活用 |

---

## 8. 制限事項

| 制限 | 理由 |
|------|------|
| OpenAPIスペック必須 | パラメータ型・エンドポイント情報の抽出元 |
| 英語命名規則依存 | Porter Stemmerは英語専用 |
| 名前ベースのリンク | セマンティクス理解ではなく表層的なマッチング |
| CRUD順の強制 | 依存グラフ構築時にPOST→GET→...の順序を仮定 |
| JSON/Form中心 | バイナリボディ（audio等）は限定的サポート |

---

## 9. ファイル構成

```
src/
├── fuzzer.rs                      # Fuzzingループ
├── executor.rs                    # リクエスト実行
├── state.rs                       # Fuzzer状態管理
│
├── initial_corpus/
│   ├── mod.rs                     # Corpus初期化
│   └── dependency_graph/
│       ├── mod.rs                 # 依存グラフ構築
│       ├── normalize.rs           # パラメータ正規化
│       └── toposort.rs            # トポロジカルソート
│
├── openapi_mutator/
│   ├── mod.rs                     # Mutator統合 (31個)
│   ├── add_request.rs             # AddRequestMutator
│   ├── remove_request.rs          # RemoveRequestMutator
│   ├── duplicate_request.rs       # DuplicateRequestMutator
│   ├── swap_requests.rs           # SwapRequestsMutator
│   ├── different_path.rs          # DifferentPathMutator
│   ├── different_method.rs        # DifferentMethodMutator
│   ├── establish_link.rs          # EstablishLinkMutator
│   ├── break_link.rs              # BreakLinkMutator
│   └── string_interesting.rs      # StringInterestingMutator
│
├── openapi/
│   ├── examples.rs                # パラメータ値生成
│   └── build_request.rs           # HTTPリクエスト構築
│
└── input/
    ├── mod.rs                     # OpenApiInput定義
    └── parameter.rs               # ParameterContents定義
```

---

## 10. 参考文献

- 論文: "WuppieFuzz: Coverage-Guided, Stateful REST API Fuzzing" (arXiv:2512.15554v1)
- LibAFL: https://github.com/AFLplusplus/LibAFL
- Porter Stemmer: https://tartarus.org/martin/PorterStemmer/
