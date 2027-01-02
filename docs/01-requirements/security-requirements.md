# MinutesMobile Flutter 版 セキュリティ・プライバシー要件

| 項目 | 内容 |
| --- | --- |
| 版 | 1.0（初版） |
| 作成日 | 2026-12-30 |
| 基準 | OWASP MASVS v2・MASTG（§11 に対応表。分類の名前は、Android 版が 2026-12-06 に最新の v2.1.0 と一致することを確かめた。Android 版 §11.10.2） |
| 参照元 | iOS 版・Android 版のセキュリティ要件、Minutes P1 §1・§4.4。参照時点は [../README.md](../README.md) §1 |
| 関連文書 | [requirements.md](requirements.md)・[test-requirements.md](test-requirements.md)・[dependencies-and-costs.md](dependencies-and-costs.md) |
| ID 規約 | [../README.md](../README.md) §3 |

セキュリティとプライバシーを要件定義の段階から扱う（シフトレフト。UD-06）。両版の SEC の ID を同じ意味で継承し、Flutter で増える危険への要件を各群の末尾に足した（SEC-PLT-09・SEC-INP-04・SEC-SUP-08・09、T-15）。

表の列の書き方:

- 対象: 共通・iOS・Android（[../README.md](../README.md) §3.3）。
- フェーズ: MVP・P2・P3（[requirements.md](requirements.md) §3.1）。
- 作り込み / 検証: 「作り込む工程 / 検証の方法（試験 ID）」。試験 ID は [test-requirements.md](test-requirements.md) に定義する。静的解析の規則の名前は §10.1。
- MASVS: OWASP MASVS v2 の分類（`MASVS-` を省き、読点で区切る）。§11 の対応表はこの列から作る。

条件の多い要件は、表には要点だけを書き、表の下の見出しに詳細を置く。詳細も要件の一部である。

## 1. 守る対象とリスク

### 1.1 データの分類

| 分類 | 対象 | 機密度 | 扱い |
| --- | --- | --- | --- |
| D1 | 録音の音声（Chunk・書きかけの一時ファイル・隔離したファイル・メモリ上の未保存の Chunk・書き出し用のアーカイブ） | 極秘 | 端末の外へ出さない（例外: 利用者の明示の操作による書き出し。SEC-DAT-06、FR-EXP 群）。ログ・通知・ロック中に見える表示に出さない |
| D2 | 文字起こし・AI 議事録・手動ノート | 極秘 | D1 と同じ |
| D3 | 会議のメタデータ（タイトル・日時・長さ・入力経路の種別・停止理由・欠落の記録） | 機密 | D1 と同じ。タイトルには参加者や案件の名前が入りうる。ロック中に見える表示の例外は、下の 1 つだけ |
| D4 | 設定値（確定後の自動文字起こしのオン・オフなど） | 内部 | 機微な情報を含めない（SEC-DAT-07） |
| D5 | ログ・診断情報（端末のログ・前回のプロセスの終了理由の記録） | 内部 | D1〜D3 を一切含めない（SEC-LOG 群） |

**ロック中に見える表示の例外は 1 つだけ**: 録音中（中断中を含む）の経過時間は、ロック中に見える表示（iOS の Live Activity、Android の常駐通知・Live Updates）に出してよい（SEC-PLT-07、NFR-UX-03）。経過時間から録音の開始時刻をおおよそ推定できることは許容する。

### 1.2 脅威と対策

| ID | 脅威 | 対象 | 主な対策 |
| --- | --- | --- | --- |
| T-01 | 端末の紛失・盗難 | 共通 | OS の保存データの保護（SEC-DAT-01・02）、アプリのロック（SEC-APP-02）、P2 での暗号化の再評価（SEC-DAT-08） |
| T-02 | クラウドやパソコンへのバックアップ・端末間の移行で端末の外へ出る | 共通 | SEC-DAT-03 |
| T-03 | アプリ自身の誤った通信（依存のライブラリや将来の変更によるものを含む） | 共通 | SEC-NET 群、SEC-SUP 群 |
| T-04 | OS の機能を通じた流出（クラウドの LLM、クリップボードの同期、キーボードの学習と拡張、検索や提案の索引、アシスタントによる画面の読み取り、自動入力） | 共通 | SEC-NET-02、SEC-PLT 群 |
| T-05 | ログと、アプリの切り替え画面の画像からの流出 | 共通 | SEC-LOG 群、SEC-APP-01 |
| T-06 | 同意のない録音、録音中であることが分からない | 共通 | FR-CNS-01、SEC-PRV-02、NFR-UX-03 |
| T-07 | 改ざん・破損に気づかない | 共通 | SEC-INT 群 |
| T-08 | 文字起こしに含まれる指示による AI の誤動作（プロンプトインジェクション） | 共通 | SEC-AI 群 |
| T-09 | 入力の値によるパスの操作 | 共通 | SEC-INP 群 |
| T-10 | 悪意のあるライブラリ、有償・制限付きのライセンス | 共通 | SEC-SUP 群 |
| T-11 | 秘密情報（署名の鍵・将来のトークン）がソースに残る | 共通 | SEC-SUP-03、SEC-KEY-01・02 |
| T-12 | 削除したはずのデータが残る | 共通 | SEC-DAT-05 |
| T-13 | 同じ端末の他のアプリ（公開したコンポーネントや Intent の悪用、重ね表示によるタップジャッキング、アクセシビリティや通知へのアクセスを持つアプリによる読み取り） | Android | SEC-APP-04・05、SEC-PLT-04・07・08 |
| T-14 | デバッグできるビルドと開発の道具によるデータの読み出し（Dart の開発の道具の接続、Android の `run-as` と ADB、iOS の開発用の署名） | 共通 | SEC-APP-03、SEC-DAT-03 |
| T-15 | プラグインが、気づかないうちにネイティブのコード・権限・公開するコンポーネント・通信・ビルド時の処理を持ち込む | 共通 | SEC-SUP-08、SEC-NET-06、SEC-PRV-03 |

## 2. シフトレフトの工程表

| 工程 | 必ず行う作業 | 成果物 |
| --- | --- | --- |
| 要件定義 | データの分類・脅威の洗い出し・MASVS との対応付け | 本書 |
| 基本設計 | 信頼の境界（Dart 側・ネイティブ側・OS・端末の外）を書いたデータフロー図、機能ごとの脅威の見直し、SEC の ID との対応付け。各設計書は、この行を満たしてからレビューに出す | 各基本設計書の「セキュリティ」節 |
| 詳細設計 | 保存データの保護・鍵・ログ・入力の検証の規則を、コードの単位で確定する | 各詳細設計書 |
| 実装 | §10.1 の禁止事項を守り、§10.2 のチェックリストを PR ごとに確かめる | PR の説明 |
| CI | 秘密情報・ライセンス・通信の禁止・静的解析・release ビルドの成果物を検査する（[test-requirements.md](test-requirements.md) §4） | 検査の結果 |
| 実機試験 | 通信ゼロ・ロック中の録音・バックアップからの除外・実データ用のビルドがデバッグできないことを、**両 OS で**確かめる | 試験記録（`docs/04-test-records/`） |
| リリース前（実データを入れるビルドを端末へ導入する前） | すべての SEC の ID の結果を確かめる。満たしていないものは、オーナーの承認を得て記録する | 試験記録 |

## 3. 通信（NET）

| ID | 要件 | 対象 | フェーズ | 作り込み / 検証 | MASVS |
| --- | --- | --- | --- | --- | --- |
| SEC-NET-01 | D1〜D5（§1.1）を、アプリ自身の通信で端末の外へ送らない。通信の API を、Dart・Swift・Kotlin のどこでも使わない。Android では、マージ後のマニフェストに INTERNET 権限と、通信に関わる権限（ACCESS_NETWORK_STATE・ACCESS_WIFI_STATE など）を含めない。例外は SEC-NET-03・04 だけとする。使わない API と検査の対象は下の詳細による | 共通 | MVP | 実装 / CI（TST-SEC-01・03）、実機（TST-SEC-02、TST-DEV-07） | NETWORK、PRIVACY |
| SEC-NET-02 | 要約は端末内のモデルだけで行う。使うモデルの指定は 1 か所に集め、レビューと静的解析（no_private_cloud_model）で確かめる。iOS: Foundation Models のオンデバイスモデルだけを使い、Private Cloud Compute のモデルと外部の提供元のモデルを使わない。Android: Gemini API・Firebase AI Logic・Vertex AI・クラウドへ切り替わるハイブリッド推論を使わない | 共通 | P2 | P2 の基本設計・実装 / 単体・レビュー（TST-SUM-05）、静的解析（TST-CI-03） | PRIVACY |
| SEC-NET-03 | OS（Android では認識サービス）による言語アセット・認識モデルの取得は、アプリの通信ではなく OS の通信として例外とする。利用者の明示の操作でだけ始め、始める前に説明する（FR-STT-07）。アプリから会議のデータを渡さない | 共通 | MVP | 基本設計（文字起こし）・実装 / UI（説明の表示）、実機（TST-SEC-02。OS 側の通信として別に記録する） | PRIVACY |
| SEC-NET-04 | 共通エンジン（FR-STT-11）のモデルは、通信の要らない方法（アプリへの同梱か、利用者が端末の外で入手したファイルの取り込み。OQ-16）で入れ、SHA-256 を検証してから使う。アプリ自身が取得する場合は、下の詳細の条件をすべて満たし、オーナーの確認を要する | 共通 | P2 | P2 の基本設計・実装 / 単体（ハッシュの検証）、CI（TST-SEC-01 の許可リスト）、実機（TST-SEC-02。承認した取得の通信を別に記録する）、レビュー | NETWORK |
| SEC-NET-05 | 将来通信を足したときの多層防御として、平文の通信を許す設定を置かない。iOS: App Transport Security の例外（`NSAllowsArbitraryLoads` など）を設定しない。Android: `android:usesCleartextTraffic="false"` を明示し、平文の通信や利用者が追加した CA を許す Network Security Config を置かない。localhost への平文の通信も禁じる。API 37 以上では、localhost に当たる設定がないと、平文を許す暗黙の設定が入る（§10.1）ので、Network Security Config で明示して禁じる | 共通 | MVP | 実装 / CI（TST-SEC-03） | NETWORK |
| SEC-NET-06 | 解析・広告・クラッシュ報告など通信を伴う SDK（Firebase Analytics・Crashlytics など）と、診断データを送る SDK（ML Kit を含む）を、間接的な依存とプラグインのネイティブの依存も含めて組み込まない。例外はオーナーの承認を要する | 共通 | MVP | 依存の追加時（[dependencies-and-costs.md](dependencies-and-costs.md) §4） / CI（TST-CI-05 の依存の一覧） | PRIVACY、CODE |

#### SEC-NET-01 の詳細（使わない API と検査の対象）

- 利用者の明示の操作による書き出し（SEC-DAT-06。共有シートなどで他のアプリへ渡すこと）は、アプリ自身が通信しないため、この禁止の例外とする。通信の権限と API の禁止は、書き出しにも適用する。
- 使わない API の例は次のとおり。全体は §10.1 の no_network_api による。
  - Dart: `dart:io` の `HttpClient`・`Socket`・`WebSocket` など、`Image.network`、通信のパッケージ（`http`・`dio` など）
  - Swift: `URLSession`・Network フレームワーク・BSD ソケット
  - Kotlin: `java.net` のソケットと URL 接続、`HttpURLConnection`、OkHttp・Ktor・Retrofit、`DownloadManager`
  - 共通: WebView
- **検査の対象は release ビルドとする。** Flutter のひな形は、開発の道具のために、debug と profile のマニフェストで INTERNET 権限を宣言する（[requirements.md](requirements.md) §11.4）。このため、これらのビルドに実データを入れない（SEC-APP-03）。
- iOS では、権限の宣言を調べても、通信がないことを示せない。Dart の標準ライブラリも通信の API を含むため、実行ファイルに通信のコードがないことも示せない。呼び出していないことを静的解析で、通信が 0 件であることを実機（App プライバシーレポート）で確かめる。

#### SEC-NET-04 の詳細（アプリ自身がモデルを取得する場合の条件）

1. 既定はオフにする。
2. 接続先を許可リストで限り、リダイレクト先も確かめる。
3. 送るのはモデルの名前だけにする。
4. ハッシュを検証してから使う。
5. 通信のコードは 1 つの型に集める。

Android で INTERNET 権限を足すことと、iOS でアプリが通信を始めることは、どちらもオーナーの確認を要する。

## 4. データの保存（DAT）

| ID | 要件 | 対象 | フェーズ | 作り込み / 検証 | MASVS |
| --- | --- | --- | --- | --- | --- |
| SEC-DAT-01 | 録音中・ロック中も書き込める、アプリ専用の領域に保存する。iOS: 録音中の Chunk・一時ファイルとメタデータの DB は、ロック中も書き込める保護クラスにする（ロック中に読み書きできない `complete` にすると、録音が壊れる）。Android: アプリ専用の内部ストレージ（CE ストレージ。端末の初回のロック解除の後は、ロック中も読み書きできる）に置き、端末保護ストレージ（DE）と Direct Boot は使わない | 共通 | MVP | 基本設計（保存）・実装 / 実機（TST-DEV-03・10） | STORAGE |
| SEC-DAT-02 | 確定した会議のファイルを、OS が許す範囲で強く守る。iOS: 未完了のジョブがなくなった会議のファイルを、ロック中は読めない保護クラス（`complete`）へ移す。Android: ファイルごとの保護クラスがないため、MVP は CE ストレージ（SEC-DAT-01）だけで守る（UD-11）。両立の条件と残る危険は下の詳細による | 共通 | MVP | 基本設計（保存）・実装 / 実機（TST-DEV-03・10） | STORAGE |
| SEC-DAT-03 | 録音・文字起こし・要約・ノート・メタデータを、OS のバックアップと端末間の移行から除外する。iOS: 保存ルートに `isExcludedFromBackup` を付け、起動時に確かめて付け直す。Android: `android:allowBackup="false"` と `android:dataExtractionRules`（`<cloud-backup>` と `<device-transfer>` の両方）ですべて除外する。保存ルートを作る処理は 1 か所（保存ルートの型）に集める。利用者への明示は下の詳細による | 共通 | MVP | 実装 / CI（TST-SEC-03・04）、結合（TST-SEC-04）、実機（TST-DEV-08） | STORAGE、PRIVACY |
| SEC-DAT-04 | 他のアプリやパソコンから見える場所に保存しない。iOS: `Documents` を使わず、`UIFileSharingEnabled` と `LSSupportsOpeningDocumentsInPlace` を有効にしない。Android: 外部ストレージ・共有ストレージ（`getExternalFilesDir()`・`Environment.getExternalStorage*`・`MediaStore`）と `requestLegacyExternalStorage` を使わず、ContentProvider を公開しない（書き出しに使う `FileProvider` は `exported="false"` とし、一時的な URI の権限だけを渡す） | 共通 | MVP | 実装 / 静的解析（no_documents_directory）、CI（TST-SEC-03） | STORAGE |
| SEC-DAT-05 | 会議の削除では、Chunk・一時ファイル・隔離したファイル・文字起こし・要約・ノート・メタデータ・書き出し用の一時ファイルをすべて削除し、予約済みのジョブと通知も取り消す（FR-MTG-03） | 共通 | MVP | 詳細設計・実装 / 結合（TST-SEC-05） | STORAGE |
| SEC-DAT-06 | 書き出しは利用者の明示の操作でだけ行う（FR-EXP-03 の表示を伴う）。書き出し用の一時ファイルは、要らなくなったら消す。消し方は下の詳細による | 共通 | MVP | 基本設計（書き出し）・実装 / 結合（TST-SEC-17）、静的解析（no_share_link） | STORAGE、PLATFORM |
| SEC-DAT-07 | 設定の保存先（iOS の `UserDefaults`、Android の SharedPreferences・DataStore、Dart の `shared_preferences`）に、D1〜D3 と秘密情報を保存しない。使えるのは、設定を扱う型の中で許可した鍵だけとする | 共通 | MVP | 実装 / 静的解析（no_direct_user_defaults）、レビュー | STORAGE |
| SEC-DAT-08 | アプリ独自の暗号化は、MVP ではしない。P2 でアプリのロック（SEC-APP-02）と合わせて評価し直す。Android で採る場合は、Keystore の不具合が直った Android 15 以上に限ることを検討する（Android 版 §11.10.2） | 共通 | P2 | P2 の基本設計 / P2 の基本設計で定める | CRYPTO |

#### SEC-DAT-02 の詳細（両立の条件と残る危険）

- iOS: `complete` のファイルはロック中に読めない。バックグラウンドの文字起こし・起動時の復旧・確定した後の再処理との両立は、OQ-10 で決める。メタデータの DB は全会議で共有するため、`complete` へは移せない。
- Android: Keystore の鍵によるアプリ独自の暗号化は、Android 12〜14 の不具合で鍵を失い、録音を読めなくなる危険があるため、MVP では採らない（Android 版 §11.10.2）。
- Android の残る危険: 端末の初回のロック解除の後は、ロック中もアプリのデータを読める状態にある。P2 で再評価する（SEC-DAT-08）。

#### SEC-DAT-03 の詳細（利用者への明示）

- アプリの削除（Android は「ストレージを消去」も）で録音と手動ノートがすべて失われ、残すには書き出すしかないことを、初回の説明（FR-CNS-03）と設定画面（FR-SET-03）で明示する。
- 除外の結果は保証されないことも、同じ 2 つの画面で明示する。iOS の `isExcludedFromBackup` は OS への指示にとどまり（[requirements.md](requirements.md) §10）、Android の端末間の移行は、機種によって止まらないことがある（§10.1）。
- iOS の設定値（D4）は会議のデータを含まないため、除外しなくてよい。Android はすべてを除外する。

#### SEC-DAT-06 の詳細（一時ファイルの消し方）

- iOS: 共有の完了・取り消しを受け取って消す。
- Android: 利用者が選んだ保存先へ書き終えたら、直ちに消す。取り消しと失敗でも消す。保存先を選ぶ画面（ストレージ アクセス フレームワーク）で渡すことを前提とし、共有シートは使わない。共有シートでは、受け取り側が読み終えた時点が分からないためである（OQ-07）。
- 共通: 途中で終了して残ったものは、次の起動時に消す。会議の削除でも消す（SEC-DAT-05）。

## 5. ログ・診断（LOG）

| ID | 要件 | 対象 | フェーズ | 作り込み / 検証 | MASVS |
| --- | --- | --- | --- | --- | --- |
| SEC-LOG-01 | ログは 1 つのログの型（型付きの事象だけを受け取る）に一本化する。Dart・Swift・Kotlin のどこからも、その型の外で直接ログを出さない（`print`・`debugPrint`・`NSLog`・`println`・`printStackTrace()`・`android.util.Log` など。§10.1） | 共通 | MVP | 詳細設計・実装 / 静的解析（no_print_logging・no_direct_logger） | STORAGE |
| SEC-LOG-02 | D1〜D3 の値をログに埋め込まない。公開・非公開の指定にかかわらず埋め込まない（端末のログは、開発機や診断の報告から読める）。埋め込めるのは、件数・状態の名前・エラーの分類・連番だけとする | 共通 | MVP | 詳細設計・実装 / 単体（TST-SEC-07）、レビュー | STORAGE、PRIVACY |
| SEC-LOG-03 | D1〜D3・ファイルの絶対パス・秘密情報をログに出さない。**受け止められなかった例外の文言も、そのまま出さない**（下の詳細） | 共通 | MVP | 実装 / 単体（TST-SEC-07。ログの出力先を差し替えて検査する）、静的解析（no_raw_error_dump） | STORAGE |
| SEC-LOG-04 | エラーを握りつぶさない（空の catch を禁止する）。エラーは分類してログと画面に出し、そのメッセージに D1〜D3 を含めない | 共通 | MVP | 実装 / 静的解析（no_empty_catch）、レビュー | CODE |
| SEC-LOG-05 | クラッシュ報告の SDK を組み込まない（SEC-NET-06）。不具合の調査は、利用者自身が端末から取るログと、OS の診断の記録で行う。iOS: Xcode の Organizer と端末の解析データ。Android: logcat・バグレポートと、前回の終了理由の記録（FR-RCV-05） | 共通 | MVP | 実装 / CI（TST-CI-05） | PRIVACY |

#### SEC-LOG-03 の詳細（受け止められなかった例外）

- Flutter は、受け止められなかった例外の文言を、release ビルドでも端末のログに出す（[requirements.md](requirements.md) §11.4）。
- 例外の文言には、処理していた入力の一部が入りうる。例えば Dart の `FormatException` は、解析に失敗した文字列の一部を含む。壊れた文字起こしの JSON を読むだけで、本文がログに出うる。
- このため、起動時に `FlutterError.onError` と `PlatformDispatcher.instance.onError` を置き換え、例外の種類と分類だけをログの型へ渡す。文言は出さない。背面の isolate でも同じにする。
- ネイティブ側でも、例外やエラーの文言をそのままログに出さない。

## 6. アプリ・OS の機能との連携（APP・PLT）

| ID | 要件 | 対象 | フェーズ | 作り込み / 検証 | MASVS |
| --- | --- | --- | --- | --- | --- |
| SEC-APP-01 | アプリの切り替え画面（最近の画面）の画像に、D1〜D3 が写らないようにする。すべての画面に適用する。iOS: 背面へ移るときに、内容を隠す画面に切り替える。Android: 画面の撮影を禁じる `FLAG_SECURE`（UD-22）と、`Activity.setRecentsScreenshotEnabled(false)`（API 33 以上）を使う。方式の注意は下の詳細による | 共通 | MVP | 基本設計（画面）・実装 / UI・実機（TST-SEC-09） | PLATFORM |
| SEC-APP-02 | アプリのロックを任意で設定できる（FR-SET-04）。ロック中も、録音の状態の表示と停止の操作はできる。iOS: LocalAuthentication。Android: `BiometricPrompt`（生体認証、または画面ロックの PIN・パターン・パスワード） | 共通 | P2 | P2 の基本設計 / P2 の基本設計で定める | AUTH |
| SEC-APP-03 | **実データを入れるのは release ビルドだけとする。** debug と profile のビルドには実データを入れず、アプリ ID を分ける（CON-09）。Android の release ビルドは `debuggable=false` とし、`run-as` で読めないことを確かめる。理由と残る危険は下の詳細による | 共通 | MVP | 詳細設計（開発環境）・実装 / CI（TST-SEC-03）、実機（TST-SEC-13） | CODE、STORAGE |
| SEC-APP-04 | 公開するコンポーネントは、ランチャーの Activity だけとする（プラグインが足すものも含めて、Service・BroadcastReceiver・ContentProvider は `exported="false"`）。`PendingIntent` には `FLAG_IMMUTABLE` を付ける。アプリ内のコンポーネントへの Intent は明示的なものだけを使い、暗黙の Intent は、書き出し・ファイルの選択（ストレージ アクセス フレームワーク）・OS の設定画面を開くことに限る（設定画面へ渡す値は、本アプリのパッケージ名だけとする）。`sharedUserId` を使わない | Android | MVP | 実装 / CI（TST-SEC-03・12） | PLATFORM |
| SEC-APP-05 | 重要な操作の画面（同意の確認・権限の説明・削除と例外確定の確認など）で、他のアプリの重ね表示によるタップジャッキングを防ぐ。確認の文だけが隠れてボタンが見える、部分的な重なりも防ぐ。候補は `Window.setHideOverlayWindows()`（API 31 以上）などで、方式は基本設計で決める。触れた位置が覆われたタッチだけを捨てる `filterTouchesWhenObscured` では、部分的な重なりを防げない（Android 版 §11.10.2） | Android | MVP | 基本設計（画面）・実装 / UI（TST-SEC-14） | PLATFORM |
| SEC-PLT-01 | 文字起こし・ノート・タイトルのコピーは 1 つの型（コピーの型）を通し、表示からのコピーは専用の操作に限る。iOS: 端末内だけの指定（他の端末と同期しない）と有効期限を付ける。Android: 機微の印（`ClipDescription.EXTRA_IS_SENSITIVE`。API 33 以上）を付け、一定の時間の後に、まだ自分のコピーである場合だけ消す。Flutter の `Clipboard` ではどれも指定できないため、ネイティブ側で行う。残る危険は下の詳細による | 共通 | MVP | 詳細設計・実装 / 単体（TST-SEC-08）、静的解析（no_direct_pasteboard・no_text_selection） | PLATFORM、PRIVACY |
| SEC-PLT-02 | 本文と会議のタイトルを、OS の検索・提案・アシスタントに渡さない。iOS: Spotlight・`NSUserActivity`・App Intents を使わない。Android: AppSearch・ショートカット・App Actions・AppFunctions を使わず、Content Capture と自動入力（Autofill）の対象から外す | 共通 | MVP | 実装 / 静的解析（no_spotlight_user_activity）、レビュー | PLATFORM、PRIVACY |
| SEC-PLT-03 | P2 で足すノートの編集と検索の入力欄にも、SEC-PLT-06・09 を適用する | 共通 | P2 | P2 の実装 / UI・実機（TST-SEC-10・15） | PLATFORM |
| SEC-PLT-04 | 他のアプリやリンクから、アプリの画面や処理を指定させない。iOS: URL スキーム・ユニバーサルリンク・共有拡張を MVP では提供しない。Android: ディープリンク・App Links・共有の受け取り（ランチャー以外の intent-filter）を MVP では提供しない。Flutter の既定の動作への対処は下の詳細による。足す場合は、受け取る値をすべて外部の入力として検証する | 共通 | MVP | 実装 / CI（TST-SEC-03）、UI（TST-SEC-15） | PLATFORM |
| SEC-PLT-05 | WebView を使わない。必要になった場合は、ローカルの内容だけを表示し、JavaScript とファイルへのアクセスを無効にする | 共通 | MVP | 実装 / 静的解析（no_webkit） | PLATFORM |
| SEC-PLT-06 | サードパーティー製のキーボードへ入力の内容が渡らないようにする。iOS: アプリ全体で使えないようにし、利用者による解除も設けない。Android: アプリから拒否できないため、学習の無効化・警告・残る危険の明記で対処する（UD-12）。詳細は下による | 共通 | MVP | 基本設計（画面）・実装 / UI・実機（TST-SEC-10） | PLATFORM |
| SEC-PLT-07 | ロック中に他人が見られる表示（iOS の Live Activity、Android の常駐通知・Live Updates、両 OS のローカル通知とバックグラウンドの処理の進み具合）に、D1〜D3 を出さない。出すのは、状態（録音中・中断中など。停止理由は含めない）・録音中の経過時間（§1.1 の唯一の例外）・進み具合だけとする。Android の通知の転送については下の詳細による | 共通 | MVP | 基本設計（画面）・実装 / 単体、実機（TST-DEV-12） | PLATFORM、PRIVACY |
| SEC-PLT-08 | D1〜D3 を表示する画面を「アクセシビリティ上の機微なデータ」に指定し（`View.setAccessibilityDataSensitive()`。API 34 以上）、支援技術として宣言していないアクセシビリティサービスに読ませない。TalkBack での利用（NFR-UX-01）は妨げない。Flutter での指定の方法は下の詳細による | Android | MVP | 基本設計（画面）・実装 / UI（TST-SEC-14） | PLATFORM、PRIVACY |
| SEC-PLT-09 | Flutter の標準の機能が既定で行う、他のアプリや OS への受け渡しを止める。対象は、文字を選んだときのメニュー・画面の状態の復元・自動入力とする。詳細は下による | 共通 | MVP | 基本設計（画面）・実装 / UI（TST-SEC-15）、CI（TST-SEC-03）、静的解析（no_raw_text_field） | PLATFORM、PRIVACY |

#### SEC-APP-01 の詳細（方式の注意）

- iOS: Flutter の画面の更新が OS の撮影に間に合うとは限らない。ネイティブ側で隠す方式を第一候補とし、基本設計で決める。
- Android: `setRecentsScreenshotEnabled(false)` が止めるのは、最近の画面の撮影だけである。画面全体の撮影と、音声アシスタントの要求による撮影は止めない（Android 版 §11.10.2）。そのため、`FLAG_SECURE` もすべての画面に常に付ける。利用者自身も、本アプリの画面を撮影・録画できなくなる（UD-22）。

#### SEC-APP-03 の詳細（理由と残る危険）

- debug と profile のビルドには、DevTools などの道具がアプリのプロセスに接続できる。そのために、Android では INTERNET 権限が、iOS ではローカルネットワークの宣言が加わる（[requirements.md](requirements.md) §11.4）。
- Android のデバッグできるビルドは、`run-as` でアプリ内のデータを読める。
- シミュレーターとエミュレーターでは debug のビルドしか動かせないので、実データを入れない。
- iOS の残る危険: Personal Team の開発用の署名で入れた release ビルドのデータを、ペアリングした Mac から取り出せるかは確かめていない（OQ-22）。取り出せる場合は、ペアリングする Mac を所有者のものに限ることを条件とし、開発環境の文書に明記する。

#### SEC-PLT-01 の詳細（残る危険）

- 次は制御できず、残る危険とする（Zero External Data Egress の例外。[requirements.md](requirements.md) §1.1）。
  - 入力欄で利用者がコピー・切り取りした内容が、OS やメーカーの機能で他の端末と同期されること
  - キーボードのクリップボードの履歴に残ること
- Android の機微の印は、表示の手がかりであって、保護を足すものではない（Android 版 §11.10.2）。
- Flutter では、入力欄のコピーと切り取りの動作をアプリ側で置き換えられる。同じコピーの型を通して残る危険を減らせるかを、基本設計で確かめる。

#### SEC-PLT-04 の詳細（Flutter の既定の動作への対処）

- Flutter は、ディープリンクの処理を既定で有効にしている（3.27 以降）。両 OS の設定で無効にする。iOS: `Info.plist` の `FlutterDeepLinkingEnabled`。Android: マニフェストの `flutter_deeplinking_enabled`。
- Android では、起動の Activity が他のアプリに公開され、Flutter の Activity は、起動の Intent に付いた値（`route`・`dart_entrypoint` など）で最初の画面と Dart の開始点を変える（[requirements.md](requirements.md) §11.4）。これらの値を使わず、最初の画面と開始点を固定する。

#### SEC-PLT-06 の詳細（キーボード）

- iOS: OS 標準のキーボード（日本語入力を含む）は使える。守られている条件は「本アプリの入力欄にサードパーティー製のキーボードが表示されない」ことで、実機で確かめる。
- Android:
  1. すべての入力欄で、キーボードの個人の学習を無効にする。Flutter の `enableIMEPersonalizedLearning` は既定で真なので、偽にする。キーボードが従う保証はない。
  2. 既定のキーボードが端末に同梱されたものでなければ、入力欄に警告を出す。入力は拒まない。
  3. それでも残る危険（入力した内容がキーボードのアプリに渡る。1 に従わないものもある）を、設定画面に明記する。

#### SEC-PLT-07 の詳細（Android の通知の転送）

- 通知には `setLocalOnly(true)` を付け、他の端末（Wear OS など）への転送を抑える。すべての転送のアプリが守る保証はない。
- このため、通知の内容は、転送されても D1〜D3 を含まないものに限ることで守る。状態・経過時間・進み具合が他の端末へ転送されうることは、残る危険として受け入れる。

#### SEC-PLT-08 の詳細（Flutter での指定の方法）

- Flutter 3.50.4 には、画面の要素ごとにこの指定をする手段がない（[requirements.md](requirements.md) §11.4）。Flutter の画面を載せる View 全体に指定する方法を候補とする。
- その指定が、View の中の Flutter の要素まで効くかは確かめていない（[requirements.md](requirements.md) §11.8）。効かない場合は、残る危険として扱うかをオーナーに確認する。

#### SEC-PLT-09 の詳細（止めるもの）

| 対象 | Flutter の既定の動作 | 要件 |
| --- | --- | --- |
| 文字を選んだときのメニュー | 「共有」（両 OS）、「調べる」「Web を検索」に当たる項目（iOS）、他のアプリが提供する文字の処理（Android）を出す | 切り取り・コピー・貼り付け・すべて選択だけを出す。Android のマニフェストから、文字の処理のアプリを探す宣言（`PROCESS_TEXT` の `<queries>`）を除く |
| 画面の状態の復元 | 復元用の ID を付けた要素の状態を、OS に預ける | D1〜D3 を持つ要素に復元用の ID を付けない。復元に要る値は、自分の保存先から読み直す |
| 自動入力 | Android では、入力欄が自動入力の対象になる | すべての入力欄で `autofillHints` を `null` にする |

これらの指定とキーボードの学習の無効化（SEC-PLT-06）を漏らさないように、入力欄は 1 つの型を通して作る（§10.1 の no_raw_text_field）。

## 7. プライバシーと同意（PRV）

| ID | 要件 | 対象 | フェーズ | 作り込み / 検証 | MASVS |
| --- | --- | --- | --- | --- | --- |
| SEC-PRV-01 | マイクの権限を求める前に、アプリ内で用途を具体的に説明する。例文:「会議を録音し、この端末の中だけで文字起こしするためにマイクを使用します。音声は端末の外へ送信されません。」通知の権限（FR-INT-07）も同様に説明する。iOS では、OS のダイアログに出る用途の文（`NSMicrophoneUsageDescription`。音声認識の用途の文が要る API を使う場合はそれも）も同じ意味にする | 共通 | MVP | 基本設計（画面）・実装 / UI（TST-INT-06・10）、レビュー | PRIVACY |
| SEC-PRV-02 | 録音は同意の確認（FR-CNS-01）の後にだけ始める。録音していない間はマイクを開かない。録音中であることを画面で常に示す。アプリの外での表示は NFR-UX-03 による | 共通 | MVP | 基本設計（録音・画面）・実装 / UI、実機（TST-DEV-12） | PRIVACY |
| SEC-PRV-03 | 使う権限と申告を許可リストで管理し、**プラグインが足すものを含めた** release ビルドの成果物と CI で照合する。iOS: プライバシーマニフェスト（収集するデータなし・トラッキングなし・理由の申告が要る API の理由コード）と、`Info.plist` の用途の文と capability。Android: マージ後のマニフェストの権限。候補と確定の時期は下の詳細による | 共通 | MVP | 詳細設計・実装 / CI（TST-SEC-03） | PRIVACY |
| SEC-PRV-04 | 初回の説明（FR-CNS-03）で、端末内で処理すること・保存の場所・バックアップから除外するよう設定していること（結果は保証されない。SEC-DAT-03 の詳細）・書き出したファイルは利用者の責任で扱うことを説明する | 共通 | MVP | 基本設計（画面）・実装 / UI、実機（TST-DEV-13）、レビュー | PRIVACY |

#### SEC-PRV-03 の詳細（許可リストの候補）

- iOS: マイクの用途の文、Background Modes の `audio`、文字起こしの継続に使う仕組みの識別子（OQ-03）。理由コードは、iOS 版の申告（ファイルの日時・ディスクの空き容量・`UserDefaults`）を出発点にし、Flutter エンジンとプラグインの申告も合わせて確かめる。
- Android: RECORD_AUDIO・FOREGROUND_SERVICE・FOREGROUND_SERVICE_MICROPHONE・POST_NOTIFICATIONS。結論に応じて、POST_PROMOTED_NOTIFICATIONS（OQ-04）・文字起こし用のフォアグラウンドサービスの権限（OQ-03）・HIDE_OVERLAY_WINDOWS（SEC-APP-05）などを足す。
- 確定は詳細設計で行う。App Store と Google Play へのデータの扱いの申告は、ストアで配布しないため対象外とする（UD-02）。

## 8. 入力の検証・完全性・AI・鍵（INP・INT・AI・KEY）

| ID | 要件 | 対象 | フェーズ | 作り込み / 検証 | MASVS |
| --- | --- | --- | --- | --- | --- |
| SEC-INP-01 | タイトルなどの入力は、長さと文字を検証する。入力の値をファイルのパスに使わない（パスは `meetingId`（UUID）と連番だけで作る） | 共通 | MVP | 実装 / 単体（TST-SEC-06） | CODE |
| SEC-INP-02 | 書き出しのファイル名にタイトルを使う場合は、パスの区切り・制御文字・先頭のドット・予約された名前を除き、長さを制限する | 共通 | MVP | 実装 / 単体（TST-SEC-06） | CODE |
| SEC-INP-03 | 永続化したメタデータと `meeting.json` は外部の入力として、型と範囲を検証して読む（壊れたデータでクラッシュしない）。型や null を断定する書き方（Dart の `!` と `as`、Swift の `!`・`as!`・`try!`、Kotlin の `!!` と `as`）で読まない | 共通 | MVP | 実装 / 単体（TST-RCV-04）、静的解析（force_unwrapping・force_cast） | CODE |
| SEC-INP-04 | ネイティブ境界を越えた値は、受け取る側で型と範囲を検証する。ファイルは会議 ID・連番などの識別子で指定し、任意のパスを渡してファイルを操作できる呼び出しを作らない。境界の失敗は型付きのエラーで返し、そのメッセージに D1〜D3 と絶対パスを含めない | 共通 | MVP | 詳細設計・実装 / 単体（TST-SEC-16）、静的解析（no_untyped_channel） | CODE |
| SEC-INT-01 | Chunk の SHA-256 を保存のときに記録し、確定のとき・文字起こしで認識に渡す直前（FR-STT-01）・書き出しのときに検証する。一致しなければ改ざん・破損として記録し、黙って上書きしない。想定する脅威は、記憶域の破損・書き込みの中断・不具合・サンドボックスの外からの変更とする（root 化・脱獄や OS の侵害は対象外。広げる場合は、OS が守る鍵による HMAC を SEC-SUP-06 と合わせて検討する） | 共通 | MVP | 詳細設計・実装 / 単体（TST-FIN-02）、結合（TST-STT-01） | CODE、CRYPTO |
| SEC-INT-02 | WAV のヘッダは読むときに検証し、不正なファイルは文字起こしに渡さず、`INVALID_AUDIO` として記録する（削除しない） | 共通 | MVP | 実装 / 単体（TST-AUD-01、TST-FIN-02）、結合（TST-RCV-02） | CODE |
| SEC-INT-03 | 確定文字起こしの版のファイル（`transcript/v{版}.json`）の SHA-256 を保存のときに記録し、読み込みのときと書き出しの前に照合する。一致しない版と記録のない版は、表示・書き出し・統合・再試行・要約に使わない。表示と回復の扱いは下の詳細による | 共通 | MVP | 詳細設計・実装 / 単体（TST-SEC-11） | CODE、CRYPTO |
| SEC-AI-01 | LLM に道具（Tool calling）を持たせず、データを変える経路を与えない | 共通 | P2 | P2 の基本設計・実装 / 単体（TST-SUM-04） | CODE |
| SEC-AI-02 | 文字起こしはデータとして区切りを明示してプロンプトに入れる。出力はスキーマで検証し、`sourceSegmentIds` が実在することを確かめる。検証を通らない項目は `rejected` に入れる（FR-SUM-03） | 共通 | P2 | P2 の基本設計・実装 / 単体（TST-SUM-01・04） | CODE |
| SEC-AI-03 | AI の出力はプレーンテキストとして表示し、リンクやマークアップを解釈しない | 共通 | P2 | P2 の実装 / UI、レビュー | PLATFORM |
| SEC-KEY-01 | 将来の秘密情報（PC 版との連携のトークンなど）は、OS の鍵の保管庫で守る。iOS: Keychain（他の端末へ移らない属性を使う）。Android: Android Keystore（取り出せない鍵。使えれば StrongBox）。ソース・設定・ログに置かない | 共通 | P3 | P3 の設計 / レビュー | STORAGE、CRYPTO |
| SEC-KEY-02 | 署名の鍵と証明書をリポジトリとログに置かない（Android の `*.jks`・`*.keystore`・`key.properties` など、iOS の証明書・秘密鍵・プロビジョニングプロファイル）。Android のリリースの鍵は、リポジトリの外で利用者が保管し、バックアップする。鍵を失うと上書きで更新できず、データを失う（CON-09）ことを開発環境の文書に明記する。**Flutter のひな形は release ビルドをデバッグ用の鍵で署名するので、最初の実録音の前にリリースの鍵へ替える** | 共通 | MVP | 詳細設計（開発環境）・実装 / CI（TST-CI-04、TST-SEC-03） | CODE |

#### SEC-INT-03 の詳細（表示と回復）

- 表示には、照合に通る版のうち最も新しい版を使う。それより新しい版が使えなければ、その版番号と理由（ハッシュ不一致・記録なし）を併せて示す。再文字起こしの間も同じ（FR-STT-05）。
- 照合に通る版がなければ本文を表示せず、理由と、再文字起こしで回復できることを示す。
- 使えない版のファイルとハッシュを、上書き・削除・再計算で書き換えない。再文字起こしで新しい版を作って回復する。例外は、利用者が確認した会議の削除（SEC-DAT-05）で会議ごと消す場合だけとする。
- ハッシュは、メタデータの DB の外の記録にも残し、DB を作り直したときに復元する。

## 9. サプライチェーン・開発環境（SUP）

| ID | 要件 | 対象 | フェーズ | 作り込み / 検証 | MASVS |
| --- | --- | --- | --- | --- | --- |
| SEC-SUP-01 | すべての依存（ライブラリ・開発ツール・モデル・Flutter SDK）の版を固定し、更新は PR で差分を見る。固定の方法は下の詳細による | 共通 | MVP | 詳細設計（開発環境）・実装 / CI（TST-CI-05） | CODE |
| SEC-SUP-02 | 依存を足す前に、ライセンス（許可するのは MIT・Apache-2.0・BSD 系。ほかはオーナーの確認）・有償の要素・通信の有無・保守の状況を確かめ、台帳に記録する（[dependencies-and-costs.md](dependencies-and-costs.md) §4） | 共通 | MVP | 依存の追加時 / CI（TST-CI-05）、レビュー | CODE |
| SEC-SUP-03 | 秘密情報の検出（gitleaks）をコミットの前と CI で実行する | 共通 | MVP | 実装 / CI（TST-CI-04） | CODE |
| SEC-SUP-04 | `.gitignore` で、録音データ・ビルドの成果物・開発機ごとの設定（`local.properties`・`xcuserdata` など）・鍵・`.env` を除外し、それらが追跡されていないことも検査する | 共通 | MVP | 実装 / CI（TST-CI-04） | CODE |
| SEC-SUP-05 | 実機で録音した試験データをリポジトリに入れない。試験の記録は様式の項目だけとし、音声と書き起こしの本文は残さない（[test-requirements.md](test-requirements.md) §3.8） | 共通 | MVP | 試験 / CI（TST-CI-04）、レビュー | PRIVACY |
| SEC-SUP-06 | 改ざんや root 化・脱獄の検知は、個人の利用（UD-02）では対象外とする。配布の範囲を広げるときに評価し直す | 共通 | P3 | 配布の範囲を広げるとき / 対象外 | RESILIENCE |
| SEC-SUP-07 | 依存の取得元を、下の詳細に示す公式のものに限る。ビルドの情報を外部へ送るもの（Gradle のビルドスキャン・Develocity・テレメトリのプラグイン）を使わない（COST-09） | 共通 | MVP | 詳細設計（開発環境）・実装 / CI（TST-CI-05）、レビュー | CODE |
| SEC-SUP-08 | プラグインを足す前と版を上げるときに、ネイティブ側の中身を検査する。検査の項目は下の詳細による。検査した結果は台帳に記録する | 共通 | MVP | 依存の追加時 / CI（TST-SEC-03、TST-CI-05）、レビュー | CODE、PRIVACY |
| SEC-SUP-09 | 開発の道具による利用状況の送信を止めてから使う（Flutter と Dart のツールは既定で送る。`flutter --disable-analytics` で止める）。CI と開発環境の手順に含める | 共通 | MVP | 詳細設計（開発環境） / CI（TST-CI-05）、レビュー | PRIVACY |

#### SEC-SUP-01 の詳細（固定の方法）

| 区分 | 固定の方法 |
| --- | --- |
| Flutter SDK（Dart を含む） | 版をリポジトリに記録し、違う版ではビルドと検査を失敗させる |
| Dart のパッケージ | `pubspec.lock` をコミットし、CI では `--enforce-lockfile` を付けて取得する |
| iOS のネイティブの依存 | Swift Package Manager の `Package.resolved` をコミットする |
| Android のネイティブの依存 | 確定した版を書く（`+`・SNAPSHOT は禁止）。依存のロックと検証メタデータ（SHA-256）をコミットし、Gradle wrapper の `distributionSha256Sum` を設定する |
| 開発ツール | 版・取得元・SHA-256 を [dependencies-and-costs.md](dependencies-and-costs.md) §3 と `tools/versions` に記録し、導入のスクリプトで再現・照合する |
| モデル | 版・取得元・SHA-256 を記録し、検証してから使う（SEC-NET-04） |

#### SEC-SUP-07 の詳細（許可する取得元）

| 対象 | 許可する取得元 |
| --- | --- |
| Dart のパッケージ | pub.dev だけ。Git やほかのサーバーから取得する依存は、オーナーの確認を要する |
| Android の依存 | `google()`・`mavenCentral()`・Flutter エンジンの公式の取得元（`https://storage.googleapis.com/download.flutter.io`。Flutter の Gradle プラグインが自動で足す） |
| Android のビルドのプラグイン | 上の 2 つに加えて `gradlePluginPortal()`（Flutter のひな形が使う）。使わずに済むかは基本設計で確かめる |
| iOS の依存 | Swift Package Manager で、許可リストに書いた公式のリポジトリだけ |
| Flutter SDK | 公式の配布（docs.flutter.dev が案内するもの） |

- 取得元を差し替える環境変数（`PUB_HOSTED_URL`・`FLUTTER_STORAGE_BASE_URL`）を設定しない。CI で、設定されていないことを確かめる。
- プラグインが自分のビルド設定で取得元を足していないことも確かめる（SEC-SUP-08）。
- Android 版は取得元を `google()` と `mavenCentral()` の 2 つに限っていたが、Flutter ではエンジンの取得元が要るため、そのままでは満たせない。ここで広げた。

#### SEC-SUP-08 の詳細（プラグインの検査の項目）

1. **ネイティブの依存**: 引き込む AndroidX・Maven の依存と Swift のパッケージ。間接的なものを含む。
2. **権限とコンポーネント**: 足される Android の権限・Service・Receiver・Provider・`<queries>`、iOS の用途の文・capability・プライバシーマニフェスト。
3. **通信**: 解析・診断・自動の取得がないか（SEC-NET-06）。
4. **ビルド時の処理**: ビルドフックやビルドのスクリプトが、バイナリの取得やコードの実行をしないか。する場合は、取得元とハッシュを確かめる。
5. **iOS の取り込み方**: Swift Package Manager に対応しているか。CocoaPods のレジストリは 2026-12-02 から読み取り専用なので、対応していないものは原則として採らない。

## 10. 実装時のガードレール

### 10.1 静的解析とビルドの成果物の検査で禁止するもの

本番のコードで次のものを禁止する。道具は候補（Dart の解析器の規則と独自の規則、SwiftLint、detekt、Android Lint、release ビルドの成果物を読む検査のスクリプト）で、確定は開発環境の基本設計で行う。

- 規則の名前は、両版との対応を追えるよう同じ名前を使う。Flutter 版で足した規則はその旨を書く。
- 各規則は、言語ごとの違反例・正常例・例外の場所の例で試験する（TST-CI-03）。規則を足す・変えるときは、例も同じ作業で直す。
- 「例外の場所」は、その規則の対象を使ってよい唯一のファイル（言語ごとに 1 つ）、またはテストのコードである。例外の場所を足すときは理由を PR に書く。
- 正規表現などによる規則には、見逃しと誤検出がありうる。規則で検出しきれないものは §10.2 で確かめる。

| 規則 | Dart | Swift | Kotlin | 例外の場所 | 対応する要件 |
| --- | --- | --- | --- | --- | --- |
| no_print_logging | `print(`・`debugPrint(`・`stdout`・`stderr` | `print(`・`NSLog(`・`debugPrint(` | `println(`・`print(`・`System.out`・`System.err`・`printStackTrace(` | なし | SEC-LOG-01 |
| no_direct_logger | `dart:developer` の `log(`、ログのパッケージ | `Logger(`・`os_log(` | `android.util.Log`、Timber などのログのライブラリ | ログの型 | SEC-LOG-01・03 |
| no_raw_error_dump（新規） | `FlutterError.presentError(`・`FlutterError.dumpErrorToConsole(` | — | — | なし | SEC-LOG-03 |
| no_network_api・no_network_import・no_url_content_loading・no_bsd_socket | `HttpClient`・`HttpServer`・`Socket`・`RawSocket`・`SecureSocket`・`ServerSocket`・`RawDatagramSocket`・`WebSocket`・`InternetAddress`、`Image.network`・`NetworkImage`・`NetworkAssetBundle`、通信のパッケージ（`http`・`dio`・`web_socket_channel`・`google_fonts` など） | `URLSession`・`URLRequest`・`NWConnection`・`import Network`・`import CFNetwork`、URL から内容を読む初期化、BSD ソケット | `java.net` のソケットと `URL.openConnection()`・`URL.openStream()`・`URL.readText()`・`URL.readBytes()`、`HttpURLConnection`・`javax.net.*`・`okhttp3`・`io.ktor.client`・`retrofit2`・`DownloadManager`・`ConnectivityManager` | なし。例外は、SEC-NET-04 でオーナーが承認した場合の、P2 のモデルの取得の型だけ | SEC-NET-01・04 |
| no_legacy_speech_recognizer | `speech_to_text` パッケージ | `SFSpeechRecognizer` | `SpeechRecognizer.createSpeechRecognizer(`・`RecognizerIntent.ACTION_WEB_SEARCH`、例外の場所の外での `RecognizerIntent.ACTION_RECOGNIZE_SPEECH`、認識の Activity の起動（例外の場所でも禁止） | 認識のエンジンの型（Kotlin）。端末内の認識の `startListening()` に渡す Intent の action としてだけ `ACTION_RECOGNIZE_SPEECH` を使ってよい | SEC-NET-01、FR-STT-01 |
| no_private_cloud_model | `firebase_ai`・`google_generative_ai` などのパッケージ | `PrivateCloudComputeLanguageModel` | `com.google.firebase.ai`・`com.google.firebase.vertexai`・`com.google.ai.client.generativeai`・`com.google.genai` | なし | SEC-NET-02 |
| no_empty_catch | 空の `catch`、エラーを捨てる `catchError`・`ignore()` | 空の `catch` | 空の `catch`、結果を捨てる `runCatching` | なし | SEC-LOG-04 |
| force_unwrapping・force_cast | 永続化したデータと境界の値を読む型での `!` と `as`。暗黙の `dynamic` からの変換は全体で禁止 | 強制アンラップ・`as!`・`try!` | `!!`・安全でない `as` | テストのコード | SEC-INP-03・04 |
| no_direct_user_defaults | `shared_preferences` パッケージ | `UserDefaults`・`@AppStorage` | `SharedPreferences`・`getSharedPreferences(`・`PreferenceManager`・DataStore | 設定の型 | SEC-DAT-07 |
| no_documents_directory | `getApplicationDocumentsDirectory()`（iOS では `Documents` を返す）・`getExternalStorageDirectory()`・`getDownloadsDirectory()` など | `.documentDirectory` | `getExternalFilesDir(`・`getExternalCacheDir(`・`Environment.getExternalStorage*`・`MediaStore` | なし | SEC-DAT-04 |
| no_direct_directory_access | `Directory(`・`Directory.systemTemp`・`getTemporaryDirectory()`・`getApplicationSupportDirectory()` | `NSTemporaryDirectory`・ディレクトリの直接の作成 | `filesDir`・`cacheDir`・`noBackupFilesDir`・`getDir(`・`File.createTempFile(`・`mkdir(`・`mkdirs(`・`Files.createDirectories(`・`Files.createTempFile(` | 保存ルートの型、テスト支援の一時ディレクトリ | SEC-DAT-01・03 |
| no_direct_pasteboard | `Clipboard.setData(`・`Clipboard.getData(` | `UIPasteboard` | `ClipboardManager` | コピーの型 | SEC-PLT-01 |
| no_text_selection | `SelectableText`・`SelectionArea`・`SelectableRegion` | `.textSelection(` | `SelectionContainer`・`textIsSelectable` | なし | SEC-PLT-01 |
| no_raw_text_field（新規） | `TextField(`・`TextFormField(`・`CupertinoTextField(`・`EditableText(` | — | — | 入力欄の型 | SEC-PLT-06・09 |
| no_share_link | `share_plus` などの共有のパッケージ | `ShareLink`（共有の完了を受け取れないため、例外の場所でも禁止）・`UIActivityViewController` | `Intent.ACTION_CREATE_DOCUMENT`。`Intent.ACTION_SEND`・`Intent.createChooser(`（共有シートを使わないため、例外の場所でも禁止） | 書き出しの型 | SEC-DAT-06 |
| no_mutable_pending_intent（新規） | — | — | `FLAG_MUTABLE`・`PendingIntentCompat`（変更できるかを引数で選べるため）、Android Lint の `UnspecifiedImmutableFlag` を止めるコメントと注釈 | なし | SEC-APP-04 |
| no_webkit | WebView のパッケージ（`webview_flutter` など） | `WKWebView`・`import WebKit` | `android.webkit.WebView`・`androidx.webkit` | なし | SEC-PLT-05 |
| no_spotlight_user_activity | ショートカットのパッケージ（`quick_actions` など） | `CoreSpotlight`・`NSUserActivity`・`import AppIntents` | `ShortcutManager`・`ShortcutManagerCompat`・AppSearch・AppFunctions・Slice | なし | SEC-PLT-02 |
| no_direct_clock | `DateTime.now()`・`Stopwatch` | `Date()`・`Date.now`・`ContinuousClock`・`SuspendingClock`・`DispatchTime.now()` | `System.currentTimeMillis()`・`System.nanoTime()`・`SystemClock.*`・`Instant.now()`・`LocalDateTime.now()`・`Date()`・`Clock.system*`・`TimeSource.Monotonic` | 注入する本番の実装（SystemDependencies） | FR-REC-04、TST-GEN-01・07 |
| no_direct_uuid | `uuid` パッケージの直接の使用 | `UUID()` | `UUID.randomUUID()`・`Uuid.random()` | SystemDependencies、テスト支援 | TST-GEN-04・07 |
| no_direct_sleep_timer | `sleep(`。`Timer`・`Future.delayed(` は、テストで仮想時間（`fake_async`）で進められるので使ってよい。録音の時間の計測には使わない | `Task.sleep`・`Timer`・`Thread.sleep`・`asyncAfter` | `Thread.sleep(`・`Handler.postDelayed(`・`java.util.Timer`・`ScheduledExecutorService`・`CountDownTimer`・`AlarmManager`。コルーチンの `delay` は、注入したディスパッチャーの上なら使ってよい | SystemDependencies | TST-GEN-01 |
| no_direct_random | `Random()`・`Random.secure()`・引数のない `shuffle()` | `.random(in:)`・`SystemRandomNumberGenerator`・`shuffled()` | `kotlin.random.Random` の既定の乱数・`java.util.Random`・`Math.random()`・`SecureRandom`・引数のない `shuffled()`・`random()` | SystemDependencies | TST-GEN-07 |
| no_untyped_channel（新規） | `MethodChannel`・`EventChannel`・`BasicMessageChannel` | `FlutterMethodChannel`・`FlutterEventChannel`・`FlutterBasicMessageChannel` | `MethodChannel`・`EventChannel`・`BasicMessageChannel` | 型付きの定義から生成したコード | NFR-MNT-06、SEC-INP-04 |
| no_global_scope（Android 版から） | — | — | `GlobalScope` | なし | NFR-MNT-01 |
| no_direct_dispatchers（Android 版から） | — | — | `Dispatchers.*` の直接の参照 | SystemDependencies、テストのコード | NFR-MNT-02、TST-GEN-01 |
| no_run_blocking（Android 版から） | — | — | 本番のコードの `runBlocking` | テストのコード | NFR-MNT-01、TST-GEN-01 |

release ビルドの成果物では、次のものを検出したら失敗とする（TST-SEC-03・12）。

| 成果物 | 検出するもの | 対応する要件 |
| --- | --- | --- |
| Android のマージ後のマニフェスト | 許可リストにない権限（INTERNET など）、`allowBackup` が `"false"` でないこと（書かれていない場合を含む）、`dataExtractionRules` の欠落、`usesCleartextTraffic` が `"false"` でないこと（書かれていない場合を含む）、`debuggable="true"`、ランチャー以外の `exported="true"` と intent-filter、`PROCESS_TEXT` の `<queries>`、ディープリンクの処理が無効になっていないこと、`requestLegacyExternalStorage`、`sharedUserId`、公開した ContentProvider | SEC-NET-01・05、SEC-DAT-03・04、SEC-APP-03・04、SEC-PLT-04・09、SEC-PRV-03 |
| 上のマニフェストが参照する `dataExtractionRules` の XML | `<cloud-backup>` と `<device-transfer>` のどちらかの節がないこと、どちらかの節に、全体を除外していないドメイン（`root`・`file`・`database`・`sharedpref`・`external`・`device_root`・`device_file`・`device_database`・`device_sharedpref`）か `<include>` があること、参照先を読めないこと | SEC-DAT-03 |
| 上のマニフェストが参照する Network Security Config の XML | マニフェストに参照がないこと、`<base-config>` か `<domain-config>`（入れ子を含む）の、平文の通信の許可（`cleartextTrafficPermitted="true"`）と利用者が追加した CA の許可（`<certificates src="user">`）、localhost（`localhost`・`ip6-localhost`・`127.0.0.1`・`[::1]`）のどれかへの実効の設定が平文の通信を禁じていないこと（当たる設定が書かれていなければ、暗黙の設定で許されるとみなす）、参照先を読めないこと | SEC-NET-05 |
| Android の release ビルドの署名 | デバッグ用の鍵による署名 | SEC-KEY-02、CON-09 |
| iOS の `Info.plist`・entitlements | ATS の例外、`UIFileSharingEnabled`・`LSSupportsOpeningDocumentsInPlace`、許可リストにない用途の文・capability・URL スキーム、ローカルネットワークの宣言（開発の道具のもの）、ディープリンクの処理が無効になっていないこと | SEC-NET-05、SEC-DAT-04、SEC-APP-03、SEC-PLT-04、SEC-PRV-03 |
| iOS のプライバシーマニフェスト | 収集するデータ・トラッキングの申告、許可リストにない理由コード（プラグインのものを含む） | SEC-PRV-03 |

参照先の XML の中身まで調べる理由は次のとおり（2026-12-30 に公式の文書で確認）。

- `dataExtractionRules` に節がない方式は、ほぼすべてのデータが対象になる。`allowBackup="false"` でも、端末間の移行が止まらない機種がある（<https://developer.android.com/identity/data/autobackup>）。このため、この検査に通っても、実機での復元と端末間の移行の両方の確認（TST-DEV-08）は省けない。
- Network Security Config があると、`usesCleartextTraffic` の指定は無視される（<https://developer.android.com/guide/topics/manifest/application-element>）。
- API 37 以上では、localhost に当たる設定がないと、平文の通信を許す暗黙の設定が入る（<https://developer.android.com/privacy-and-security/security-config>。2027-01-02 確認）。`usesCleartextTraffic="false"` だけでは、localhost への平文を禁じたことを示せない。

### 10.2 PR のセキュリティチェックリスト

PR ごとに次を確かめ、PR の説明に結果を書く（[test-requirements.md](test-requirements.md) §6）。

1. 新しい通信・依存・OS の機能（共有・検索・アシスタント・クリップボード・通知など）を足したか。足したなら、該当する SEC を**両 OS で**満たすか。
2. 新しいファイルやディレクトリは、保存ルートの型を通して作っているか。
3. ログと、例外やエラーの文言に、D1〜D3 を出していないか。
4. 外部の入力（永続化したデータ・ファイル・利用者の入力・OS からの通知の値・Intent・ネイティブ境界を越えた値）を、検証してから使っているか。
5. エラーを握りつぶしていないか。エラーの表示で「録音は無事か」が伝わるか（NFR-UX-04）。
6. 会議の削除で、新しく足したデータも消えるか（SEC-DAT-05）。
7. 費用が発生する要素を足していないか（[dependencies-and-costs.md](dependencies-and-costs.md) §1）。
8. 新しい権限・コンポーネント・用途の文を足したか。足したなら、許可リストと文書を更新したか（SEC-PRV-03、SEC-APP-04）。
9. 実データを入れるビルドの設定（ビルドの種類・アプリ ID・署名）を変えていないか（CON-09、SEC-APP-03）。
10. プラグインを足した・版を上げたか。したなら、ネイティブ側の中身を検査したか（SEC-SUP-08）。
11. ネイティブ境界に受け渡しを足したか。足したなら、音声データを Dart 側へ流していないか（NFR-PRF-05）。値を検証しているか（SEC-INP-04）。
12. 入力欄を足したか。足したなら、入力欄の型を通しているか（SEC-PLT-06・09）。

## 11. OWASP MASVS v2 対応表

§3〜§9 の各行の MASVS の列から作る。行の MASVS の列とこの表は一致させる（行を変えたら同じ作業でこの表も直す）。

| MASVS 分類 | 本書の要件 | 備考 |
| --- | --- | --- |
| STORAGE | SEC-DAT-01〜07、SEC-LOG-01〜03、SEC-APP-03、SEC-KEY-01 | ロック中の録音と、保存データの保護の両立（iOS は OQ-10、Android は UD-11） |
| CRYPTO | SEC-DAT-08、SEC-INT-01・03、SEC-KEY-01 | アプリ独自の暗号化は MVP ではしない。P2 で再評価する |
| AUTH | SEC-APP-02 | アカウントはない。アプリのロックだけ |
| NETWORK | SEC-NET-01・04・05 | 通信しないことが基本 |
| PLATFORM | SEC-DAT-06、SEC-APP-01・04・05、SEC-PLT-01〜09、SEC-AI-03 | OS の機能・他のアプリを通じた流出の防止 |
| CODE | SEC-NET-06、SEC-LOG-04、SEC-APP-03、SEC-INP-01〜04、SEC-INT-01〜03、SEC-AI-01・02、SEC-KEY-02、SEC-SUP-01〜04・07・08 | 依存の管理と入力の検証 |
| RESILIENCE | SEC-SUP-06 | 個人の利用では対象外 |
| PRIVACY | SEC-NET-01〜03・06、SEC-DAT-03、SEC-LOG-02・05、SEC-PLT-01・02・07〜09、SEC-PRV-01〜04、SEC-SUP-05・08・09 | 同意の確認と端末内での処理 |
