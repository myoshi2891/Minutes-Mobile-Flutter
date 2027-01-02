# MinutesMobile Flutter 版 設計文書

MinutesMobile Flutter 版（iPhone と Android スマートフォン向け・端末内完結の議事録アプリ）の設計文書を集約する。要件定義・基本設計・詳細設計の順に番号付きディレクトリへ配置し、すべての設計判断が要件 ID まで逆引きできる状態を保つ。

## 1. 文書一覧

| 区分 | 文書 | 状態 | 概要 |
| --- | --- | --- | --- |
| 要件定義 | [01-requirements/requirements.md](01-requirements/requirements.md) | 初版（2026-12-30） | 目的・スコープ・機能要件（FR）・非機能要件（NFR）・不変条件（INV）・制約（CON）・確認済みの技術情報・未解決事項（OQ）・用語集 |
| 要件定義 | [01-requirements/security-requirements.md](01-requirements/security-requirements.md) | 初版（2026-12-30） | データの分類・脅威・セキュリティとプライバシーの要件（SEC）・静的解析で禁止するもの・OWASP MASVS v2 対応表 |
| 要件定義 | [01-requirements/test-requirements.md](01-requirements/test-requirements.md) | 初版（2026-12-30） | テストの方針・必須の試験シナリオ（TST）・CI のゲート・シミュレーターとエミュレーターの限界・完了の定義 |
| 要件定義 | [01-requirements/dependencies-and-costs.md](01-requirements/dependencies-and-costs.md) | 初版（2026-12-30） | 費用が発生しうる項目（COST）・OS 標準の API・依存とライセンスの台帳・依存を追加する手順 |
| 基本設計 | [02-basic-design/README.md](02-basic-design/README.md) | 初版（2026-12-30） | 索引。要件との対応・未解決事項の結論・両版から変えた点・オーナーの決定と要件の改定・詳細設計の前に行う試作 |
| 基本設計 | [02-basic-design/architecture.md](02-basic-design/architecture.md) | 初版（2026-12-30） | 全体の構成・データの書き手・Flutter エンジンの寿命・ネイティブ境界・状態と時間の軸 |
| 基本設計 | [02-basic-design/storage.md](02-basic-design/storage.md) | 初版（2026-12-30） | ファイルの配置・Chunk の保存・確定・DB・復旧・削除・空き容量・保護 |
| 基本設計 | [02-basic-design/recording.md](02-basic-design/recording.md) | 初版（2026-12-30） | 音声の入力と変換・開始と停止・割り込みと無音化・背面での継続 |
| 基本設計 | [02-basic-design/transcription.md](02-basic-design/transcription.md) | 初版（2026-12-30） | 認識のエンジン・使えるかの判定・ジョブ・統合と版・背面での実行 |
| 基本設計 | [02-basic-design/export.md](02-basic-design/export.md) | 初版（2026-12-30） | 書き出しの種類と手順・アーカイブ・一時ファイル・緊急の書き出し |
| 基本設計 | [02-basic-design/ui.md](02-basic-design/ui.md) | 初版（2026-12-30） | 画面と遷移・ロック画面の表示・画面の保護・問題の伝え方 |
| 基本設計 | [02-basic-design/dev-environment.md](02-basic-design/dev-environment.md) | 初版（2026-12-30） | 版の固定・2 つのアプリと署名・OS ごとの設定・依存・検査・最初の作業 |
| 詳細設計 | `03-detailed-design/` | 未着手 | 型・アルゴリズム・テスト・設定値 |
| 試験記録 | `04-test-records/` | 未着手 | 実機の試験の記録（様式は test-requirements.md §3.8） |

参照元は次の 3 つの別リポジトリで、どれも読み取り専用とする。

| 呼び方 | リポジトリ | 参照時点（どちらも 2026-12-30） | 使い方 |
| --- | --- | --- | --- |
| Minutes（Web 版） | `myoshi2891/Meeting-Minutes-App` の `docs/design-local-phase1.md`・`docs/design-local-phase2.md` | 要件定義・基本設計: main `2606ed5` | 原則と障害耐性の設計の出発点。「P1 §n」「P2 §n」と書く。`archive/` は参照しない |
| iOS 版 | `myoshi2891/Minutes-Mobile` の `docs/` | 要件定義: main `2beb77e`。基本設計: dev `cda2d8c` | iOS 側の要件と設計の参照元。「iOS 版 <ID>」と書く |
| Android 版 | `myoshi2891/Minutes-Mobile-Android` の `docs/` | 要件定義: dev `d56955e`（main `37708bc` に文書の修正を加えたもの）。基本設計: dev `566b831` | Android 側の要件と設計の参照元。「Android 版 <ID>」と書く |

iOS 版と Android 版の両方を指すときは「両版」と書く。

## 2. ディレクトリ規約

| ディレクトリ | 役割 |
| --- | --- |
| `docs/01-requirements/` | 何を満たすか（WHAT）。実装の技術は「候補」までとし、決定は基本設計で行う |
| `docs/02-basic-design/` | どう構成するか。決定には `BD-xxx-nn` の ID を付け、理由と退けた代替案を書く |
| `docs/03-detailed-design/` | どう実装するか（型・アルゴリズム・テストのコード・設定値） |
| `docs/04-test-records/` | 試験の設計・項目書・実機の試験の記録。録音データと書き起こしの本文は置かない（SEC-SUP-05） |

アプリのコードの配置（Dart・Swift・Kotlin・共通の試験データ・検査の道具）は、[02-basic-design/architecture.md](02-basic-design/architecture.md) §4.2 で決めた。

文書の書式:

- ファイル名は英小文字のケバブケース、本文は日本語、図は Mermaid とする。
- コードフェンスには言語を必ず指定する（`text`・`dart`・`swift`・`kotlin`・`mermaid`・`yaml`・`json`・`bash` など）。字下げだけで示すコードブロックは使わない。
- 1 文書は 2,000 行未満とし、超えそうなら機能の単位に分割する。

## 3. 要件 ID 体系

### 3.1 ID の形式

| 形式 | 意味 | 定義する場所 |
| --- | --- | --- |
| `FR-xxx-nn` | 機能要件（xxx は群: CNS・REC・INT・SAV・FIN・RCV・STT・TRV・SUM・NOT・MTG・EXP・SET） | requirements.md §5 |
| `NFR-xxx-nn` | 非機能要件（REL・PRF・CAP・PWR・UX・L10N・MNT） | requirements.md §6 |
| `INV-nn` | 不変条件（Minutes P2 §25 の Invariant 1〜10） | requirements.md §7 |
| `CON-nn` | 制約・前提 | requirements.md §9 |
| `OQ-nn` | 未解決事項 | requirements.md §12 |
| `SEC-xxx-nn` | セキュリティ・プライバシーの要件（NET・DAT・LOG・APP・PLT・PRV・INP・INT・AI・KEY・SUP） | security-requirements.md §3〜§9 |
| `D1`〜`D5`・`T-nn` | データの分類・脅威 | security-requirements.md §1 |
| `TST-xxx-nn` | テストの要件（GEN・AUD・INT・SAV・FIN・RCV・STT・SUM・NOT・SEC・DEV・CI） | test-requirements.md |
| `COST-nn` | 費用が発生しうる項目 | dependencies-and-costs.md §1 |
| `UD-nn` | オーナーの決定 | 本書 §5 |
| `BD-xxx-nn` | 基本設計の決定（xxx は文書: ARC・STO・REC・STT・EXP・UI・DEV） | 各基本設計書の「設計決定」 |
| `NS-nn`・`NS-x-nn`、`NT-nn`・`NT-x-nn` | 設計と実装で必ず確かめる注意点（NS はセキュリティ、NT はテスト。x は文書: S・R・T・E・U・D。x のないものは architecture.md） | 各基本設計書の「セキュリティ」「テスト観点」 |
| `SC-nn` | 画面 | 02-basic-design/ui.md §2 |
| `P-n` | OQ-05 を確かめる試作の項目 | 02-basic-design/transcription.md §4.4 |

### 3.2 規則

- ID は再利用しない。廃止するときは行を残し、「廃止（理由・日付）」と書く。
- **両版から継承した要件は、同じ ID を同じ意味で使う。** Flutter 版で足した要件は、各群の末尾に追番する。例外は §3.6 の 1 件だけである。
- 必須の列を埋める。FR・NFR は対象・フェーズ・出典、CON は対象・出典、SEC は対象・フェーズ・作り込み / 検証・MASVS、TST は対象・対応する要件・レベルとする。
- 基本設計・詳細設計の各節の冒頭に「満たす要件:」として ID を書く。
- テスト名か注釈に要件 ID を含める（TST-GEN-03）。

### 3.3 「対象」の列

1 つのアプリで 2 つの OS を扱うため、要件の表に「対象」の列を置く。

| 値 | 意味 |
| --- | --- |
| 共通 | 両方の OS で満たす。満たす手段が OS で違うときは、本文を「iOS:」「Android:」で書き分ける |
| iOS | iOS だけに当てはまる |
| Android | Android だけに当てはまる |

「共通」の要件は、片方の OS で満たしただけでは完了としない（test-requirements.md §6）。

### 3.4 ID の省略記法

| 記法 | 意味 | 例 |
| --- | --- | --- |
| 範囲「〜」 | 連番の範囲 | `SEC-DAT-01〜07` |
| 並び「・」 | 同じ群の複数の番号 | `SEC-INT-01・03` |
| 群「群」 | 群のすべて | `SEC-INP 群` |

### 3.5 出典の書き方

| 出典 | 書き方 | 例 |
| --- | --- | --- |
| Web 版 Minutes の設計書 | `P1 §n`・`P2 §n`。P2 §25 の不変条件は `Invariant n` | `P1 §3.9` |
| 両版の同じ ID の要件 | `両版`。ID が行の ID と違うときだけ ID も書く | `両版` |
| 片方の版の要件 | `iOS 版`・`Android 版`。ID が違うときは ID も書く | `Android 版 TST-DEV-13` |
| 意味を保って言い換えたもの | 出典に「の読み替え」を添える | `P1 §19 の読み替え` |
| 両版の要件定義書などの節 | `iOS 版 §n`・`Android 版 §n`。文書名を書かないときは、その版の `requirements.md` の節を指す | `Android 版 §11.10.2` |
| 片方の版の要件をもう一方の OS へ広げたもの | 「iOS にも広げる」「Android にも広げる」と書く | `Android 版（iOS にも広げる）` |
| Flutter 版で新たに定めたもの | `新規（Flutter 固有）` | `新規（Flutter 固有）` |
| 公式の文書などで確かめた技術の事実 | `Web 確認（§n）`。n は requirements.md の節 | `Web 確認（§11.3）` |
| オーナーの決定 | `UD-nn` | `UD-03` |

両版の行に書かれたさらに元の出典（Minutes の各文書・SDK のファイルなど）は、両版の文書でたどれる。本プロジェクトでは、要件の意味を理解するのに要るものだけを書く。

### 3.6 両版の番号との対応

FR・NFR・INV・CON・SEC・T・TST の番号は、次の 1 件を除いて両版と同じ意味である。

| 両版の ID | 事情 | Flutter 版の ID |
| --- | --- | --- |
| iOS 版 TST-DEV-13（初回の説明と設定画面の説明） | 両版で同じ番号に別の意味が割り当てられていた | TST-DEV-13 |
| Android 版 TST-DEV-13（省電力の設定ごとの長時間の録音） | 同上 | TST-DEV-14 |

OQ・COST・UD は、両版とは別の番号とする。OQ-01〜15 は、両版の同じ番号と同じ論点を指すようにそろえた。

## 4. 版管理と更新ルール

- 正は Git とする。`dev` で編集し、`main` へは PR で入れる。文書のコミットは `docs(<scope>): <subject>` の形式とする。
- 要件を変えたら、同じ作業で、影響する設計書とテストの要件も直す。影響は ID の完全一致に加えて、範囲・並び・群の書き方（§3.4）でも探す。
- 技術の版数と提供状況は記憶で書かず、確認日と出典の URL を添える。3 か月以上経ったら、設計の着手時に確かめ直す。
- 実機で確かめていないことは断定しない。requirements.md の §10（断定しない事項）・§11.8（未確認の事項）・§12（OQ）のどれかに置く。
- 費用が発生するもの、MIT・Apache-2.0・BSD 系以外のライセンスは、オーナーの承認が §5 に記録されるまで採用しない（UD-05）。
- 参照元が更新されたら、取り込むかを判断し、§1 の参照時点を更新する。
- 氏名・メールアドレスなどの個人情報、開発機の絶対パス、録音データは文書に書かない（公開のリポジトリに置く前提で書く）。

文書を直したら、次を確かめる。検査のコマンドは、Android 版の `.claude/skills/update-specs/SKILL.md` §6 のものを使える。

1. 定義した ID（表の行の先頭）に重複がない。
2. 本文で参照する ID がすべて定義されている。範囲・並び・群の書き方も展開して確かめる。
3. 必須の列（§3.2）が空でない。
4. 相対リンクの先が存在する。
5. コードフェンスに言語がある。
6. 各文書が 2,000 行未満である。

## 5. オーナー決定事項（UD）

UD-03・07・09・10・16 と UD-17〜23 は、2026-12-30 の質問への回答である（UD-16 は両版 CON-09 にも基づく。UD-17〜20 は基本設計の計画の前、UD-21〜23 は基本設計の初版の後の質問による）。ほかは両版から継承した決定で、同じ日の要件定義の計画の承認をもって記録した。

| ID | 日付 | 決定 | 由来 | 影響 |
| --- | --- | --- | --- | --- |
| UD-01 | 2026-12-30 | 処理は**端末内で完結**する（録音・文字起こし・要約をすべて端末内で行う）。PC 版のサーバーとの連携は対象外とする | 両版 UD-01 | SEC-NET 群 |
| UD-02 | 2026-12-30 | 配布は**自分の端末だけ**とする。iOS は無料の Personal Team、Android は ADB で導入する。ストアと限定配布のアカウントは使わない | 両版 UD-02 | CON-02・09、SEC-APP-03、SEC-KEY-02 |
| UD-03 | 2026-12-30 | 対象は **iOS 27.2 以上の iPhone** と **Android 14 以上のスマートフォン**（compileSdk・targetSdk は 37）の両方とする。iOS のアプリは **Apple シリコンの Mac** でビルドする | 回答。最低の版は両版 CON-01 | CON-01・03・08・11 |
| UD-04 | 2026-12-30 | MVP は**録音の保存と、確定後の文字起こし**とする。AI 要約と手動ノートは P2 とする | 両版 UD-04 | 要件の表の「フェーズ」の列 |
| UD-05 | 2026-12-30 | ライブラリは最新の安定版を使い、サードパーティー製品は無償のものに限る。費用が発生するものと、MIT・Apache-2.0・BSD 系以外のライセンスは、採用の前にオーナーに確認する | 両版 UD-05 | CON-07、dependencies-and-costs.md |
| UD-06 | 2026-12-30 | テストとセキュリティは、初期の段階からシフトレフトで扱う | 両版 UD-06 | security-requirements.md・test-requirements.md |
| UD-07 | 2026-12-30 | 要件定義は、要件・セキュリティ・テスト・依存と費用の **4 文書と索引**で構成する | 回答 | `docs/01-requirements/` |
| UD-08 | 2026-12-30 | 割り込みの後は、**同じ会議の続きとして自動で再開**し、中断の間は空白区間として記録する | 両版 UD-08 | FR-INT-01・02 |
| UD-09 | 2026-12-30 | 文字起こしは **OS 標準の端末内の音声認識**（iOS は `SpeechAnalyzer`、Android は端末内の `SpeechRecognizer`）を第一候補とし、両 OS で同じモデルを使う**共通エンジンに切り替えられる設計**にする | 回答 | FR-STT-01・11・14 |
| UD-10 | 2026-12-30 | Flutter 版は**ネイティブ 2 版の後継**とし、今後の開発を一本化する。ネイティブ 2 版は要件と設計の参照元として残す。継承した要件は同じ ID を同じ意味で使う | 回答 | 本リポジトリの全体 |
| UD-11 | 2026-12-30 | Android の保存データは、MVP では OS のストレージの保護（CE ストレージ）だけで守り、アプリ独自の暗号化はしない。P2 でアプリのロックと合わせて再評価する | Android 版 UD-11 | SEC-DAT-02・08 |
| UD-12 | 2026-12-30 | サードパーティー製のキーボードは、iOS では使えないようにする。Android では拒否できないため、学習の無効化・警告・残る危険の明記にとどめる | iOS 版 SEC-PLT-06、Android 版 UD-12 | SEC-PLT-03・06 |
| UD-13 | 2026-12-30 | EPL の JUnit 4・JUnit Jupiter・JaCoCo を、Android 側のテストと開発の道具に限って使ってよい（アプリに組み込まない） | Android 版 UD-13 | dependencies-and-costs.md §3 |
| UD-14 | 2026-12-30 | 共通エンジンの**実装は P2** とする。利用者の Android が OS 標準の日本語のファイル認識に対応していなければ、MVP に繰り上げる | 両版 FR-STT-11、Android 版 OQ-05 | FR-STT-11、OQ-05・16 |
| UD-15 | 2026-12-30 | 長さの分からない中断が残り、**その後に音声がある**会議は、**利用者の承認で例外確定**にする。その後の会議時刻は、正確な時刻として示さない。後に音声がない中断は、承認を求める理由にしない（UD-23 で限定） | iOS 版 UD-11 | FR-FIN-02 |
| UD-16 | 2026-12-30 | アプリ ID（Bundle ID・applicationId）は新しく決め、最初の実録音の前に確定する | 回答、両版 CON-09 | CON-09、OQ-19 |
| UD-17 | 2026-12-30 | 基本設計は、**MVP の 7 文書と索引をまとめて**作る | 回答 | OQ-21、`docs/02-basic-design/` |
| UD-18 | 2026-12-30 | DB は **Dart だけが書く**。録音中の OS 側はファイルだけを書く | 回答 | OQ-02、BD-ARC-03、BD-STO-01 |
| UD-19 | 2026-12-30 | 録音の中核は、**Swift と Kotlin の 2 つの実装**にする | 回答 | OQ-20、BD-REC-01 |
| UD-20 | 2026-12-30 | 画面の状態管理は、**Flutter の標準機能だけ**で行う | 回答 | OQ-17、BD-ARC-15 |
| UD-21 | 2026-12-30 | **SQLite（パブリックドメイン。3.55.0）をアプリに組み込んでよい** | 回答 | BD-STO-01、dependencies-and-costs.md §3.2 |
| UD-22 | 2026-12-30 | Android では、画面の撮影を禁じる指定（`FLAG_SECURE`）を常に付ける。**利用者自身も、本アプリの画面を撮影・録画できなくなる**ことを受け入れる | 回答 | SEC-APP-01、SEC-PLT-02、BD-UI-07 |
| UD-23 | 2026-12-30 | 基本設計で挙げた**要件への提案 11 件をすべて採り**、要件の文書を改める（内容は [02-basic-design/README.md](02-basic-design/README.md) §5.2）。UD-15 で承認を待つのは、後に音声がある中断に限る | 回答 | CON-02、FR-EXP-01、FR-FIN-01、FR-STT-03・09、NFR-PWR-03、INV-04、SEC-DAT-06、SEC-APP-04、TST-FIN-02、TST-STT-08、TST-SEC-09・17、TST-DEV-10・15・16 |

継承しない決定:

- iOS 版 UD-09（メタデータの保存に OS 同梱の SQLite を直接使う）: Flutter では、書き込みを Dart とネイティブのどちらが担うかで前提が変わる。UD-18 で決め直した（OQ-02）。
- iOS 版 UD-07・10 と Android 版 UD-07（基本設計・詳細設計を作る順番）: 基本設計は UD-17 で決めた（OQ-21）。詳細設計は、基本設計の各文書に 1 対 1 で対応させ、試作（[02-basic-design/README.md](02-basic-design/README.md) §6）の後に始める。
