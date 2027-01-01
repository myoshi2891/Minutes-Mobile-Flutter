# MinutesMobile Flutter 版 基本設計書

| 項目 | 内容 |
| --- | --- |
| 版 | 1.0（初版） |
| 作成日 | 2026-12-30 |
| 範囲 | MVP の 7 文書（UD-17）。P2・P3 は、つなぐ場所だけを [architecture.md](architecture.md) §14 に置く |
| 参照元 | iOS 版・Android 版の `docs/02-basic-design/`、P1、P2。参照時点は [../README.md](../README.md) §1 |
| 関連文書 | [要件定義書](../01-requirements/requirements.md)・[セキュリティ要件](../01-requirements/security-requirements.md)・[テスト要件](../01-requirements/test-requirements.md)・[依存と費用の台帳](../01-requirements/dependencies-and-costs.md) |
| ID 規約 | [../README.md](../README.md) §3 |

要件定義書を受けて、「どう構成するか」を決めた文書である。決定には `BD-<領域>-nn` の ID を付け、理由と退けた案を添えた。実機で確かめるまで分からないことは、各文書の「断定しない事項」に、確かめ方と、だめだった場合の進め方を書いた。

**最初にすることは、設計を左右する試作（§6）である。** オーナーの決定で残っているのは、§5.1 の 6 件である。

---

## 1. 文書一覧

満たす要件: —（索引）

### 1.1 読む順

満たす要件: —（索引）

| 順 | 文書 | 内容 | 決定 |
| --- | --- | --- | --- |
| 1 | [architecture.md](architecture.md) | 全体の構成、データの書き手、Flutter エンジンの寿命、ネイティブ境界、状態と時間の軸 | BD-ARC-01〜17 |
| 2 | [storage.md](storage.md) | ファイルの配置、Chunk の保存、確定、DB、復旧、削除、空き容量、保護 | BD-STO-01〜13 |
| 3 | [recording.md](recording.md) | 音声の入力と変換、開始と停止、割り込みと無音化、背面での継続 | BD-REC-01〜14 |
| 4 | [transcription.md](transcription.md) | 認識のエンジン、使えるかの判定、ジョブ、統合と版、背面での実行 | BD-STT-01〜12 |
| 5 | [export.md](export.md) | 書き出しの種類と手順、アーカイブ、一時ファイル、緊急の書き出し | BD-EXP-01〜08 |
| 6 | [ui.md](ui.md) | 画面と遷移、ロック画面の表示、画面の保護、問題の伝え方 | BD-UI-01〜14 |
| 7 | [dev-environment.md](dev-environment.md) | 版の固定、2 つのアプリと署名、OS ごとの設定、依存、検査、最初の作業 | BD-DEV-01〜12 |

文書の間で共通に使う名前と値は、次の場所だけで決める。ほかの文書と食い違ったら、ここを正とする。

| 決めるもの | 正とする場所 |
| --- | --- |
| 境界の API、状態の名前、データの書き手 | [architecture.md](architecture.md) §5・§7・§9 |
| ファイルの名前と配置、永続データの項目 | [storage.md](storage.md) §2・§3 |
| 保存と空き容量の設計値 | [storage.md](storage.md) §4・§10 |
| 録音の割り込みと空白区間の規則 | [recording.md](recording.md) §7 |
| 文字起こしの失敗の分類と再試行 | [transcription.md](transcription.md) §5.2 |
| 画面の番号（SC）と、問題の伝え方 | [ui.md](ui.md) §2・§8 |
| 製品の版・ライセンス | [依存と費用の台帳](../01-requirements/dependencies-and-costs.md) §3 |

### 1.2 設計の要点

満たす要件: FR-REC-10、FR-FIN-01、NFR-MNT-07、INV-04・10、SEC-NET-01、CON-02

| 要点 | 内容 | 文書 |
| --- | --- | --- |
| 録音はネイティブ側だけで続く | Dart 側は、開始・停止・再開を頼むだけである。画面が破棄されても、Dart で例外が出ても、録音と保存は止まらない | architecture BD-ARC-01 |
| 原本はファイル、DB は索引とジョブの表 | 録音の事実（`meeting.json`）と処理の結果（`processing.json`）を、会議ごとのファイルに置く。DB のうち、会議・Chunk・版の索引は、失ってもファイルから作り直せる。ジョブの表（`processing_jobs`）の試行回数などと、文字起こしの計測値は DB にしかなく、DB を失うと戻らない。ジョブそのものは、結果と、失敗・スキップ（P2）の記録のファイルを見て、足りない分を作り直す | architecture BD-ARC-04・05、storage §3.4 |
| 書き手は 1 つずつ | 会議のファイルを書くのはネイティブ側の 1 つの型、DB を書くのは Dart 側だけとする | architecture BD-ARC-03 |
| 同じ規則は 1 回だけ書く | Dart で 1 回だけ書くのは、確定の判定・復旧の照合・ジョブ・統合・通常の書き出しである。録音の中核（復旧のうち、書きかけの救済を含む）は Swift と Kotlin で 2 つ書き、共通の試験データで一致を確かめる。緊急の書き出しもネイティブ側で行い、ZIP の作り方は OS ごとに違う | architecture BD-ARC-07、recording BD-REC-01、storage §8.1、export §7 |
| 通信しない | アプリ自身は通信の API を使わない。API を呼び出していないことを静的解析で調べ、実機でも通信が 0 件であることを確かめる。Android では、通信の権限がないことも調べる（SEC-NET-01） | architecture BD-ARC-13、dev-environment §6・§8 |
| 開発の操作で録音を消さない | 実データ用のアプリを開発用と分け、導入は上書きだけを行う専用のスクリプトに限る。Flutter の導入の命令は、録音ごとアプリを消しうる | dev-environment BD-DEV-04・05 |

---

## 2. 要件と文書の対応

満たす要件: —（索引。要件 ID ごとの対応は、各文書の冒頭の表と、各節の「満たす要件」にある）

MVP の FR・NFR（86 件）、SEC（48 件）、INV、CON のすべてを、どれかの文書で扱っている（2026-12-30 に機械で確かめた）。

| 要件の群 | 主に満たす場所 | 関係する場所 |
| --- | --- | --- |
| FR-CNS（同意・初回の説明） | ui §4.1・4.2、recording §4.1 | storage §3.1 |
| FR-REC（録音） | recording §2〜6・8・9 | architecture §5・6・9・10、storage §3・4、ui §4.3・6 |
| FR-INT（割り込み・権限） | recording §7・9 | storage §3.1・8.1、ui §4.1〜4.3・4.7・6 |
| FR-SAV（保存） | storage §2〜5・10 | ui §4.3・4.5・8 |
| FR-FIN（確定） | storage §6 | architecture §9、recording §4.2、ui §4.5、export §2 |
| FR-RCV（復旧） | storage §8 | architecture §6、transcription §5.3・9、ui §4.8 |
| FR-STT（文字起こし） | transcription §2〜9 | ui §4.4・4.7 |
| FR-TRV（表示と再生） | ui §4.4・5、transcription §6.2・7 | architecture §10、recording §7.4、export §8 |
| FR-MTG（会議の管理） | ui §4.4、storage §9 | storage §3.2、ui §7.2 |
| FR-EXP（書き出し） | export §2〜8 | ui §4.6 |
| FR-SET（設定） | ui §4.7 | storage §11.3・12、recording §9、transcription §8 |
| NFR-REL・CAP（信頼性・容量） | storage §4・10・12、recording §6・9 | transcription §5、ui §4.7 |
| NFR-PRF・PWR（性能・電力） | recording §3・8・10、transcription §8〜10 | architecture §7.2・8、export §3・7、ui §3・4.4 |
| NFR-UX・L10N（使いやすさ・言語） | ui §4・6・8・9 | architecture §6・12、dev-environment §4.1 |
| NFR-MNT（保守性） | architecture §2・4・7・11、dev-environment §2・5・6・9 | recording §2、storage §7 |
| INV-01〜10（不変条件） | architecture §13 | storage §3・7・8、transcription §5 |
| CON-01〜11（制約） | dev-environment §2〜5・10 | architecture §1・13・14 |
| SEC-NET（通信） | architecture §16、dev-environment §4・8.2、transcription §12 | dev-environment §5 |
| SEC-DAT（保存データ） | storage §9・11・14、export §6・10 | dev-environment §4、ui §4.1 |
| SEC-LOG（ログ） | architecture §12・16 | transcription §12、ui §8、dev-environment §6 |
| SEC-APP・PLT（画面・OS の機能） | ui §5〜7・11、dev-environment §3・4 | architecture §16、recording §12 |
| SEC-PRV（プライバシー） | recording §4・12、ui §4.1・4.2 | dev-environment §4・8.2 |
| SEC-INP・INT（入力の検証・完全性） | storage §2〜8・14、export §3〜5・10、transcription §3・6 | architecture §7.2、ui §7.2 |
| SEC-KEY・SUP（鍵・供給網） | dev-environment §3.3・5・7・12 | — |
| TST（試験） | 各文書の「テスト観点」、dev-environment §8・9 | architecture §11・17 |
| P2・P3 の要件 | つなぐ場所だけ: architecture §14 | storage §8.2、transcription §3.5 |

---

## 3. 未解決事項（OQ）の結論

満たす要件: —（索引） ／ 解決: OQ-02〜04・07〜11・13・17・19〜22（OQ-05 は確かめ方まで）

| ID | 結論 | 文書 | 実機での確認 |
| --- | --- | --- | --- |
| OQ-02 | DB は Dart 側だけが書く（UD-18）。版を固定した SQLite を自分でビルドして組み込む。録音中のネイティブ側は、ファイルだけを書く | storage §1・3・7 | — |
| OQ-03 | iOS は継続処理タスク、Android は上限時間のあるフォアグラウンドサービスで続ける。止められたら、前面で続きから進める | transcription §9 | TST-DEV-11 |
| OQ-04 | iOS は、アプリ自身が更新する Live Activity。Android は、録音のサービスの常駐通知（Live Updates は使わない） | ui §6 | TST-DEV-12 |
| OQ-05 | **未解決。** 確かめ方（P-1〜P-7）と、結果ごとの進め方を決めた。詳細設計より先に確かめる | transcription §4.4 | 試作（§6 の 1） |
| OQ-07 | 無圧縮の ZIP を Dart で自作する。渡し方は、iOS が共有シート、Android が保存先を選ぶ画面 | export §1・3・4 | — |
| OQ-08 | 両版の値を引き継ぐ（予備 200 MB。警告は、開始時に残り 120 分、録音中に 30 分。最上位の警告は 10 分）。Chunk の完成ごとに確かめる | storage §10 | TST-DEV-06 |
| OQ-09 | 約 1 秒ごとに追記し、強制終了での損失を約 1 秒に縮めることを目標にする。要件の上限（30 秒）は、実測するまで変えない | storage §4 | TST-DEV-05 |
| OQ-10 | iOS は、処理中を `completeUntilFirstUserAuthentication`、未完了の作業がなくなった会議を `complete` とする。Android は CE ストレージだけで守る（UD-11） | storage §11 | TST-DEV-03・10 |
| OQ-11 | 無音化の期間は OS の通知で決め、期間の中の扱いは届いたデータで決める。無音化の間は、0 が 10 ms 以上続いた部分だけを捨てる。例外として、Android で Bluetooth の入力を検出している間は、0 でない音声もすべて捨てる | recording §7.2 | TST-INT-08 |
| OQ-13 | 状態の表示と、OS の設定画面への導線だけとする | recording §9 | TST-DEV-14 |
| OQ-17 | Flutter の標準の機能だけで持つ（UD-20） | architecture BD-ARC-15、ui §3 | — |
| OQ-19 | 開発用の ID は、末尾に `.dev` を付けて分ける。値は候補を挙げた。**確定はオーナーが行う**（§5.1） | dev-environment §3.2 | — |
| OQ-20 | Swift と Kotlin の 2 つの実装にする（UD-19）。規則と試験データは 1 つにする | recording §2 | — |
| OQ-21 | MVP の 7 文書と索引を、まとめて作る（UD-17） | 本書 | — |
| OQ-22 | 確かめるまでは、ペアリングした Mac からデータを取り出せるものとして扱う。ペアリングは所有者の Mac だけにする | dev-environment §3.6 | TST-SEC-13 |

OQ-01・12・14 は、要件定義の時点で解決している。OQ-06・15・16・18 は、要件定義書 §12 の時期に扱う。

---

## 4. 両版から変えた点

満たす要件: NFR-MNT-07、FR-FIN-01・02、FR-INT-02・07、SEC-PRV-02、INV-10

30 秒の Chunk、確定の条件、復旧の考え方、再試行、空き容量のしきい値などは、両版の設計を引き継いだ。変えた点のうち、録音・保存・表示のふるまいに関わるものを挙げる。Flutter にしたために変わった構成（エンジンの持ち主、境界、書き手の分担）は、[architecture.md](architecture.md) §2・§13 にある。

| 項目 | 両版 | Flutter 版 | 理由 | 文書 |
| --- | --- | --- | --- | --- |
| 長さの分からない中断が残る会議 | Android 版は自動で確定する | 後に音声があれば自動では確定せず、利用者の承認を待つ | UD-15 | storage §6.1 |
| 入力の取りこぼし | iOS 版は空白区間とする | 両 OS とも欠落区間とし、サンプル番号を進める | 落とした長さが正確に分かる | recording §7.4 |
| 停止で、オーディオセッションを無効にする時点（iOS） | iOS 版は、入力を止めた後、末尾の Chunk の保存を待ってから無効にする（待つ時間に上限がある） | 保存を待たずに無効にする。保存を終えるための背面の実行時間を OS に求める | 停止の順序を Android とそろえる。保存が滞っても、マイクを使う状態を長引かせない（SEC-PRV-02） | recording §4.2 |
| 中断が長引いたときの知らせ（Android） | Android 版は、常駐通知の状態を変えるだけ | 中断が 60 秒続いたら、音の出る別の通知でも 1 回知らせる（iOS 版と同じ時間） | 常駐通知の表示が変わるだけでは、録音が止まっていることに気付きにくい（FR-INT-02） | recording BD-REC-10 |
| 起動時の復旧と、録音の受け付け | Android 版は、確定の再開が終わるまで録音を受け付けない | ネイティブ側の救済が終わったら受け付け、ハッシュの照合と確定は後から進める | 長い会議の照合で、次の録音を待たせない | storage BD-STO-08 |
| 未保存の記録 | iOS 版は `meeting.json` と DB に置き、SHA-256 を持たない | 両 OS とも 1 Chunk 1 ファイルとし（Android 版と同じ）、SHA-256 も持つ | FR-FIN-01 の照合に要る。保存が滞っていても、互いに上書きせずに書ける | storage §3.3 |
| 設定値 | OS の設定の保存先（`UserDefaults`・`SharedPreferences`）に置く | `settings.json` に置き、Dart の 1 つの型だけが扱う | 設定のためのプラグインを入れずに済む | storage BD-STO-12 |
| 録音の計測値 | DB の表に置く | 会議ごとの `metrics.json` に置く。文字起こしの計測値は DB のまま | 録音中のネイティブ側は、DB を使わない（UD-18） | recording §10 |
| 通知の許可を求める時点 | iOS 版は初回の説明 | 録音を始めるとき | FR-INT-07 | recording §4.1、ui §4.2 |
| DB | OS 同梱の SQLite を、OS ごとの実装で使う | 固定した版の SQLite を組み込み、Dart で 1 回だけ書く | UD-18 | storage §7 |
| 会議の状態の正 | DB を先に書き、ファイルを後から合わせる | `processing.json` の置き換えで決め、DB はその写しを持つ | DB を失っても、進み具合を決められる | architecture BD-ARC-05 |
| 例外確定の手順 | 意図の記録・DB・ファイルの 3 段階 | 1 つの命令で一度に行う | 確定の記録が 1 か所になった | storage §6.3 |
| 16 kHz への変換 | iOS 版は OS の変換器が第一候補 | 両 OS で同じ自作の FIR | 同じ試験データで確かめられる | recording §3 |
| 小さなファイルの公開（Android） | ハードリンクが第一候補 | 移動先がないことを確かめてから、名前を変える | Android の規則が、アプリのハードリンクを禁じている | storage BD-STO-06 |
| 失敗区間の再試行の番号 | iOS 版は同じ実行番号のまま | 実行ごとに新しい番号にする | 番号だけで、結果の世代を見分けられる | transcription §7 |
| 重複を調べるときの正規化 | iOS 版は NFKC | 範囲を絞った自作の表 | Dart の標準に NFKC がない | transcription §6.1 |
| 録音中の経過時間 | iOS 版は、中断の間は進めず、再開したときに足す | 録音の開始からの時間を、中断の間も進める（Android 版と同じ） | FR-REC-04。両 OS でそろえる | architecture §10 |
| 録音が止まったときの通知 | iOS 版は理由ごとに文を分ける | 理由を書かず、アプリの中で示す | SEC-PLT-07 は、停止の理由を外に出さない | ui §6.1 |
| Android の画面の保護 | Android 版は最近の画面だけを決め、`FLAG_SECURE` は未決 | `FLAG_SECURE` を常に付け、ほかのアプリの重ね表示も常に隠す | 1 つの指定で、OS の機能による読み取りも止まる | ui §7.1・7.4 |

---

## 5. オーナーの決定と、要件の改定

満たす要件: CON-07・09 ／ 決定: UD-05・21〜23

### 5.1 決まったことと、残っていること

満たす要件: CON-07・09、SEC-SUP-02、SEC-APP-01、SEC-PRV-02

次の 3 件は、2026-12-30 に、本書の初版で勧めたとおりに決まった。

| 事項 | 決定 |
| --- | --- |
| SQLite のライセンス | 組み込んでよい（UD-21）。パブリックドメインで、使用料も利用の条件もない。許可した種類（MIT・Apache-2.0・BSD 系）に当たらないので、承認を受けた |
| Android でアプリの画面を撮れなくなること | 受け入れる（UD-22）。会議の内容を外へ渡す手段は、コピーと書き出しだけになる |
| 要件への提案 | 11 件をすべて採り、要件の文書を改めた（UD-23。§5.2） |

残っているのは、次の 6 件である。

| 事項 | 内容 | 期限 |
| --- | --- | --- |
| アプリ ID の値（OQ-19） | 候補は `app.minutesmobile.recorder`（[dev-environment.md](dev-environment.md) §3.2）。確定した後に変えると別のアプリになり、録音を引き継げない | iOS の実機へ初めて入れる前。遅くとも最初の実録音の前 |
| JDK（Eclipse Temurin 17.0.21.1+2）のライセンス | GPL-2.0（Classpath Exception 付き）で、許可した種類に当たらない（UD-05）。Android のビルドと検査に使う道具で、アプリには組み込まない。費用はかからない（[台帳](../01-requirements/dependencies-and-costs.md) §3.3） | 環境を作る前（[dev-environment.md](dev-environment.md) §10 の 1） |
| Android のファイル入力の確認を、SEC-PRV-02 の例外にするか | 録音していない間に、端末の認識サービスがマイクを短い時間開くことがある。利用者が説明を読んで自分で始めた確認だけに限る（[transcription.md](transcription.md) §4.3）。承認されなければ確認を行わず、共通エンジンを MVP に入れる | 試作の前（P-2 がこの確認を行うため） |
| Android のファイル入力の確認で使う、既知の発話の入力音声と実行方法 | 確認の条件に、既知の発話を認識して本文が空でないことを加えた（[transcription.md](transcription.md) §4.3）。発話の音声をどう用意するかと、確認の中でどう実行するかを選ぶ。決まるまでは「対応」と判定できず、Android の文字起こしは始まらない | 詳細設計の前。試作の P-3 は、OS の音声合成で作った既知の文で行うので、これを待たない |
| Android で、背面の文字起こしを拒まれた場合 | 試作で拒まれると分かったら、①前面にいる間だけ進める、②文字起こしの間もマイク種別のサービスを使う、③共通エンジンを MVP に入れる、から選ぶ（[transcription.md](transcription.md) §4.4） | 試作の後 |
| Android の認識の間に、ほかのアプリの録音で取り消すのを減らすか | 認識サービスがマイクを開いたのか、ほかのアプリの録音かを見分けられないので、新しい録音が現れたら必ず取り消す設計にした（[transcription.md](transcription.md) §4.3）。減らすなら、SEC-PRV-02 の新しい例外になる | 試作の後。決まるまでは必ず取り消す |

新たに費用が発生する項目はなかった。

### 5.2 要件の改定

満たす要件: CON-02、FR-EXP-01、FR-FIN-01、FR-STT-03・09、NFR-PWR-03、SEC-DAT-06、SEC-APP-01・04 ／ 決定: UD-22・23

設計の途中で、要件の文言と合わない点と、足りない点が 11 件見つかった。承認を受けて、要件の文書を次のとおり改めた。

| 対象 | 改めた内容 | 理由 |
| --- | --- | --- |
| SEC-DAT-06 の詳細、TST-SEC-17（Android） | 「保持期間の後に消す」を「書き終えたら直ちに消す。残ったものは次の起動で消す」に改めた。合わせて、FR-EXP-01 の渡し方を保存先を選ぶ画面だけにし、静的解析の規則 `no_share_link` で共有シートをどこでも禁じた | 保持期間は、Android の共有シートを使う前提の規則だった。保存先を選ぶ画面では、書き終えた時点が分かる（BD-EXP-02・03） |
| TST-DEV-15 | エンジンの破棄は、試験用のビルドの仕掛けで起こすと書いた | エンジンをアプリが持つので（BD-ARC-02）、「アクティビティを保持しない」と最近の画面からの削除では、エンジンが残る。iOS には、確実に起こす方法が見つからない（BD-REC-14） |
| TST-DEV-16（新設） | 上書きと、iOS で署名が失効した後の入れ直しで、会議・設定・DB・文字起こしが残ることを確かめる試験を足した | CON-02 が前提にしているのに、確かめる試験がなかった |
| CON-02 | 実データ用のアプリに、Flutter の導入と実行のコマンド（`flutter install`・`flutter run`）を使わないことを足した | どちらも、録音ごとアプリを消しうる（[dev-environment.md](dev-environment.md) §1.1） |
| FR-STT-03 の詳細の 1・3 | 重ねる条件と、重ねなかった理由の一覧に、エンジンが語の時刻を返さない場合（`engine_no_timing`）を足した。TST-STT-08 にも足した | 時刻がないと、重ねた部分の結果を捨てられない（BD-STT-09） |
| FR-STT-09（iOS） | 「言語アセットの識別子」を「OS のビルド番号」に改めた | 言語アセットの識別子や版を取る API が見当たらない（[transcription.md](transcription.md) §3.1） |
| FR-FIN-01 の詳細の 4 | 「長さの分からない中断」を「長さが分からず、その後に音声がある中断」と明記した。TST-FIN-02 も同じに改めた | 後に音声がなければ、時刻が不正確になる音声がない（BD-STO-13）。FR-FIN-02 の詳細の 5 とも合う |
| NFR-PWR-03 | Android の候補から WorkManager を外した。INV-04 と要件定義書 §8 の例も改めた | 通信の状態を調べる権限が入り、SEC-NET-01 と合わない（BD-STT-10） |
| SEC-APP-04（Android） | 暗黙の Intent を使ってよい対象（書き出しと、ファイルの選択）に、「OS の設定画面を開く」を足した | FR-INT-06・08 と FR-SET-05 が求める設定画面への導線は、暗黙の Intent で開く（[Android の `Settings` の説明](https://developer.android.com/reference/android/provider/Settings)）。元の文言のままでは、両方を満たせなかった |
| TST-SEC-09（Android） | 保存先を選ぶ画面が、最近の画面にタイトルを写さないことを足した | OS の画面なので、`FLAG_SECURE` が効かない（[ui.md](ui.md) §10） |
| TST-DEV-10（Android） | 「ロックの間も文字起こしが続く」の条件を、試作（P-5）の結果で見直すと書いた | 認識サービスが、背面の要求を拒む見込みがある（[transcription.md](transcription.md) §1.1） |

UD-22 に合わせて、SEC-APP-01 とその詳細、TST-SEC-09 の①に、`FLAG_SECURE` を常に付けることも書いた。

**足さなかったもの**: iOS の署名の期限が近いことを、アプリの中で知らせる機能。期限はアプリの中のファイルから読めるが、その形式は公開された仕様ではなく、製品で頼らないよう案内されている（[dev-environment.md](dev-environment.md) §1.1）。代わりに、導入のスクリプトが期限の日を示す（同 §3.4）。

### 5.3 残る危険のうち、今回はっきりしたもの

満たす要件: SEC-PLT-01・06・08、SEC-APP-03、SEC-DAT-01、CON-02

| 危険 | 扱い |
| --- | --- |
| 入力欄で、OS かキーボードが直接行うコピー（iOS の 3 本指の操作、Android のキーボードのコピーなど）は、有効期限と印を付けられない | MVP の入力欄はタイトルだけである（[ui.md](ui.md) §7.3） |
| iOS のデータを、ペアリングした Mac から取り出せる可能性がある | ペアリングは所有者の Mac だけにする（OQ-22） |
| Android の `createOnDeviceSpeechRecognizer()` が、開発中の OS の版で非推奨と示されている | targetSdk を上げる前に確かめ、使えなくなるなら共通エンジンに替える（BD-STT-03） |
| Personal Team で 1 台に入れられるのは 3 個までで、実データ用と開発用で 2 個を使う | ネイティブの iOS 版を同じ端末に残すと、上限に達しうる（[dev-environment.md](dev-environment.md) §3.5） |
| 追記していない音声・未保存の Chunk・記録も残せなかった喪失 | 要件どおり、未保存の Chunk の件数と警告を、アプリが終了する前に画面に示す。記録を残せない間に終了すると、終了の後は喪失を検出できず、件数を示せないことがある（[storage.md](storage.md) §4・§5） |

---

## 6. 詳細設計へ進む前に

満たす要件: NFR-MNT-04、CON-08〜10

**試作を先に行う。** 結果で設計や MVP の範囲が変わりうるものから、次の順で確かめる。手順と、だめだった場合の進め方は、右の文書にある。

| 順 | 確かめること | 変わりうるもの | 文書 |
| --- | --- | --- | --- |
| 1 | 手元の Android が、日本語のファイル認識に対応するか（OQ-05） | 共通エンジンが MVP に入る | transcription §4.4 |
| 2 | Android で、画面とエンジンを破棄しても録音が続くか | 録音のプロセスを分ける案に戻る | architecture §15 |
| 3 | iOS の Live Activity と継続処理タスクが、Personal Team で動くか | ロック画面の表示と、背面の文字起こしがなくなる | ui §10、transcription §11 |
| 4 | 上書きと、失効した後の入れ直しで、データが残るかの予備の確認。結果を TST-DEV-16 の合格として扱わない。TST-DEV-16 は製品の開発用のアプリで行い、合格してから実際の会議を録音する | 実際の会議を録音できず、導入の方法（CON-02）から見直す | dev-environment §3.7・10・11 |

- 詳細設計は、基本設計の各文書に 1 対 1 で対応させる。扱う内容は、各文書の「詳細設計への申し送り」にある。
- 実装の最初の作業は、環境・設定・検査である（[dev-environment.md](dev-environment.md) §10）。機能のコードは、検査が動いてから書く。
- 実機の結果が出たら、同じ作業で該当する決定を確定するか改め、要件定義書 §11・§12 と本書 §3 も直す。
