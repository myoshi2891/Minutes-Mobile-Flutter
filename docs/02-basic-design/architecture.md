# MinutesMobile Flutter 版 基本設計書 ── 構成

| 項目 | 内容 |
| --- | --- |
| 版 | 1.0（初版） |
| 作成日 | 2026-12-30（技術情報の確認日も同じ） |
| 満たす要件 ID | FR-REC-01・03・04・06・07・09・10、FR-SAV-02、FR-FIN-01・03、FR-RCV-01、FR-STT-02・03、FR-TRV-03、NFR-PRF-01・05、NFR-PWR-02、NFR-UX-03・04、NFR-MNT-01〜03・06・07、INV-01〜10、SEC-NET-01・05・06、SEC-DAT-07、SEC-LOG-01〜05、SEC-PLT-04・05、SEC-INP-01・03。後の段階の接続点と扱い: FR-RCV-03、FR-STT-10・11、FR-SUM-01、FR-NOT-05、FR-MTG-04、FR-SET-04、SEC-SUP-06 |
| 関係する制約 | CON-01・03〜06・08・10 |
| 解決する未解決事項 | OQ-17。OQ-02・20 は骨格をここで決め、詳細は [storage.md](storage.md)・[recording.md](recording.md) に置く |
| 参照元 | iOS 版・Android 版の `docs/02-basic-design/architecture.md`、P1 §4・§8、P2 §25 |
| 関連文書 | [recording.md](recording.md)・[storage.md](storage.md)・[transcription.md](transcription.md)・[ui.md](ui.md)・[export.md](export.md)・[dev-environment.md](dev-environment.md) |

本書は、ほかの設計書が前提にする構成・分担・名前を定める。境界の API・ファイル・状態の名前は、ここで決めたものを全文書で使う。型とメソッドの細かな形は詳細設計で確定する。

---

## 1. 設計の前提として確認した事実

満たす要件: CON-01・04・08・10

要件定義書 §11 に加えて、次を公式の資料とソースで確かめた。

| 事項 | 確認の結果 | 出典 |
| --- | --- | --- |
| Dart とメインスレッド | iOS と Android では、Flutter のルート isolate が OS のメインスレッドで動く。両者を分ける設定が残っているのは macOS だけである | S1 |
| 画面のない Flutter エンジン（iOS） | `FlutterEngine` は、画面（`FlutterViewController`）がなくても、`destroyContext` を呼ぶかプロセスが終わるまで動き続ける（既定） | S2 |
| 画面のない Flutter エンジン（Android） | アプリが用意したエンジンは、Activity が破棄されても残り、Dart のコードも動き続ける。`FlutterActivity.provideFlutterEngine()` で渡す | S3・S4 |
| 境界の知らせの流し方 | Pigeon 31.0.0 で `@EventChannelApi` が廃止され、`@HostApi` のメソッドが `Stream<T>` を返す形に変わった。`Stream<T>` のメソッドには `@TaskQueue` を指定できない | S5・S6 |
| Dart の同期書き込み | `RandomAccessFile.flush()` は iOS でも `fsync()` を呼ぶだけで、媒体まで書き出す `F_FULLFSYNC` を使わない。ディレクトリは開けない（`EISDIR`）ので、ディレクトリの同期もできない | S7 |
| Material の部品 | Flutter 3.50 で、SDK の中の `package:flutter/material.dart` は非推奨になった。後継は `material_ui` パッケージである | S8 |

**この確認から導いた設計上の制約:**

- Dart 側の重い処理は、画面だけでなく、メインスレッドで動くネイティブの処理（サービスの開始・画面の切り替えの受け取りなど）も止める。重い処理はルート isolate の外で行う（BD-ARC-11）。
- 永続するファイルの書き込みを Dart 側に置くと、電源断の後に「新しいファイルだけが残る」「古い名前に戻る」ことを防げない。書き込みはネイティブ側に置く（BD-ARC-03）。

---

## 2. 設計決定

満たす要件: FR-REC-10、NFR-PRF-05、NFR-MNT-02・03・06・07、INV-10、SEC-NET-01、SEC-LOG-01 ／ 解決: OQ-17

| ID | 決定 | 理由 | 退けた代替案 |
| --- | --- | --- | --- |
| BD-ARC-01 | 録音はネイティブ側だけで完結させる。Dart 側は開始・停止・再開を頼み、状態を受け取るだけにする。録音の続行・区切り・保存・停止の判断に、Dart 側の応答を使わない | 画面の破棄・Dart の例外・メインスレッドの混雑で録音を止めない（FR-REC-10） | 録音のプラグインから音声を Dart 側へ流す（画面の負荷と録音が互いに影響する） |
| BD-ARC-02 | Flutter エンジンはプロセスに 1 つだけ作り、画面ではなくアプリが持つ。最初に画面が要るときに作り、プロセスの終わりまで残す | 画面が破棄されても、確定や文字起こしのジョブが続く | 画面ごとに作る（Flutter の既定。Android では画面の破棄とともに Dart が止まる）。背面用に 2 つ目を作る（DB の書き手が 2 つになる） |
| BD-ARC-03 | 会議のファイルを作る・置き換える・消すのは、OS ごとに 1 つのネイティブの型（**保存ルートの型**）だけとする。DB を開くのは Dart 側だけとする（UD-18） | Dart の標準の機能では、電源断に耐える書き込みができない（§1）。バックアップの除外と保護クラスの付け忘れを防ぐ。DB を開く SQLite が 1 つになる | Dart 側からも直接書く。ネイティブ側も DB を開く（別々の SQLite で同じ DB を開くと壊れうる） |
| BD-ARC-04 | 1 つのファイルの内容を決める側を 1 つにする。録音の事実は `meeting.json`（ネイティブ側）、処理の結果と後から変えた属性は `processing.json`（Dart 側）に置く。`processing.json` の更新は、会議ごとに、読み取りから置き換えの完了までを 1 つずつ行う（§5） | 録音中のタイトルの変更や、停止の直後の確定と保存の再試行が重なっても、読んで書き戻す間の上書きが起きない | 1 つの `meeting.json` を両側が書き換える |
| BD-ARC-05 | 原本はファイルとし、DB は作り直せる索引とジョブの表にする。会議の状態は `processing.json` の置き換えで確定し、DB はその写しを持つ。D1・D2 は DB に入れない | DB が壊れてもファイルから戻せる（INV-10）。「どちらが正しいか」を迷う場面がなくなる | DB を先に書き、ファイルを後から合わせる（両版。DB を作り直すと、どこまで進んでいたかを決められない場合が残る） |
| BD-ARC-06 | 判断は純粋な関数にする。現在の状態と出来事から、次の状態と副作用の指示を返す | すべての遷移を表の形で試験できる（TST-GEN-06） | 処理の中で状態を直接書き換える |
| BD-ARC-07 | 両 OS で同じに書けるもの（確定の判定・復旧の照合・ジョブ・統合・版・書き出し・DB）は Dart に 1 回だけ書く。録音の中核は Swift と Kotlin で 2 つ書き、共通の試験データで一致を確かめる（UD-19） | 食い違いが起きうる範囲を録音の中核に絞る（NFR-MNT-07） | 確定と復旧も OS ごとに書く |
| BD-ARC-08 | ネイティブ境界は、Pigeon の 1 つの定義から 3 つの言語のコードを生成する。命令は `@HostApi`、知らせは `Stream<T>` で表す。録音の音声は通さない | 名前と型の食い違いをコンパイル時に検出できる（NFR-MNT-06） | 手書きの Platform Channel。C・Kotlin・Swift の API を直接呼ぶ生成ツール（プレビューの機能や、OS の型への依存が Dart 側に広がる） |
| BD-ARC-09 | 境界の知らせは「状態の写し」と「お知らせ」に分ける。状態の写しは最新の 1 件だけに意味があり、間引いてよい。お知らせは通し番号を持ち、Dart 側が表示し終えたと返すまで残す | つなぎ直したときに、今の状態と、見逃した出来事の両方を取り戻せる（FR-REC-10 の 2・3） | 出来事だけを流し、Dart 側で状態を組み立てる（1 つ失うと状態がずれる） |
| BD-ARC-10 | 境界の実装は、プラグインにせずアプリ本体（iOS の `Runner`、Android の `:app`）に置く | このアプリ専用で、ほかに配らない。エンジンをアプリが持つので、作った時点で 1 か所で登録できる | 自作のプラグインにする（パッケージとマニフェストの統合の層が増える） |
| BD-ARC-11 | ルート isolate では、画面の更新と短い判断だけを行う。DB は専用の isolate、統合・書き出し・大きな JSON の読み込みは作業用の isolate で行う | ルート isolate は OS のメインスレッドで動く（§1） | すべてをルート isolate で行う |
| BD-ARC-12 | 録音中は文字起こしをしない。録音の開始は、ネイティブ側の中で文字起こしの中止を指示し、中止の完了を待たない | 録音を最優先にする（NFR-PWR-02、INV-01）。Dart 側が止まっていても成り立つ | Dart 側が中止してから録音を始める |
| BD-ARC-13 | 通信の API を Dart・Swift・Kotlin のどこでも使わない。Android では通信に関わる権限を宣言しない | SEC-NET-01。通信の型がなければ、誤って送ることもない | 通信の層を作り、設定で止める |
| BD-ARC-14 | ログは、型付きの出来事だけを受け取る 1 つの型に通す。Dart 側の出来事も、境界を通して同じ型へ渡す | 文字列を渡せなければ、D1〜D3 を書けない（SEC-LOG-01・02） | 各所で `print` などを使う |
| BD-ARC-15 | 画面の状態は、Flutter の標準の機能（`ChangeNotifier`・`ValueListenable`・`InheritedWidget`）だけで持つ（UD-20） | 画面は約 10 個で、録音の状態は境界から届く。依存を増やさずに足りる | Riverpod、Bloc |
| BD-ARC-16 | アプリに直接組み込むパッケージは `sqlite3`・`crypto`・`material_ui`・`intl` に絞る。部品はコンストラクターで渡し、依存を注入する仕組みのライブラリは使わない | NFR-MNT-03。組み立ての場所が 1 つなら、差し替えの漏れが見つけやすい | 機能ごとにプラグインを足す（権限・再生・共有・保存先の取得など） |
| BD-ARC-17 | 録音は、画面と同じプロセスで動かす | iOS ではプロセスを分けられない。両 OS で同じ構成にする | Android だけ録音を別のプロセスに分ける（Flutter の不具合でプロセスが落ちても録音が残るが、ファイルと状態の受け渡しがもう 1 層増える） |

---

## 3. 全体構成

満たす要件: FR-REC-10、NFR-MNT-02、CON-04

```mermaid
flowchart TB
    subgraph DART["Dart 側（1 つの Flutter エンジン）"]
        UI["画面と表示の状態"]
        SVC["確定・復旧・ジョブ・統合・書き出し"]
        DBI["DB の isolate"]
        UI --> SVC
        SVC --> DBI
    end
    subgraph BND["ネイティブ境界（Pigeon の 1 つの定義）"]
        CMD["命令（HostApi）"]
        MSG["知らせ（Stream）"]
    end
    subgraph NAT["ネイティブ側（iOS は Swift、Android は Kotlin）"]
        SES["録音のセッション<br/>状態遷移・空白区間・停止"]
        CORE["録音の中核<br/>変換・Chunk・WAV・ハッシュ・VAD"]
        FILES["保存ルートの型<br/>原子的な書き込み・救済・削除"]
        RCG["認識の呼び出し"]
        ADP["通知・再生・共有・権限・コピー"]
        SES --> CORE
        CORE --> FILES
    end
    subgraph DISK["アプリ専用のストレージ"]
        MF[("会議のファイル")]
        DB[("DB")]
    end
    SVC --> CMD
    CMD --> SES
    CMD --> FILES
    CMD --> RCG
    CMD --> ADP
    SES --> MSG
    RCG --> MSG
    MSG --> SVC
    FILES --> MF
    RCG -->|"読むだけ"| MF
    SVC -->|"読むだけ"| MF
    DBI --> DB
```

- 矢印は呼び出しか書き込みの向きを示す。録音のセッションから Dart 側への矢印は知らせだけで、録音はその受け取りを待たない。
- Dart 側は、会議のファイルを読んでよい。書くときは、内容（バイト列）を渡して保存ルートの型に頼む。

---

## 4. 構成要素とリポジトリの配置

満たす要件: NFR-MNT-02・06・07、CON-04

### 4.1 構成要素の責任

満たす要件: NFR-MNT-02

| 側 | 構成要素 | 責任 | 持たない責任 |
| --- | --- | --- | --- |
| Dart | 画面と表示の状態（`lib/features/`） | 表示、利用者の操作の受け取り | 状態遷移の判断、時間の計測 |
| Dart | 中核（`packages/minutes_core/`） | 時間軸の計算、確定の判定、復旧の照合、ジョブ、統合、版、書き出しの形式、DB | OS の API の呼び出し、Flutter への依存 |
| Dart | 組み立て（`lib/app/`） | 部品を作って渡す。境界の生成コードを、中核が定める抽象の型に合わせる | — |
| ネイティブ | 録音の中核（iOS の `MinutesKit`、Android の `:recording-core`） | 録音のセッションの状態遷移、変換、Chunk の分割、WAV、SHA-256、VAD、空白区間と欠落区間の記録、原子的な書き込みの手順、書きかけの救済 | OS の画面・通知・音声の API |
| ネイティブ | つなぎ（iOS の `Runner`、Android の `:app`） | 音声入力、割り込みと経路の通知、音声認識、サービス・背面のタスク、通知、再生、共有、権限、コピー、境界の実装 | 会議の状態の判断、DB |

### 4.2 リポジトリの配置

満たす要件: NFR-MNT-06・07

```text
lib/                       # 画面・組み立て（Flutter）
  app/                     #   組み立て、境界の生成コードと抽象の型のつなぎ
  features/                #   画面ごとの部品と表示の状態
  l10n/                    #   文言（ARB）
packages/minutes_core/     # Flutter に依存しない Dart。開発機の上だけで試験できる
pigeons/native_api.dart    # ネイティブ境界の定義（この 1 ファイルだけ）
ios/
  MinutesKit/              # 録音の中核（ローカルの Swift Package）
  Runner/                  # OS の API とのつなぎ、境界の実装
  RecordingWidget/         # ロック画面の表示（Live Activity）
android/
  recording-core/          # 録音の中核（Android に依存しない Kotlin のモジュール）
  app/                     # OS の API とのつなぎ、境界の実装
test/                      # 画面の部品の試験
integration_test/          # 端末上の試験
test_vectors/              # 両 OS と Dart で使う共通の試験データ（TST-GEN-09）
third_party/sqlite/        # SQLite のソース（版と SHA-256 を固定する。storage.md §7）
tools/                     # 導入・検査・生成のスクリプト、道具の版の台帳
  checks/                  #   独自の規則の検査（dev-environment.md §6）
.githooks/                 # コミットとプッシュの前の検査（dev-environment.md §7.2）
docs/                      # 設計文書
```

- `MinutesKit` と `:recording-core` は OS の音声の API に依存させない。開発機の上で、秒の単位で試験を終えられるようにする。
- `test_vectors/` の試験データは合成した音声と出来事の列だけで作る。実際の録音は置かない（SEC-SUP-05）。

---

## 5. データの書き手の分担

満たす要件: FR-REC-10、FR-SAV-02、FR-FIN-03、INV-04・10、SEC-DAT-07 ／ 決定: BD-ARC-03〜05

| 置き場所 | 内容 | 内容を決める側 | 書く側 | 位置づけ |
| --- | --- | --- | --- | --- |
| `mic/{連番 6 桁}.wav` と `.sha256.json` | 完成した Chunk と、保存したときのハッシュの記録 | ネイティブ | 保存ルートの型 | 原本 |
| `mic/{連番 6 桁}.wav.part` と `.part.json` | 書きかけの Chunk と、その開始サンプル | ネイティブ | 保存ルートの型 | 録音中だけ |
| `unsaved/{連番 6 桁}.json` | 未保存の記録（FR-FIN-01） | ネイティブ | 保存ルートの型 | 保存に成功したら消す |
| `meeting.json` | 録音の事実: 同意の日時、開始日時、開始時のタイトル、空白区間、欠落区間、入力経路の履歴、停止の理由と時刻 | ネイティブ | 保存ルートの型 | 原本 |
| `processing.json` | 会議の状態と遷移の時刻、変更後のタイトル、確定方式、`lossRecord`、現在の実行番号と版 | Dart | 保存ルートの型 | 会議の状態の正 |
| `stt/`・`transcript/` | Chunk ごとの認識の結果、版ごとの確定文字起こし | Dart | 保存ルートの型 | 録音から作り直せる |
| `db/minutes.sqlite` | 会議・Chunk・版の索引、ジョブの表、文字起こしの計測値 | Dart | DB の isolate | 索引は作り直せる。ジョブの表は INV-04 の正 |
| `tmp/export/` | 書き出し用の一時ファイル | Dart | Dart（書き出しの間だけ） | 残さない |
| `metrics.json` | 録音の計測値（D5） | ネイティブ | 保存ルートの型 | 失っても、録音と確定に影響しない |
| `settings.json` | 設定値（D4） | Dart | 保存ルートの型 | 機微な値を入れない（SEC-DAT-07） |

- 会議のディレクトリの中の配置と、各ファイルの項目は [storage.md](storage.md) §2・§3 で定める。
- **`processing.json` の更新は、会議ごとに直列にする。** タイトルの変更・状態の遷移・例外確定・文字起こしの実行と版の更新は、すべて Dart 側の 1 つの型を通す。1 回の更新は「今のファイルを読む → 変える項目だけを差し替える → ネイティブ側の置き換えの完了を受け取る」までとし、DB の印と写し（[storage.md](storage.md) §3.5）も含めて、終わるまで次の更新の読み取りを始めない。ネイティブ側では `writeDocument` と `finalizeWithLoss` を別の文脈で書くので（§8）、互いに上書きしないことは、この直列で守る。例外確定の承認を待つ間は直列を占めず、承認の後に読み直すので、その間のタイトルの変更も残る。
- `tmp/export/` だけは Dart 側が直接書く。失われても作り直せるので、電源断への備えが要らないためである。ディレクトリはネイティブ側が作り、バックアップの除外と保護クラスを付けてから渡す。
- 録音中の会議で、ネイティブ側が書いたファイルのうち Dart 側が読むのは、`meeting.json` と、保存が済んだ Chunk に限る。

---

## 6. Flutter エンジンの寿命と、つなぎ直し

満たす要件: FR-REC-09・10、FR-RCV-01、NFR-UX-03 ／ 決定: BD-ARC-01・02・09

### 6.1 エンジンの持ち主

満たす要件: FR-REC-10

| OS | 持ち主 | 画面とのつなぎ方 |
| --- | --- | --- |
| iOS | `AppDelegate` が持つ組み立ての型 | `SceneDelegate`（`FlutterSceneDelegate` の派生）が、`FlutterViewController(engine:nibName:bundle:)` を作って画面に置く。ひな形の storyboard が暗黙に作るエンジンは使わない |
| Android | `Application` の派生が持つ組み立ての型 | `MainActivity`（`FlutterActivity` の派生）が、`provideFlutterEngine()` で渡す |

- エンジンは最初の画面が要るときに作る。境界の API は、エンジンを作った時点で 1 回だけ登録する。
- OS が画面（Activity・シーン）を破棄しても、エンジンは残る。作り直した画面は、同じエンジンにつなぐ。

### 6.2 起きることと、録音・Dart 側への影響

満たす要件: FR-REC-09・10、FR-RCV-01

| 起きること | 録音 | Dart 側 | 戻し方 |
| --- | --- | --- | --- |
| 画面だけが破棄された | 続く | 続く | 作り直した画面を同じエンジンにつなぐ。表示の状態は、残っている値で直ちに描き、状態の写しで更新する |
| Dart 側で受け止められなかった例外が出た | 続く | その処理だけが止まる | 例外の種類だけを記録し（SEC-LOG-03）、画面を描き直す |
| エンジンが破棄されて作り直された（試験、開発中の再起動） | 続く | 最初から始まる | §6.3 の手順でつなぎ直す |
| プロセスが終わった | 止まる | 止まる | 次の起動で復旧する（[storage.md](storage.md) §8） |

### 6.3 つなぎ直しの手順

満たす要件: FR-REC-10、FR-RCV-01

```mermaid
sequenceDiagram
    participant V as 画面
    participant D as Dart 側
    participant N as ネイティブ側（録音のセッション）
    Note over N: 録音は、この間も続いている
    V->>D: 起動、または前面への復帰
    D->>N: connect（表示し終えた最後のお知らせの番号。なければ「なし」）
    N-->>D: 状態の写し（会議・状態・経過時間・Chunk 数・未保存の件数・停止の記録待ちの会議・前の接続の書き込みが残る会議）
    N-->>D: 番号より後のお知らせ（中断・停止・保存の失敗など）
    D->>D: 録音中の会議を復旧の対象から外し、停止中か停止の記録待ちの会議を stop_requested とする
    D->>V: 実際の状態で表示し直す
    D->>N: acknowledgeNotice（表示し終えた番号）
    loop 録音中
        N-->>D: 状態の写し（間引く。状態の変化は直ちに）
    end
```

- 接続は 1 つだけを有効にする。新しい `connect` が来たら、ネイティブ側は前の接続への送信をやめる。
- **`connect` は、どの書き込みの終わりも待たない。** ネイティブ側は、メモリにある値だけで状態の写しとお知らせを作り、直ちに返す。前の接続から頼まれた書き込みが止まったままでも、作り直した画面は録音の状態を表示でき（TST-INT-11 の②）、停止もできる。待たないので、待つ上限は設けない。
- 前の接続から頼まれた文書の書き込み（`finalizeWithLoss` を含む）が終わっていない会議は、その ID を状態の写しに入れる。Dart 側は、その会議のファイルを読んで更新する処理（確定・ジョブの回収・タイトルの変更など）だけを、ID が写しから消えるまで待たせ、画面には保存を待っていることを示す。前の書き込みが、後から新しい内容を上書きしないようにするためである。書き込みが終わったら（失敗を含む）、ネイティブ側は ID を除いた写しを直ちに送る。
- `connect` と `acknowledgeNotice` の番号は、どちらも「その番号までのお知らせを、すべて表示し終えた」ことを表す（表示の要らないものは、処理し終えたこと）。受け取っただけの番号は送らない。
- ネイティブ側がお知らせを手放すのは、`acknowledgeNotice` を受けたときだけとし、その番号までを手放す。送っただけ、`connect` を受けただけでは手放さない。
- 同じエンジンでつなぎ直したときは、受け取ったがまだ表示していないお知らせも、もう一度届く。Dart 側は番号で重複を除き、1 回だけ表示する。
- エンジンを作り直した後は、Dart 側に番号が残っていないので「なし」を送り、手放していないお知らせをすべて受け取り直す。表示してから返すまでの間に破棄されたお知らせは、もう一度表示しうる。失うより、重ねて示すほうを選ぶ。
- お知らせはネイティブ側のメモリに残す。プロセスが終わった場合は、`meeting.json` に残る事実（空白区間・停止の理由）から、起動時の復旧が利用者に知らせる。
- 停止の記録待ちの会議は、つなぎ直した後も `stop_requested` として扱う（§9）。停止のお知らせを返し終えた後にエンジンを作り直すと、お知らせはもう届かないので、状態の写しで知る。
- 録音中にエンジンを作り直したときも、録音中の会議を除く、ほかの会議の確定とジョブの回収は行う（[storage.md](storage.md) §8.2）。
- 停止は、作り直した画面からも `stop` で頼める。命令は会議 ID を持ち、録音中の会議と違えば何もしない。

---

## 7. ネイティブ境界

満たす要件: NFR-MNT-06、NFR-PRF-05、SEC-LOG-04、TST-GEN-04・05 ／ 決定: BD-ARC-08〜10

### 7.1 API の一覧

満たす要件: NFR-MNT-06

すべて `pigeons/native_api.dart` に定義する。

| API | 主な命令 | 知らせ | 使う設計書 |
| --- | --- | --- | --- |
| `RecorderHostApi` | `connect`・`start`・`stop`・`resume`・`acknowledgeNotice` | `recorderMessages()`: 状態の写しとお知らせ | [recording.md](recording.md) |
| `MeetingFilesHostApi` | `prepareStorage`・`writeDocument`・`inspectMeeting`・`verifyChunks`・`retryHeldChunks`・`finalizeWithLoss`・`setProtection`・`deleteMeeting`・`completeDeletion`・`quarantineDatabase`・`storageStatus` | — | [storage.md](storage.md) |
| `RecognizerHostApi` | `availability`・`probeFileInput`・`installAssets`・`recognizeChunk`・`cancelRecognition` | `recognizerMessages()`: 可否の変化、モデルの取得の進み具合 | [transcription.md](transcription.md) |
| `BackgroundWorkHostApi` | `beginWork`・`reportProgress`・`endWork` | `backgroundMessages()`: 打ち切り | [transcription.md](transcription.md) |
| `PlaybackHostApi` | `play`・`pause`・`stopPlayback` | `playbackMessages()`: 再生の位置と終わり | [ui.md](ui.md) |
| `ExportHostApi` | `prepareExportDirectory`・`deliver`・`deliverHeldChunks`・`discardExport` | — | [export.md](export.md) |
| `DeviceHostApi` | `deviceStatus`・`requestPermission`・`openSystemSettings` | `deviceMessages()`: 温度・省電力・権限・前面と背面の変化 | [transcription.md](transcription.md)・[ui.md](ui.md) |
| `ScreenHostApi` | `copySensitive`・`keyboardInfo` | — | [ui.md](ui.md) |
| `LogHostApi` | `writeLog` | — | §12 |

### 7.2 境界の規則

満たす要件: NFR-PRF-05、SEC-LOG-04、SEC-INP-03、TST-GEN-05

1. **音声を通さない。** 通してよいのは、状態・入力レベル・Chunk のメタデータ、文字起こしの本文（D2）、Dart 側が作る文書のバイト列とする。録音の音声は、録音中かどうかによらず通さない。
2. **間引く。** 録音中の状態の写しは 200 ms に 1 回までとする。画面が前面にない間は、定期の送信と入力レベルをやめ、状態の変化だけを送る。録音のセッションの状態の変化とお知らせは、間引かずに直ちに送る。
3. **遅れた応答を捨てる。** 時間のかかる命令（認識・書き出し・確定の検査）は要求 ID を持つ。返ってきた要求 ID が、待っているものと違えば捨てる（TST-GEN-05）。
4. **失敗は型付きの値で返す。** 分類・会議 ID・連番だけを持つ値にする。`PlatformException` の文言と詳細には、OS のエラー文がそのまま入りうる（パスを含む場合がある）ので、画面にもログにも使わない。
5. **ファイルの処理をメインスレッドで行わない。** ファイルを扱う命令には、背面の Task Queue を指定する。
6. **受け取った値を検証する。** 会議 ID は UUID の形式、連番と実行番号は範囲を、両側の入口で確かめる。パスは受け渡さず、受け取った側が組み立てる。例外は、`prepareStorage` が返す保存ルートと DB の場所、書き出し用のディレクトリの場所だけとする。
7. **定義と生成したコードをそろえる。** 生成したコードもコミットし、生成し直して差分がないことを検査する（TST-CI-09）。

---

## 8. 実行の文脈

満たす要件: NFR-PRF-01・05、NFR-PWR-02、NFR-MNT-01、FR-FIN-01、TST-GEN-01・05 ／ 決定: BD-ARC-11・12

「直列」は、1 つの処理が最後まで終わってから、次の処理を始めることを指す。iOS では actor、Android では並列度を 1 にしたディスパッチャーの上に作る。ただし、どちらも、処理が途中で中断すると（`await`、`suspend` の関数の呼び出し）、その間に別の処理を始める。それだけでは直列にならないので、次の形で書く。

- **存在の確認からファイルの公開まで**（確認・書き込み・同期・rename・ディレクトリの同期）は、途中で中断しない 1 つの同期の処理とする。二重の保存の規則（[storage.md](storage.md) §4）は、確認と公開の間に別の保存が入らないことを前提にする。
- 途中の中断を避けられない処理（ほかの文脈の終わりを待つ削除など）は、待ち行列に入れ、前の処理が終わるまで次を始めない。

| 文脈 | 置くもの | してはいけないこと |
| --- | --- | --- |
| 音声の受け取り（iOS は入力のコールバック、Android は専用のスレッド） | リングバッファへの書き込み、個数の原子的な更新 | メモリの確保、ロックの待ち、ファイルの入出力、ログ、メインスレッドの待ち（NFR-PRF-01） |
| 録音パイプライン（直列） | リングバッファの取り出し、変換、VAD、Chunk の組み立て、保存の依頼 | 保存の完了・Dart 側・文字起こしを待つこと |
| 録音の保存（直列） | 書きかけへの追記、Chunk の確定、`meeting.json` の更新 | 録音パイプラインを待たせること、Dart 側から頼まれた文書の書き込み |
| 未保存の記録（直列。録音の保存とは別） | 未保存の記録の作成と削除 | 録音の保存の完了を待つこと。保存が滞っているときこそ要るためである |
| 文書の書き込み（直列。録音の保存とは別） | Dart 側から頼まれた文書の原子的な書き込み。例外確定だけは録音の保存の文脈で行う（[storage.md](storage.md) §6.3） | 録音の保存を待たせること |
| Chunk の検査（読むだけ） | 確定と書き出しの前の、ヘッダと SHA-256 の検査 | ファイルの変更、録音の保存と文書の書き込みを待たせること |
| 会議の削除（直列） | 会議のディレクトリと一時ファイルの削除 | 録音の保存を待たせること |
| 認識 | Chunk の読み込み・照合・変換、エンジンの呼び出し。Android では、`SpeechRecognizer` の呼び出しだけをメインスレッドで行う | 録音のファイルの変更（INV-03） |
| メインスレッド（Dart のルート isolate と共有） | 画面、OS のライフサイクルの受け取り、短い判断 | ファイルの入出力、ハッシュ、DB、大きな JSON の読み込み |
| DB の isolate | SQLite の接続。読み書きのすべて | ほかの isolate が DB を開くこと |
| 作業用の isolate | 統合、書き出しの作成、版のファイルの読み込みと照合 | 永続するファイルへの直接の書き込み（`tmp/export/` を除く） |

規則:

- 文脈の間で渡すのは変更できない値にする。音声のバッファは所有を移すか、境界の手前で写す。
- 録音パイプラインを起こす周期（100 ms）は起こすための合図で、時計ではない。時刻は取り出したサンプル数だけで数える（INV-08）。
- 取り消しを握りつぶさない。Kotlin では `CancellationException` を投げ直し、`GlobalScope` と本番のコードの `runBlocking` を使わない（NFR-MNT-01）。
- OS の音声の通知は、メインスレッドではなく専用の文脈で受け取るよう登録する。メインスレッドは Dart 側の処理で遅れうるためである。

---

## 9. 状態モデル

満たす要件: FR-FIN-03、FR-REC-07、FR-RCV-01、INV-04

| 状態 | 値 | 永続化 | 定義 |
| --- | --- | --- | --- |
| 会議の状態 | `recording`・`stop_requested`・`finalizing`・`finalized`・`transcribing`・`transcribed`（P2: `summarizing`・`completed`） | する（下の表） | 要件定義書 §5.5 の図をそのまま採る |
| 録音のセッションの状態 | `idle`・`preparing`・`capturing`・`interrupted`・`rebuilding`・`stopping` | しない（プロセスの中だけ）。空白区間と停止の理由は `meeting.json` に残す | [recording.md](recording.md) §6 |
| ジョブの状態 | `pending`・`processing`・`succeeded`・`failed`・`skipped` | する（DB） | [transcription.md](transcription.md) §5 |

会議の状態は、2 つのファイルと、ネイティブ側の録音のセッションの状態から、次の順で決まる。

| 条件 | 会議の状態 |
| --- | --- |
| `meeting.json` に停止の記録がなく、録音のセッションがその会議の停止を受け付けている（`stopping` の間と、**停止の記録待ち**） | `stop_requested` |
| 停止の記録がなく、録音のセッションが停止を受け付けてもいない | `recording`（録音のセッションが動いていなければ、復旧の対象） |
| 停止の記録があり、`processing.json` に状態がない（ファイルがない場合を含む） | `stop_requested` |
| 停止の記録があり、`processing.json` に状態がある | その値 |

- 割り込みの間も、会議の状態は `recording` のままである（UD-08）。
- **`stopping` の間**は、状態の写しにあるセッションの状態で分かる。録音のセッションはまだ動いているので、確定・復旧・削除は、録音中の会議と同じく始めず、停止のお知らせを受けてから進める。その後も、停止の記録と保存が終わるまでは確定しない（[recording.md](recording.md) §4.2、[storage.md](storage.md) §6）。
- **停止の記録待ち**は、録音のセッションが停止を終えた（`stopping` から `idle` に移った）のに、停止の記録の書き込みが終わっていない会議を指す。ネイティブ側は、その会議の ID を状態の写しに入れる。Dart 側は、停止のお知らせで知ったときも、つなぎ直した後の状態の写しで知ったときも、同じ `stop_requested` とし、確定できない理由を `saving` とする（[recording.md](recording.md) §4.2）。
- 録音中の会議は同時に 1 件とする（FR-REC-07）。録音のセッションはプロセスに 1 つなので、ネイティブ側がその場で断る。
- 削除の途中であることは状態にせず、削除の要求の記録（墓標）で表す（[storage.md](storage.md) §9）。
- 状態遷移は次の形で書く（名前は仮。詳細設計で確定する）。

```dart
/// 許されない遷移は null を返す。副作用は実行せず、指示として返す。
({MeetingStatus next, List<MeetingEffect> effects})? reduceMeeting(
  MeetingStatus status,
  MeetingEvent event,
);
```

---

## 10. 時間の軸

満たす要件: FR-REC-03・04・06、FR-TRV-03、INV-08

| 軸 | 単位 | 何に使うか | 空白区間 | 欠落区間 |
| --- | --- | --- | --- | --- |
| 音声の時刻 | 16 kHz のサンプル番号（録音の開始からの累積） | Chunk・セグメント・再生の位置 | サンプルのない空白区間を含まない | 含む（サンプル番号が進む） |
| 会議の時刻 | ミリ秒 | 文字起こしの時刻の表示、書き出し | 含む | 含む |
| 録音中の経過時間 | ミリ秒 | 録音中の画面とロック画面 | 含む | 含む |

会議の時刻は、音声の時刻と空白区間から次の式で導く。

```text
サンプル s の開始時刻(ms)   = s ÷ 16 + 位置が s 以下の、サンプルのない空白区間の長さの合計
終了の位置 e の終了時刻(ms) = e ÷ 16 + 位置が e 未満の、サンプルのない空白区間の長さの合計
位置 k の空白区間の開始(ms) = k ÷ 16 + その空白区間より前に並ぶ、サンプルのない空白区間の長さの合計
```

- 空白区間の位置は、空白の直後に来るサンプルの番号とする。空白の直前で終わる発話には空白の長さを足さず、再開した後の発話には足す。
- 空白区間は、開始と終了の時点の、累積サンプル数と単調時計の値を持つ。長さは単調時計の差で測る。**サンプルのある空白区間**（Android で、無音化の間に受け取った音声を残したもの）は、時間をサンプルが表すので、上の式の合計に入れない。
- **どのセグメントでも、開始時刻を終了時刻以下にする。** 開始の位置が終了の位置より前なら、上の式で必ずそうなる。長さ 0 のセグメント（開始と終了の位置が同じ）は、同じ位置に空白区間があると、式のままでは終了が開始より前になるので、終了時刻を開始時刻と同じにする。終了の位置が開始より前のセグメントは、認識の結果を受け取った時点で直すので、ここには現れない（[transcription.md](transcription.md) §3.4）。この変換は Dart の 1 つの関数に置き、表示・再生・書き出しのすべてで使う。
- 長さの分からない空白区間は、長さを 0 として足す。それより後の会議の時刻は正確でないので、画面と書き出しで印を付ける（FR-FIN-02 の詳細の 5、UD-15）。ずれの大きさは示さない。
- 録音中の経過時間は、録音の開始からの単調時計の差とする（FR-REC-04）。サンプル数からは導かない。単調時計は、スリープ中も進むものをネイティブ側で使う（iOS は `ContinuousClock`、Android は `SystemClock.elapsedRealtime()`）。Dart の `Stopwatch` は使わない。
- 壁時計は、会議の開始日時・同意の日時・遷移の時刻など、表示と記録にだけ使う。

---

## 11. 依存の注入点

満たす要件: TST-GEN-01・02・04・07、NFR-MNT-02

本番の実装のほかに、試験用の差し替えを用意する。時計・UUID・乱数・タイマーを直接呼んでよいのは、組み立ての型の中だけとする。

| 注入するもの | 側 | 本番 | 試験での差し替え |
| --- | --- | --- | --- |
| 壁時計・単調時計・タイマー | 3 言語 | OS の時計。Dart では、注入した時計とタイマー | 手で進める時計。Dart は仮想時間 |
| UUID・乱数 | 3 言語 | OS の生成器 | 固定の並び |
| 保存ルート | 3 言語 | アプリ専用の領域 | 試験ごとの一時ディレクトリ |
| 音声入力 | ネイティブ | `AVAudioEngine`・`AudioRecord` | 合成音声を流す入力 |
| 割り込み・無音化・経路の変更・音声サービスのリセット | ネイティブ | OS の通知 | 任意の順で発火する |
| 取り出しの合図 | ネイティブ | 100 ms の周期 | 試験が 1 回ずつ進める |
| ファイルの書き込みの失敗と遅れ | ネイティブ | 実際の失敗 | 指定した回数の失敗、任意の時点までの停止 |
| 空き容量・温度・省電力・権限・前回の終了理由 | ネイティブ | OS への問い合わせ | 任意の値と変化 |
| 音声認識のエンジン | ネイティブと Dart | OS 標準の認識 | 決めた結果・エラー・遅れた応答（TST-STT-11） |
| 背面の実行 | ネイティブ | 継続処理のタスク、背面の実行時間の要求（iOS）、フォアグラウンドサービス | 開始・拒否・打ち切りを任意に起こす |
| 通知・ロック画面の表示・コピー | ネイティブ | OS の API | 呼び出しを記録する |
| ネイティブ境界の向こう側 | Dart | Pigeon の生成コード | 抽象の型に合わせた偽物 |
| ログの出力先 | 3 言語 | 端末のログ | メモリに貯めて検査する（TST-SEC-07） |

---

## 12. エラーとログ

満たす要件: SEC-LOG-01〜05、SEC-INP-03、NFR-UX-04

- エラーは握りつぶさず、分類した型で返す。分類は「録音・保存・確定・文字起こし・書き出し・永続データの不正」の単位で定める。
- 利用者に見せるときは「何が起きたか・録音は無事か・すべきこと」の 3 つを持つ型に写す（[ui.md](ui.md) §8）。
- 永続データ（JSON・DB の行・WAV のヘッダ）と、境界から受け取る値は、外部の入力として検証する。合わなければ「読めない会議」として一覧に残し、削除しない。
- エラーとログに含めてよいのは、会議 ID・連番・件数・状態と分類の名前だけとする。タイトル・本文・絶対パス・例外の文言は含めない。
- 起動時に `FlutterError.onError` と `PlatformDispatcher.instance.onError` を置き換え、例外の種類だけをログの型へ渡す（SEC-LOG-03）。作業用の isolate でも、例外は種類と分類に写してから返す。
- クラッシュ報告の SDK は組み込まない（SEC-LOG-05）。

---

## 13. 両版と Minutes から引き継ぐもの・変えるもの

満たす要件: INV-01〜10、FR-REC-01、FR-FIN-01、FR-STT-02・03 ／ 制約: CON-06

| 項目 | 扱い |
| --- | --- |
| 録音を原本とする原則、不変条件 1〜10 | そのまま引き継ぐ |
| 30 秒の Chunk、単独で再生できる WAV、SHA-256、連番 | そのまま引き継ぐ |
| 確定の条件（Finalization Barrier） | 引き継ぐ。長さの分からない中断（BD-STO-13）が残る会議は、自動では確定しない（UD-15。Android 版は確定していた） |
| 入力の取りこぼし | 両 OS とも欠落区間とし、サンプル番号を進める（Android 版の規則。iOS 版は空白区間としていた） |
| 未保存の記録 | 両 OS とも SHA-256 を持たせる（iOS 版は持っていなかった） |
| メタデータの持ち方 | `meeting.json` を録音の事実に絞り、処理の結果を `processing.json` に分ける（BD-ARC-04） |
| DB の持ち主 | OS ごとの実装から、Dart の 1 つの実装に変える（UD-18） |
| ジョブの再試行・回収・冪等性、Overlap と重複の除去 | 引き継ぐ。Dart で 1 回だけ書く |
| 認証トークン・会議のロック・サーバーへの再送・死活監視 | 要らない。プロセスと保存先が 1 つで、通信がない |

---

## 14. P2・P3 の接続点

満たす要件: FR-SUM-01、FR-NOT-05、FR-MTG-04、FR-STT-10・11、FR-SET-04、FR-RCV-03、INV-01・02・06 ／ 制約: CON-05

今回は設計しない。MVP の設計が妨げにならないよう、つなぐ場所だけを決めておく。

| 機能 | つなぐ場所 |
| --- | --- |
| AI 議事録 | 会議のディレクトリに `summary/v{版}.json` を足す。ジョブの種類を増やし、境界に API を 1 つ足す。モデルの指定は 1 か所に集める（SEC-NET-02）。使える端末の判定（CON-05）は、文字起こしの可否と同じ形にする |
| 手動ノート | 会議のディレクトリに `notes/` を足し、文書の書き込みと同じ手順で書く。文字起こしと要約の処理は触れない |
| 会議の検索 | DB に索引を足す。本文（D2）を DB に入れない決まり（BD-ARC-05）と両立する方法を、P2 で決める |
| 共通エンジン | [transcription.md](transcription.md) §3 のエンジンの型に実装を足す。OQ-05 の結果によって MVP に入る（UD-14） |
| VAD によるスキップ | Chunk ごとのスコアは MVP から記録する。判定をジョブの作成に足す |
| アプリのロック | すべての画面の上に重ねるルートの部品（[ui.md](ui.md) §3）に、認証の画面を足す |
| DB の全体の作り直し | 起動時の照合と同じ処理を使う（[storage.md](storage.md) §8） |
| 録音中の文字起こし（P3） | 録音パイプラインに、読むだけの出力を足す。録音はその完了を待たない |

---

## 15. 断定しない事項

満たす要件: FR-REC-09・10、NFR-MNT-07

| 事項 | 理由 | 確かめ方と、だめだった場合 |
| --- | --- | --- |
| エンジンを破棄しても、フォアグラウンドサービスの中の録音が続く（Android） | 公式の文書に保証がない | 詳細設計の前の試作で確かめる（TST-INT-11、TST-DEV-15）。続かなければ、録音のプロセスを分ける案（BD-ARC-17 の代替）に戻る |
| シーンが切り離された後も、iOS の録音と Dart 側の処理が続く | OS が背面のシーンをいつ切り離すかは分からない | 実機で確かめる（TST-DEV-15） |
| 画面のないエンジンが使うメモリが問題にならない | Android 17 はプロセスのメモリの上限を厳しく適用する | 60 分の録音でメモリを記録する（TST-DEV-01）。大きければ、録音中に画面がない間はエンジンを破棄する |
| Swift と Kotlin の浮動小数点の計算が最後の桁まで一致する | 三角関数の実装が違う | 変換の試験だけは ±1 の差を許す。16 kHz の PCM より後は 1 バイトも違わないことを確かめる（[recording.md](recording.md) §2） |

---

## 16. セキュリティ

満たす要件: SEC-NET-01・05・06、SEC-DAT-07、SEC-LOG-01〜05、SEC-PLT-04・05、SEC-SUP-06

### 16.1 信頼の境界とデータの流れ

満たす要件: SEC-NET-01、SEC-LOG-02

```mermaid
flowchart LR
    subgraph PHONE["端末"]
        subgraph PROC["アプリのプロセス"]
            DART["Dart 側<br/>D2・D3・D4"]
            NATIVE["ネイティブ側<br/>D1・D2・D3"]
        end
        STORE[("アプリ専用のストレージ<br/>D1〜D4")]
        subgraph OSZ["OS とほかのアプリ"]
            MIC["マイク"]
            STT["端末内の音声認識"]
            LOCK["ロック画面・通知"]
            LOG["端末のログ"]
            CLIP["クリップボード"]
            SHARE["共有・保存先の画面"]
        end
    end
    OUT["端末の外"]
    MIC -->|"D1"| NATIVE
    NATIVE -->|"状態・レベル・D2"| DART
    DART -->|"命令・D2・D3"| NATIVE
    NATIVE -->|"D1〜D3"| STORE
    STORE -->|"D1〜D3（読むだけ）"| DART
    DART -->|"D3・D4（DB）"| STORE
    NATIVE -->|"D1（1 Chunk ずつ）"| STT
    STT -->|"D2"| NATIVE
    NATIVE -->|"状態と経過時間だけ"| LOCK
    NATIVE -->|"D5 だけ"| LOG
    NATIVE -->|"D2・D3（明示の操作）"| CLIP
    NATIVE -->|"D1〜D3（明示の操作）"| SHARE
    SHARE -.->|"利用者の操作"| OUT
```

アプリ自身から端末の外へ向かう矢印はない。端末の外へ出る経路は、利用者が選ぶ共有・保存先の画面だけである。

### 16.2 脅威と設計での対策

満たす要件: SEC-NET-01・06、SEC-DAT-07、SEC-LOG-01、SEC-PLT-04・05

| 脅威 | 設計での対策 | 詳しい設計書 |
| --- | --- | --- |
| T-01 紛失・盗難 | OS の保護クラスを会議ごとに強める（iOS）。CE ストレージだけに置く（Android） | [storage.md](storage.md) §11 |
| T-02 バックアップと端末の移行 | 保存ルートの型が作る場所にだけ置き、起動のたびに除外を確かめる | [storage.md](storage.md) §11 |
| T-03 誤った通信 | 通信の API と権限を持たない（BD-ARC-13）。release ビルドの成果物を検査する | [dev-environment.md](dev-environment.md) §8 |
| T-04 OS の機能を通じた流出 | 入力欄・コピー・文字の選択を専用の部品に通す | [ui.md](ui.md) §7 |
| T-05 ログと切り替え画面 | 型付きのログ（BD-ARC-14）。背面へ移るときに画面を隠す | §12、[ui.md](ui.md) §7 |
| T-06 同意のない録音 | 同意を確かめた値がないと録音を始められない型にする | [recording.md](recording.md) §4 |
| T-07 改ざん・破損 | 保存・確定・認識・書き出しの各段階で SHA-256 を照合する | [storage.md](storage.md) §4・§6 |
| T-08 AI への指示の混入 | MVP には該当する経路がない（P2） | — |
| T-09 パスの操作 | パスは会議 ID と番号だけから組み立てる（§7.2 の 6） | [storage.md](storage.md) §2、[export.md](export.md) §5 |
| T-10・15 依存とプラグイン | Dart の直接の依存を 4 つに絞り、ネイティブ側の機能を持つプラグインを使わない | [dev-environment.md](dev-environment.md) §5 |
| T-11 秘密情報 | コミットの前に検査する。アプリは秘密情報を持たない | [dev-environment.md](dev-environment.md) §7 |
| T-12 削除の取り残し | 会議のデータを 1 つのディレクトリに集め、途中で落ちても続きから消す | [storage.md](storage.md) §9 |
| T-13 ほかのアプリ | 公開するコンポーネントをランチャーの Activity だけにする。重ね表示を防ぐ | [ui.md](ui.md) §7、[dev-environment.md](dev-environment.md) §4 |
| T-14 デバッグできるビルド | 実際の会議は release ビルドだけで録音する | [dev-environment.md](dev-environment.md) §3 |

### 16.3 設計と実装で必ず確かめる注意点

満たす要件: SEC-NET-01、SEC-LOG-02・03、SEC-INP-01・03、SEC-PLT-04

| 番号 | 注意点 | 確かめる工程 |
| --- | --- | --- |
| NS-01 | 新しいファイルは必ず保存ルートの型を通して作る。直接作ると、バックアップの除外と保護クラスが付かない | レビュー・静的解析 |
| NS-02 | 境界に新しい項目を足すときは、D1 が含まれないことを確かめる。バイト列の項目は文書の書き込みだけに使う | 設計・レビュー |
| NS-03 | Pigeon のエラーの文言を、画面とログに出さない | 静的解析・単体（TST-SEC-07） |
| NS-04 | お知らせと状態の写しに、タイトルと停止の理由の文章を入れない。分類の値で渡し、文言は画面が決める | 設計・レビュー |
| NS-05 | プラグインを足さない。要るときは [dependencies-and-costs.md](../01-requirements/dependencies-and-costs.md) §4 の手順で、ネイティブ側の中身まで調べる | 依存の追加時 |
| NS-06 | 外から起動する経路（URL スキーム・共有の受け取り・ウィジェットからの値）を作らない（SEC-PLT-04） | 設計・CI |
| NS-07 | WebView を使わない（SEC-PLT-05） | 静的解析 |
| NS-08 | 開発中の再起動（ホットリスタート）でも、つなぎ直しの手順を通す。開発の間だけ動く近道を作らない | レビュー |

改ざんと root 化・脱獄の検知は、個人の利用では行わない（SEC-SUP-06）。

---

## 17. テスト観点

満たす要件: TST-GEN-01〜09、NFR-MNT-07

### 17.1 テストの配置

満たす要件: TST-CI-02・08

| 対象 | 置き場所 | 実行 |
| --- | --- | --- |
| 時間軸・確定の判定・復旧の照合・ジョブ・統合・書き出し・DB | `packages/minutes_core/test/` | 開発機の上の Dart（数秒） |
| 録音の中核（状態遷移・変換・Chunk・WAV・救済） | `ios/MinutesKit/Tests/`、`android/recording-core/src/test/` | 開発機の上の Swift と JVM。Swift は、シミュレーターでも同じ試験を実行する |
| 両 OS の一致 | `test_vectors/` の同じ入力と期待値を、Swift・Kotlin・Dart の試験が読む | 同上 |
| 境界をまたぐ呼び出し・つなぎ直し | `integration_test/` | シミュレーター・エミュレーター |
| 画面 | `test/`（部品）、`integration_test/`（操作） | 開発機、シミュレーター・エミュレーター |
| OS の挙動 | 試験記録 | 実機（release ビルド） |

### 17.2 設計と実装で必ず確かめる注意点

満たす要件: TST-GEN-01・04〜06・09、TST-INT-09〜11

| 番号 | 注意点 | 対応する試験 |
| --- | --- | --- |
| NT-01 | 録音中にエンジンを破棄して作り直し、録音が続くこと、状態の写しとお知らせで画面が追い付くこと、作り直した画面から停止できることを確かめる。前の接続から頼まれた文書の書き込みを止めたままでも、同じことが成り立つことを確かめる | TST-INT-11 |
| NT-02 | 録音中の会議が、起動時の復旧の対象に入らないことを確かめる。`stopping` の間に、または停止の記録が滞ったままエンジンを作り直しても、その会議が `recording` に戻らず、`stop_requested` になることも確かめる | TST-INT-11、TST-RCV-01 |
| NT-03 | 状態の写しを落としても、次の 1 件で正しい表示に戻ることを確かめる。お知らせは落とさず、重複しても 1 回だけ表示する。受け取ったがまだ表示していないお知らせが、つなぎ直しの後にも、エンジンの作り直しの後にも表示されることを確かめる | TST-GEN-05、TST-INT-11 |
| NT-04 | Dart 側を止めた（応答しない）まま、Chunk の保存・割り込み・停止が最後まで進むことを確かめる | TST-INT-11 |
| NT-05 | 前の接続や前の要求から遅れて届いた応答を捨てることを確かめる | TST-GEN-05 |
| NT-06 | 状態遷移は、状態と出来事のすべての組み合わせを表で試験し、許されない遷移が拒否されることも確かめる | TST-GEN-06、TST-FIN-03 |
| NT-07 | `test_vectors/` を変えたら、3 つの言語の試験をすべて実行する。片方の実装に合わせて期待値を書き換えない | TST-GEN-09 |
| NT-08 | ルート isolate で DB・ハッシュ・大きな JSON を扱っていないことを、レビューと、時間のかかる処理を差し替えた試験で確かめる | TST-GEN-04 |

---

## 18. 詳細設計への申し送り

満たす要件: —（引き継ぎ事項）

- 境界の定義（メソッドの引数と戻り値・エラーの分類・知らせの型）を確定する。
- `processing.json`・`meeting.json` の項目と版の付け方を確定する（[storage.md](storage.md) §3 の表を出発点にする）。
- お知らせを残す件数に上限を設けるかを決める。設ける場合も、`acknowledgeNotice` を受けていないお知らせは捨てず、「ファイルを読み直す」合図にも置き換えない（§6.3）。保存の失敗のように、ファイルからは戻せない出来事があるためである。古いものをまとめるなら、番号の範囲・分類・時刻・対象（会議 ID と連番）を残し、表示か処理が終わるまで、どの出来事も戻せるようにする。
- DB の isolate との受け渡しの型と、エンジンを作り直したときに古い isolate を終わらせる手順を決める。
- 最初の試作で、Android のエンジンの破棄（§15）と、手元の Android の音声認識（OQ-05。[transcription.md](transcription.md) §4）を確かめる。

---

## 19. 出典

満たす要件: —

確認日はすべて 2026-12-30。

| 番号 | 出典 |
| --- | --- |
| S1 | Pigeon の案内（ルート isolate と、プラットフォームのメインスレッド）: <https://github.com/flutter/packages/blob/main/packages/pigeon/native_interop_guide.md> |
| S2 | Flutter 3.50.4 のソース: <https://github.com/flutter/flutter/blob/3.50.4/engine/src/flutter/shell/platform/darwin/ios/framework/Headers/FlutterEngine.h> |
| S3 | Flutter の文書（キャッシュしたエンジン）: <https://docs.flutter.dev/add-to-app/android/add-flutter-screen> |
| S4 | Flutter 3.50.4 のソース: <https://github.com/flutter/flutter/blob/3.50.4/engine/src/flutter/shell/platform/android/io/flutter/embedding/android/FlutterActivity.java> |
| S5 | Pigeon の変更履歴: <https://github.com/flutter/packages/blob/main/packages/pigeon/CHANGELOG.md> |
| S6 | Pigeon の説明（Task Queue の条件）: <https://github.com/flutter/packages/blob/main/packages/pigeon/README.md> |
| S7 | Dart SDK 3.14.4 のソース: <https://github.com/dart-lang/sdk/blob/3.14.4/runtime/bin/file_macos.cc> |
| S8 | Flutter の移行の案内: <https://docs.flutter.dev/release/breaking-changes/material-ui-and-cupertino-ui> |
