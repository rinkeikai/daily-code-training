# 言語別ガイド

各言語エントリは以下の構成で統一する: 対象/対象外/判断に迷う例/実行コマンド/コメント記法。

新しい言語を追加する際も、この構成に揃えること(SKILL.mdの「新しい言語への対応」参照)。

---

## JavaScript / TypeScript

**対象拡張子**: `.js`, `.mjs`, `.cjs`, `.ts`, `.tsx`(ただしJSXの記法自体は対象外、中のロジックのみ対象)

**対象にするもの(素のJS/TS)**:
- 非同期処理(Promise, async/await, 並列/順次制御, Promise.all/allSettled/race)
- クロージャ、スコープ(var/let/constの違いを含む)
- 配列/オブジェクト操作(map, filter, reduce, 分割代入, スプレッド構文)
- イベント処理の登録/解除パターン(addEventListener/removeEventListenerの素の使い方、EventTarget)
- 条件分岐・状態遷移ロジックそのもの(if/switch/三項演算子などの構造そのもの)
- TypeScriptの基礎的な型システム(ユニオン型、ジェネリクス、型ガード)

**対象外にするもの**:
- サードパーティライブラリ・フレームワーク固有のAPI呼び出し(例: React, Next.js, LiveKit, Supabase等のメソッド)
- 特定ライブラリの設定オブジェクトの形式
- JSX記法自体(ただし中のイベントハンドラのロジックは対象になりうる)

**判断に迷う例**:
- OK: `await Promise.all(tasks.map(t => process(t)))` → Promise.allと配列操作の組み合わせなので対象
- NG: `room.on('participantConnected', handler)` → ライブラリ固有のイベント名なので対象外。ただし「イベントリスナー登録という構造自体」を抽象化し、`EventTarget`やカスタムイベントの練習問題に変換するのはOK

**実行コマンド**: `node training/YYYY-MM-DD-problem-N.js`(TypeScriptの場合は `npx tsx training/YYYY-MM-DD-problem-N.ts` 等、環境に応じて調整)

**コメント記法**: `//`

---

## Python

**対象拡張子**: `.py`

**対象にするもの**:
- 非同期処理(asyncio, async/await, gatherによる並列/順次制御)
- 内包表記(リスト/辞書/セット内包表記)、ジェネレータ
- デコレータ、クロージャ、スコープ(globalとnonlocalの違い)
- コレクション操作(map/filter/functools.reduce, 標準ライブラリの範囲)
- 例外処理の構造(try/except/finally, カスタム例外)
- 基礎的な型ヒント

**対象外にするもの**:
- サードパーティライブラリ(Django, FastAPI, pandas, requests等)のAPI呼び出し
- ORM固有のクエリ記法
- フレームワーク固有のデコレータ(`@app.route`等)

**判断に迷う例**:
- OK: `results = [x for x in items if x.valid]` → 内包表記なので対象
- NG: `response = requests.get(url).json()` → サードパーティAPIなので対象外。ただし「複数リクエストを順次/並列で処理する」という構造自体は`asyncio`を使った汎用問題に変換可能

**実行コマンド**: `python training/YYYY-MM-DD-problem-N.py`

**コメント記法**: `#`

---

## (新規言語を追加する場合はここに追記)
