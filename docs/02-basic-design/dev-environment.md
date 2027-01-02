# MinutesMobile Flutter 版 基本設計書 ── 開発環境と検査

| 項目 | 内容 |
| --- | --- |
| 版 | 1.0（初版） |
| 作成日 | 2026-12-30（技術情報の確認日も同じ） |
| 満たす要件 ID | NFR-L10N-01、NFR-MNT-01〜04・06・07、SEC-NET-01・05・06（02 は規則だけ先に入れる。04 は P2 の検査の例外だけ）、SEC-DAT-03・04、SEC-LOG-01・04・05、SEC-APP-01・03〜05、SEC-PLT-04・05・09、SEC-PRV-01・03、SEC-INP-03、SEC-KEY-02、SEC-SUP-01〜05・07〜09、TST-CI-01〜09、TST-SEC-01・03・04・09・12・13、TST-DEV-16 |
| 関係する制約 | CON-01〜04・07〜11 |
| 解決する未解決事項 | OQ-19（分け方・値の候補・確定の期限）・OQ-22（確かめ方と、それまでの前提） |
| 参照元 | iOS 版 `docs/02-basic-design/dev-environment.md`、両版の `docs/01-requirements/dependencies-and-costs.md` |
| 関連文書 | [architecture.md](architecture.md)・[storage.md](storage.md)・[recording.md](recording.md)・[transcription.md](transcription.md)・[ui.md](ui.md)・[../01-requirements/dependencies-and-costs.md](../01-requirements/dependencies-and-costs.md)・[../01-requirements/test-requirements.md](../01-requirements/test-requirements.md) §4 |

本書は、機能を書き始める前に整える環境・設定・依存・検査を定める。中でも、**実際の録音が入ったアプリを、開発の操作で消さないこと**を最優先にする。

---

## 1. 設計決定

満たす要件: NFR-MNT-01・03、SEC-APP-03、SEC-KEY-02、SEC-SUP-01・07・08、TST-CI-01〜09 ／ 解決: OQ-19・22

### 1.1 確認した事実

満たす要件: SEC-APP-04、SEC-SUP-01・07・08、CON-02・10

| 事項 | 確認の結果 | 出典 |
| --- | --- | --- |
| Personal Team の上限 | App ID は 10 個、端末は 3 台までで、どちらも 7 日で失効する。1 台に入れられるアプリは 3 個まで。導入の許可も 7 日で切れる | S1 |
| 署名の期限の読み方（iOS） | 署名の情報（プロビジョニングプロファイル）は、アプリの中の `embedded.mobileprovision` にあり、期限（`ExpirationDate`）を持つ。形式は公開された仕様ではなく、変わりうる。調査のために使い、製品で頼らないよう案内されている | S23 |
| Flutter の導入のコマンド | `flutter install` は、入っているアプリを**先にアンインストールしてから**入れる。Android では `flutter run` なども、上書きに失敗すると、古いアプリを自動でアンインストールして入れ直す。どちらも、確認なしに録音がすべて消える | S2・S3 |
| Flutter の組み込みライブラリ（Android） | 間接的に AndroidX を引き込み、マニフェストに次を足す: **公開された受信口** `ProfileInstallReceiver`（`exported="true"`）、公開されない Provider `InitializationProvider`、アプリ専用の権限 `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` | S4 |
| Dart の analyzer プラグイン | 解析の道具が、プラグインを用意するときに `dart pub upgrade` を実行する。アプリの `pubspec.lock` では版を固定できない | S5 |
| Gradle の依存の検証 | 取り込んだビルド（Flutter の Gradle プラグイン）にも、本体の検証の設定が使われる | S6 |
| `gradlePluginPortal()` | Flutter の Gradle プラグインは、開発機でソースからビルドされる。そのビルドは取得元を指定していないので、既定の Gradle Plugin Portal からプラグインを取る | S7・S8 |
| detekt | 安定版（1.23.8）が使う Kotlin は 2.0.21 である。Kotlin 2.4 に対応するのはアルファ版だけである | S9 |
| Kotlin の組み込み方（Android） | ひな形は、組み込みの Kotlin と新しい DSL を無効にしている。どちらの無効化も、将来の Flutter でできなくなる | S10 |
| Dart の `test` パッケージ | Flutter 3.50.4 は `test_api` を 0.7.14 に固定している。最新の `test`（1.34.0）は 0.7.16 を求めるので使えず、1.32.0 が合う | S11 |

### 1.2 決定

満たす要件: NFR-MNT-01・03、SEC-APP-03、SEC-KEY-02、SEC-SUP-01・07・08、TST-CI-01〜09

| ID | 決定 | 理由 | 退けた代替案 |
| --- | --- | --- | --- |
| BD-DEV-01 | 検査は、ローカルの Mac で 1 つのスクリプト（`tools/check.sh`）として実行する。GitHub Actions は MVP では使わない。スクリプトは、後から CI でも同じものを呼べる形にする | iOS の検査には macOS が要り、非公開のリポジトリでは無料の枠が約 190 分で尽きる（COST-02）。一人の開発なら、手元の同じ検査で足りる | 最初から GitHub Actions で動かす |
| BD-DEV-02 | プロジェクトの設定・検査・規則は、最初の作業単位として、機能の実装より前に入れる | 規則のない状態で書いたコードは、後から直す手間が大きい（UD-06） | 機能ができてから検査を足す |
| BD-DEV-03 | Flutter SDK と開発ツールは、台帳の版を公式の配布元から取得し、SHA-256 を照合して `.tools/`（Git の管理外）に置く。検査は `.tools/` のものだけを使う | どの開発機でも同じ版になる（SEC-SUP-01） | Homebrew（過去の版に固定できない）。FVM（道具が 1 つ増える。`environment` の指定と導入のスクリプトで足りる） |
| BD-DEV-04 | アプリを、実データ用（`prod`）と開発・試験用（`dev`）の 2 つに分ける。両 OS とも Flutter のフレーバーで切り替え、アプリ ID・表示名・アイコンの色を変える。`prod` は release だけをビルドできるようにする | 実データを入れるのは release ビルドだけである（SEC-APP-03）。ID が違えば、試験で実データを壊さない | ビルドの種類だけで分ける（release の設定で行う試験が、実データ用の ID になる） |
| BD-DEV-05 | **実データ用のアプリの導入は、上書きだけを行う専用のスクリプト（`tools/install.sh`）に限る。`flutter install` と `flutter run` は使わない** | Flutter のコマンドは、録音ごとアプリを消しうる（§1.1） | Flutter のコマンドを、注意して使う |
| BD-DEV-06 | 試験用の仕掛けと差し替えの入口は、`dev` のときだけコンパイルされる場所に置く | 「設定で止めている」ではなく「入っていない」ことを、成果物の検査で示せる | 実行時の引数で切り替える |
| BD-DEV-07 | アプリに直接組み込むのは、Dart の 4 つ（BD-ARC-16）と、Kotlin の 3 つ（標準ライブラリ・コルーチン・JSON）だけとする。iOS のネイティブ側は OS のフレームワークだけを使う | NFR-MNT-03。録音の中核（`:recording-core`）は Android に依存しないので、OS の `org.json` を使えない。録音の記録を読む処理は、自作より広く使われる実装のほうが安全である | JSON の読み書きを自作する。中核を Android のモジュールにする（開発機の試験で、OS と違う `org.json` を使うことになる） |
| BD-DEV-08 | Android の依存の取得元は、設定の 1 か所（`settings.gradle.kts`）に集める。ほかの場所で足された取得元は無視する。すべての依存を SHA-256 で検証する | プラグインやモジュールが取得元を足しても効かない（SEC-SUP-07） | モジュールごとに書く（ひな形の形） |
| BD-DEV-09 | 独自の規則の検査は、Dart と Kotlin を自作の道具（`tools/checks`）、Swift を SwiftLint で行う。規則の名前・例外・例は 1 つの台帳に集める | analyzer プラグインは版を固定できず、detekt には使う Kotlin に対応した安定版がない（§1.1） | analyzer プラグイン。detekt のアルファ版。Android Lint の独自の検出器（規則ごとに実装とモジュールが要る） |
| BD-DEV-10 | 成果物の検査は、端末に入れるファイルそのもの（APK と `.app`）を読み、許可リストにないものがあれば失敗にする | ソースの設定が正しくても、依存や道具が値を足す（§1.1） | ソースのマニフェストと `Info.plist` だけを調べる |
| BD-DEV-11 | Android のリリースの鍵は、リポジトリの外に置く。見つからなければ `prod` のビルドを失敗させ、デバッグ用の鍵には切り替えない | 鍵が変わると上書きできず、録音を失う（CON-09、SEC-KEY-02） | 鍵がなければデバッグ用の鍵で署名する（ひな形の形） |
| BD-DEV-12 | 名前の難読化をしない（Dart の `--obfuscate` と、Android の R8 の改名）。R8 による不要なコードの削除は、Flutter の既定のまま使う | 不具合の調査は、端末のログの「例外の種類の名前」だけが頼りである（SEC-LOG-03・05）。改ざんへの対策は対象外である（SEC-SUP-06） | 難読化する |

---

## 2. 環境と版

満たす要件: SEC-SUP-01、NFR-MNT-01、CON-01・08・10・11 ／ 決定: BD-DEV-03

### 2.1 固定する版

満たす要件: SEC-SUP-01、CON-01・08・10

| 項目 | 版 | 固定の方法 |
| --- | --- | --- |
| Flutter SDK（Dart を含む） | 3.50.4（Dart 3.14.4） | `pubspec.yaml` の `environment` に 1 つの版だけを書く。配布ファイルの SHA-256 を `tools/versions` に書く |
| Xcode・iOS SDK | 27.2 | 検査が版を照合する |
| JDK | Eclipse Temurin 17.0.21.1+2 | 配布元は Eclipse Adoptium（S27）。Android Gradle Plugin 9.3 が既定とする 17 の系列の、最新の版である（S26）。配布ファイルの SHA-256 を `tools/versions` に書く。Flutter と Gradle が使う JDK をこれに指定し、検査が、その JDK の `release` ファイルにある版と配布元を、`tools/versions` の値と照合する。17 の系列であることだけでは合格にしない。JDK の自動取得は止める。ライセンスは、オーナーの承認を待っている（[README.md](README.md) §5.1） |
| Android SDK | Platform 37 | `compileSdk` と `targetSdk` を数値で書く |
| Android NDK | 28.2.13676358 | Flutter 3.50.4 の既定。SQLite のビルドに使う |
| Android Gradle Plugin | 9.3.3 | ひな形の版（9.3.1）を出発点に、同じ 9.3 系の最新の修正版へ上げる。9.3.1 の Android Lint は JDK 17 で異常終了することがあり、9.3.2 で直った（S26）。Lint は必須の検査で（TST-CI-01）、JDK は 17 の系列の版に固定しているためである。Flutter の対応表の最新（9.4）を超えないので、CON-10 の範囲に収まる。中身は Gradle の検証メタデータで照合する |
| Gradle・Kotlin | 9.5.0・2.4.20 | ひな形の版をそのまま使う（CON-10）。Android Gradle Plugin 9.3 系が求める Gradle も 9.5.0 である（S26）。Gradle は配布ファイルと wrapper の JAR の SHA-256 を照合する |
| SQLite | 3.55.0 | `third_party/sqlite/` に置く。公式のページの SHA3-256 と照合してから、`sqlite3.c` の SHA-256 を台帳に書く（[storage.md](storage.md) §7） |
| SwiftLint・SwiftFormat | 0.65.1・0.64.8 | `tools/versions` に配布ファイルと SHA-256 を書く |
| ktfmt・gitleaks | 0.65.1・8.30.1 | 同上 |

- `tools/versions` は、道具ごとの版・配布ファイルの URL・SHA-256 の一覧で、導入のスクリプト（`tools/setup.sh`）だけがこれを読んで取得する。Apple シリコンと Intel で配布ファイルが違うものは、両方を書く。
- 台帳（[dependencies-and-costs.md](../01-requirements/dependencies-and-costs.md) §3）と `tools/versions` は、必ず同じ PR で直す。検査が食い違いを見つける。

### 2.2 開発機の役割

満たす要件: CON-08・11

| 開発機 | 行うこと | 行わないこと |
| --- | --- | --- |
| Apple シリコンの Mac（macOS 26.6 以上） | すべて。統合の条件にする検査は、必ずここで行う | — |
| Intel の Mac | Dart と Android の開発と検査（Flutter の対応が続く間。OQ-18）、文書の作業 | iOS のビルドと検査（できない）。実データ用のビルドと導入（すべての検査を通せないため） |

### 2.3 Flutter SDK の版を上げるとき

満たす要件: SEC-SUP-01・08、CON-10

版を上げる PR では、次を確かめ直す。

1. Android Gradle Plugin・Gradle・Kotlin の対応の範囲（CON-10）と、`test_api` に合う `test` の版。
2. 成果物の検査の差分。組み込みライブラリが足す権限・コンポーネント・ネイティブのライブラリが変わりうる。
3. iOS のプライバシーマニフェストの、Flutter エンジンの申告。
4. 要件定義書 §11.4 に挙げた既定の動作と、エンジンの寿命の試験（TST-INT-11）。

---

## 3. ビルドの種類・署名・アプリ ID

満たす要件: SEC-APP-03、SEC-KEY-02、CON-02・09 ／ 決定: BD-DEV-04〜06・11 ／ 解決: OQ-19・22

### 3.1 2 つのアプリ

満たす要件: SEC-APP-03、TST-SEC-13 ／ 決定: BD-DEV-04・06

| 項目 | 実データ用（`prod`） | 開発・試験用（`dev`） |
| --- | --- | --- |
| アプリ ID | オーナーが決めた値（§3.2） | 実データ用の値の末尾に `.dev` を付けたもの |
| 表示名と見た目 | MinutesMobile | 「MinutesMobile 開発」。アイコンの色を変え、画面に「開発用」の帯を出す |
| ビルドの種類 | release だけ | debug・profile・release |
| 実際の会議 | 録音してよい | **録音しない**。合成音声と、試験のための発話だけ |
| 試験用の仕掛け（[recording.md](recording.md) §13.2）と差し替え | 入らない | 入る |
| Android の署名 | リリースの鍵（§3.3） | 開発機のデバッグ用の鍵 |
| iOS の署名 | Personal Team | Personal Team |
| Android の CPU の種類（§4.3） | arm64 だけ | arm64 と、エミュレーター用の x86_64 |
| 使う場面 | 日常の録音と、本番の構成で行う実機の試験 | 開発、シミュレーター・エミュレーターの試験、仕掛けの要る実機の試験、データを失いうる実機の試験（§9.1） |

- フレーバーを指定しないときは `dev` になるようにする（`pubspec.yaml` の `default-flavor`）。指定を忘れても、実データ用のアプリには触れない。
- Android では、`prod` の debug と profile の組み合わせを作らない。iOS では、`prod` に当たる構成を `Release-prod` だけにする。
- 開発用の release ビルドは、次の 5 つのほかは、実データ用と同じ設定でビルドする。違いを足すときは、この表も直す。`dev` の試験の結果を `prod` の結果として扱えるかは、違いごとに次のとおり判断する。

| 違い | `dev` の結果を `prod` の結果として扱えるもの | `prod` で確かめるもの |
| --- | --- | --- |
| アプリ ID（iOS の拡張の ID と、Android のアプリ専用の権限の名前も変わる） | 録音・保存・確定・文字起こしの動作 | ID と署名の情報に左右されるもの（データの取り出し。§3.6 の 4） |
| 表示（名前・アイコンの色・「開発用」の帯） | 画面の操作と文言 | 帯のない画面の配置と、ロック画面・通知に出る名前とアイコン |
| 試験用の仕掛けと差し替え | 仕掛けを使わずに行った試験。仕掛けで起こした試験は、起こした事象の後の動作だけ | 仕掛けが入っていないこと（§8.2） |
| Android の署名（リリースの鍵・デバッグ用の鍵） | 同じ鍵で上書きした後に、データが残ること（TST-DEV-16） | リリースの鍵で署名され、指紋が台帳と同じこと（§3.3・§8.2） |
| Android の CPU の種類 | arm64 の実機での結果 | APK の中身が arm64 だけであること（§8.2）。x86_64 のエミュレーターの結果は、実機の結果として扱わない |

- iOS で、`get-task-allow` のない署名を `prod` に採用したら（§3.6 の 2）、iOS の署名も違いに加える。

### 3.2 アプリ ID の決め方

満たす要件: CON-09、SEC-APP-03 ／ 解決: OQ-19

**結論（OQ-19）: 開発用の ID は、末尾に `.dev` を付けて分ける。値の候補は `app.minutesmobile.recorder` とし、iOS の実機へ初めて入れる前（遅くとも最初の実録音の前）に、オーナーが確定する。** iOS で使う App ID は 4 つ（2 つのアプリと、それぞれの Live Activity の拡張）で、Personal Team の上限の 10 個に収まるため、iOS でも分けられる。

値の条件:

1. 逆ドメインの形式で、英小文字・数字・ドットだけを使い、各区切りは英字で始める。iOS はハイフンを、Android は下線を許すが、両方で使える文字に絞る（S12）。
2. 両 OS で同じ値にする。ネイティブの 2 版とは違う値にする（UD-16）。
3. 氏名・メールアドレスを含めない。値は、リポジトリとアプリの中に残る。
4. ほかの開発者が登録済みの値は、iOS で使えない。決めた日に、Personal Team で 1 回ビルドして登録できることを確かめる。
5. 使う技術の名前（`flutter` など）を入れない。確定した後は変えられないためである。

候補は、1〜3 と 5 を満たす。4 は最初のビルドで確かめ、登録できなければ別の値にする。

決めた値は `tools/release-identity.json`（実データ用の ID と、Android のリリースの証明書の指紋）に 1 か所だけ書き、成果物の検査がこれと照合する。

### 3.3 Android のリリースの鍵

満たす要件: SEC-KEY-02、CON-09 ／ 決定: BD-DEV-11

| 項目 | 設計 |
| --- | --- |
| 作る時期 | 最初の実録音の前。作った後は変えない |
| 置き場所 | リポジトリの外。場所と別名は開発機の設定に置く。パスワードは macOS のキーチェーンに置き、ビルドの間だけ環境変数で渡す |
| 控え | 開発機とは別の場所に 2 つ。**控えから戻した鍵で署名し、証明書の指紋が台帳と同じになることを、実録音の前に 1 回確かめる** |
| 見つからないとき | `prod` のビルドを失敗させる |
| 指紋 | 証明書の SHA-256 を `tools/release-identity.json` に書く（公開してよい値）。成果物の検査が照合する |

**この鍵を失うと、入っているアプリを上書きで更新できなくなる（S13）。新しい鍵のアプリを入れるにはアンインストールが要り、書き出していない録音はすべて消える。**

### 3.4 端末への導入

満たす要件: CON-02・09 ／ 決定: BD-DEV-05

```mermaid
flowchart LR
    B["tools/build_release.sh<br/>prod の release ビルド"] --> C["成果物の検査（§8.2）"]
    C -->|"合格"| I["tools/install.sh<br/>上書きだけ"]
    C -->|"不合格"| X["止まる"]
    T["dev の release ビルド<br/>（TST-DEV-16 など）"] --> A["アプリ ID が dev の値か"]
    A -->|"はい"| I
    A -->|"いいえ"| X
    I -->|"成功"| R["起動して、会議の一覧が残っていることを確かめる"]
    I -->|"失敗"| S["止まる<br/>アンインストールしない"]
    S --> Q{"iOS の署名が<br/>失効している？"}
    Q -->|"いいえ"| E["入っているアプリで書き出してから、原因を調べる"]
    Q -->|"はい"| F["書き出しを待たずに原因を調べ、上書きをやり直す（§3.5）"]
```

- `tools/install.sh` が使うのは、Android では `adb install -r`（データを残した入れ替え。S14）、iOS では Xcode に付属する `devicectl` の導入の命令だけとする。アンインストールの命令と、古い版へ下げる指定は、スクリプトに書かない。
- 導入に失敗しても、入っているアプリは削除しない。iOS で署名が失効した後は、アプリを起動できず、書き出しもできないので、書き出しを待たずに §3.5 の復旧の手順へ進む。
- `tools/install.sh` には、入れるアプリ（`prod` か `dev`）を必ず指定する。導入の命令と規則は同じで、導入の前に確かめることだけが違う。
  - `prod`: 入れる成果物が、§8.2 の検査に合格したものであること。
  - `dev`: 成果物から読んだアプリ ID が、`dev` の値であること。§8.2 の検査は `prod` が対象で、`dev` では失敗するのが正しいので、合格を求めない。検査していない `prod` は、アプリ ID が違うので、この経路では入らない。
- `prod` のビルドは、`tools/build_release.sh` が渡す印がなければ失敗させる。できた成果物は、Flutter の既定の場所から移す。`flutter run` や `flutter install` が、実データ用のアプリを見つけて入れ替えるのを防ぐためである。
- 版の番号（`versionCode`・`CFBundleVersion`）は、導入のたびに増やす。
- iOS では、導入のたびに、署名の期限の日を示す。できたアプリの中の署名の情報を、macOS の `security` で読んで調べる（S23）。読めなければ、期限が分からないと示す。
- `dev` のアプリには、Flutter のコマンドを自由に使ってよい。ただし、TST-DEV-16 の上書きと入れ直しは、`tools/install.sh` で行う。

### 3.5 Personal Team での運用

満たす要件: CON-02

| 事項 | 運用 |
| --- | --- |
| 署名の失効（約 7 日） | 失効すると、アプリは起動しない。失効する前に、同じ ID のビルドを上書きで入れ直す |
| 入れ直しの前 | 残したい会議を書き出す。TST-DEV-16 に合格した後も、上書きで残ることは公式に保証されていないので（§11）、控えとして行う |
| 失効した後 | アプリを**削除せず**、上書きで入れ直す。起動できないので、書き出しはできない |
| 期限の知らせ | 導入のスクリプトが示す（§3.4）。アプリの中では知らせない。署名の情報の形式に、製品で頼らないためである（§1.1） |
| 長い会議の前 | 導入のときに示された期限の日を確かめ、近ければ先に入れ直す |
| 1 台に 3 個まで | 実データ用と開発用で 2 個を使う。ネイティブの iOS 版を同じ端末に残すと、上限に達しうる。超えるときは、実データのない開発用のアプリから外す |
| 端末の設定 | 開発者モードを有効にする。ペアリングする Mac は、所有者のものだけにする（§3.6） |

**失効した後の入れ直しに失敗したときの復旧**（どの段階でも、アプリを削除しない）:

1. 失敗の理由を読み、原因を調べる。調べるのは、入れるビルドの署名の期限・Team・アプリ ID、App ID と端末の登録の上限と失効（§1.1）、1 台に 3 個までの上限、端末の設定と接続とする。
2. 原因を直し、同じアプリ ID・同じ Team のビルドを、上書きで入れ直す。1 台の上限に達していれば、実データのないアプリだけを外す。
3. 起動できたら、会議の一覧が残っていることを確かめ、残したい会議をすぐに書き出す。
4. 直せない間は、アプリを端末に残したままにする。

### 3.6 開発用の署名と、保存したデータの取り出し

満たす要件: SEC-APP-03、TST-SEC-13 ／ 解決: OQ-22

**結論（OQ-22）: 確かめるまでは、「ペアリングした Mac からデータを取り出せる」ものとして扱う。実際の会議を入れる端末とペアリングするのは、所有者の Mac だけとする。**

次を順に試し、どちらのアプリで行ったかとともに、TST-SEC-13 の記録に残す。1・2 は、開発用のアプリの release ビルドで行う。詳細設計の前の試作（§10）で試した結果は予備とし、この記録に代えない。

1. 既定の署名のまま、ペアリングした Mac から、アプリのデータの領域を取り出せるかを試す。端末がロックされている場合も試す。
2. デバッガーの接続を許す印（`get-task-allow`）を付けずに署名し、Personal Team で導入と起動ができるかを試す。できれば 1 をやり直し、取り出せなくなれば、この署名を `prod` に採用する。
3. どちらでも取り出せるなら、残る危険として本節に記録し、ペアリングの条件を続ける。
4. 試作の後、最初の実録音の前に、1〜3 で決めた署名の `prod` の release ビルドでも、合成の会議だけを入れて 1 と同じ取り出しを試す。`prod` はアプリ ID と署名の情報が違うので、開発用のアプリの結果では代えない。結果が違えば `prod` の結果を採り、取り出せたら 3 と同じに扱う。終わったら、合成の会議をアプリの中で削除する。

### 3.7 最初の実録音の前に確かめること

満たす要件: CON-02・09、SEC-APP-03、SEC-KEY-02、TST-DEV-16、TST-SEC-13

次のすべてが済むまで、実際の会議を録音しない。

1. アプリ ID が決まり、台帳にある（§3.2）。
2. Android のリリースの鍵を作り、控えから戻して署名できることを確かめた（§3.3）。
3. `prod` のビルドが、成果物の検査に合格した（§8.2）。
4. 開発用のアプリで、上書きの後も会議・設定・DB が残ることを、両 OS で確かめた。iOS では、失効した後の入れ直しでも確かめた（TST-DEV-16 の合格。入れ直しの前の書き出しでは代えない）。
5. 書き出したファイルを、別の機器で開けることを確かめた。
6. `prod` の release ビルドで、ペアリングした Mac からデータを取り出せるかを試し、結果を TST-SEC-13 に記録した（§3.6 の 4）。取り出せないことは条件にしない。

---

## 4. OS ごとのプロジェクト設定

満たす要件: SEC-NET-01・05、SEC-DAT-03・04、SEC-APP-03・04、SEC-PLT-04・09、SEC-PRV-01・03、NFR-MNT-01、CON-01・03・04

### 4.1 Flutter の共通の設定

満たす要件: SEC-SUP-01、NFR-MNT-01、NFR-L10N-01

| 項目 | 設定 | 理由 |
| --- | --- | --- |
| パッケージのまとまり | ルートの `pubspec.yaml` に、`packages/minutes_core` と `tools/checks` を workspace としてまとめる | `pubspec.lock` が 1 つになり、すべての版を 1 か所で固定できる |
| 既定のフレーバー | `dev` | §3.1 |
| 公開 | `publish_to: none` | 誤って公開しない |
| 文言 | `flutter gen-l10n`。言語は日本語だけ | NFR-L10N-01 |
| 解析 | `analysis_options.yaml` を 1 つだけ置く | §6 |

### 4.2 iOS

満たす要件: SEC-NET-05、SEC-DAT-04、SEC-PLT-04、SEC-PRV-01、CON-01・03・04

**ビルドの設定:**

| 項目 | ひな形 | 設定 | 根拠 |
| --- | --- | --- | --- |
| 最低の版 | iOS 15.0 | iOS 27.2 | CON-01 |
| 対象 | iPhone と iPad | iPhone だけ。Mac での実行も止める | CON-03 |
| 言語モードと警告 | Swift 5.0 | Swift 6 モード。警告はエラー | CON-04、TST-CI-01 |
| 構成 | Debug・Profile・Release | `Debug-dev`・`Profile-dev`・`Release-dev`・`Release-prod` | §3.1 |
| 依存の取り込み | Swift Package Manager | そのまま。`Podfile` を置かない | SEC-SUP-08 |
| 画面の向き | 縦と横 | 縦だけ | BD-UI-13 |
| 署名 | — | 自動（Personal Team）。Team の識別子は、Git の管理外の設定ファイルに書く | 個人に結び付く値を公開しない（§7.3） |
| 拡張 | なし | `RecordingWidget`（Live Activity）。ID は本体の末尾に `.RecordingWidget` | BD-UI-04 |

**`Info.plist`:**

| 項目 | 設定 | 根拠 |
| --- | --- | --- |
| マイクの用途の文 | 「会議を録音し、この端末の中だけで文字起こしするためにマイクを使用します。音声は端末の外へ送信されません。」 | SEC-PRV-01、[ui.md](ui.md) §4.2 |
| Background Modes | `audio`。継続処理のタスクに `processing` が要ると分かったときだけ足す | FR-REC-05、[transcription.md](transcription.md) §9 |
| 背面のタスクの識別子 | 文字起こしのもの 1 種類だけ | 同上 |
| Live Activity への対応 | 有効。頻繁な更新の指定はしない | [ui.md](ui.md) §6 |
| Flutter のディープリンク | 無効（`FlutterDeepLinkingEnabled` を `false`） | SEC-PLT-04 |

**置かないもの（成果物の検査で確かめる）:** ATS の例外、ファイル共有の指定（`UIFileSharingEnabled`・`LSSupportsOpeningDocumentsInPlace`）、URL スキームとユニバーサルリンク、共有拡張、Push 通知・iCloud・Siri の capability、使わない用途の文（音声認識を含む。動かないと分かったら許可リストに足してから加える）、ローカルネットワークの宣言。

**プライバシーマニフェスト:**

| 項目 | アプリの申告 |
| --- | --- |
| トラッキング・収集するデータ | なし |
| ファイルの日時などの API | `C617.1`（アプリ自身のファイルの確認） |
| 空き容量の API | `E174.1`（書き込めるかの確認） |
| `UserDefaults` | 申告しない。使わない（設定は `settings.json`。BD-STO-12） |
| 起動からの時間の API | 申告しない。録音の時計は `ContinuousClock` で、対象の API を直接呼ばない |

- Flutter エンジンは、自分のマニフェストで `0A2A.1`・`C617.1`・`35F9.1` を申告している（S15）。許可リストには、これも入れる。
- SQLite は別の framework として入り、ファイルの情報と空き容量を調べる。自分の申告を持たないことを確かめたら、アプリの申告で扱う。ストアには出さないので、審査はない（UD-02）。

### 4.3 Android のビルド

満たす要件: SEC-APP-03、SEC-SUP-07、NFR-MNT-01、CON-01・10

| 項目 | ひな形 | 設定 | 根拠 |
| --- | --- | --- | --- |
| SDK | Flutter の既定値を参照 | `minSdk` 34・`targetSdk` 37・`compileSdk` 37 を数値で書く | CON-01・10 |
| 組み合わせ | debug・profile・release | §3.1 のフレーバー。`prod` は release だけ | SEC-APP-03 |
| CPU の種類 | すべて | `prod` は arm64 だけ。`dev` はエミュレーター用に x86_64 も入れる | 対象の端末は arm64 で足りる |
| release の署名 | デバッグ用の鍵 | リリースの鍵 | §3.3 |
| Kotlin の組み込み方 | 従来の方式 | 組み込みの Kotlin と新しい DSL を使う。ビルドできなければ、ひな形の値のまま始める | §1.1 |
| 警告 | 警告のまま | Kotlin と Android Lint の警告をエラーにする | TST-CI-01 |
| 取得元 | モジュールごと | §5.3 | SEC-SUP-07 |
| 改名 | R8 の既定 | 止める | BD-DEV-12 |

### 4.4 Android のマニフェスト

満たす要件: SEC-NET-01・05、SEC-DAT-03・04、SEC-APP-04・05、SEC-PLT-04・09、SEC-PRV-03

**宣言する権限（許可リスト）:**

| 権限 | 用途 | 設計書 |
| --- | --- | --- |
| RECORD_AUDIO | 録音 | [recording.md](recording.md) §12.2 |
| FOREGROUND_SERVICE・FOREGROUND_SERVICE_MICROPHONE | 録音のサービス | 同上 |
| POST_NOTIFICATIONS | 録音中と中断の通知 | 同上 |
| FOREGROUND_SERVICE_MEDIA_PROCESSING・FOREGROUND_SERVICE_DATA_SYNC | 文字起こしのサービス。後者は API 34 の端末だけで使う | [transcription.md](transcription.md) §9 |
| HIDE_OVERLAY_WINDOWS | ほかのアプリの重ね表示を隠す | [ui.md](ui.md) §7.4 |
| `{アプリ ID}.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` | AndroidX が足す、アプリ専用の権限。ほかのアプリは使えない | §1.1 |

通信の権限（INTERNET・ACCESS_NETWORK_STATE など）は宣言しない。`dev` の debug と profile にだけ、Flutter の道具が INTERNET を足す。

**コンポーネント:**

| コンポーネント | 公開 | 内容 |
| --- | --- | --- |
| `MainActivity` | する（ランチャーの起動だけ） | 縦向き。intent-filter はランチャーのもの 1 つだけ |
| 録音のサービス | しない | 種別は `microphone` |
| 文字起こしのサービス | しない | 種別は `mediaProcessing` と `dataSync` |
| `InitializationProvider`（AndroidX） | しない | AndroidX の初期化に要るので残す |
| `ProfileInstallReceiver`（AndroidX） | — | **マニフェストの指定で取り除く。** 開発の道具（権限 `DUMP` を持つもの）だけが呼べる受信口だが、公開されているので SEC-APP-04 に反する。性能の測定に使うもので、アプリの動作には要らない |

**そのほかの指定:**

| 項目 | 設定 | 要件 |
| --- | --- | --- |
| バックアップ | `allowBackup="false"`。`dataExtractionRules` で、クラウドと端末間の移行の両方から、すべての領域を除外する | SEC-DAT-03 |
| 平文の通信 | `usesCleartextTraffic="false"`。加えて Network Security Config を置き、既定（`<base-config>`）と localhost（`localhost`・`ip6-localhost`・`127.0.0.1`・`[::1]`）の平文の通信を明示して禁じる。利用者が追加した CA は許さない | SEC-NET-05 |
| ディープリンク | Flutter の処理を無効にする（`flutter_deeplinking_enabled` を `false`） | SEC-PLT-04 |
| `<queries>` | `android.speech.RecognitionService` だけ（認識サービスの提供元と版を、表示・記録するため）。ひな形の `PROCESS_TEXT` は消す | FR-STT-09、FR-SET-01、SEC-PLT-09 |

---

## 5. 依存

満たす要件: NFR-MNT-03、SEC-NET-06、SEC-SUP-01・02・07・08、CON-07 ／ 決定: BD-DEV-07・08

版・ライセンス・検査の結果の正は、台帳（[dependencies-and-costs.md](../01-requirements/dependencies-and-costs.md) §3）とする。本節は、構成と扱い方を定める。

### 5.1 アプリに組み込むもの

満たす要件: NFR-MNT-03、SEC-NET-06、SEC-LOG-05、SEC-SUP-08 ／ 決定: BD-DEV-07

| 区分 | 直接の依存 | 用途 | ネイティブのコード |
| --- | --- | --- | --- |
| Dart | `sqlite3` | DB（UD-18） | SQLite を自分でビルドして入れる |
| Dart | `crypto` | 版のファイルの照合、書き出しの目録 | なし |
| Dart | `material_ui` | 画面の部品 | なし |
| Dart | `intl` | 日時の書式と文言 | なし |
| C | SQLite 3.55.0 | DB の本体 | — |
| Kotlin | 標準ライブラリ、`kotlinx-coroutines`、`kotlinx-serialization-json` | 非同期の処理、録音の記録の読み書き | — |
| Swift | なし | — | — |

- ネイティブのコード・権限・コンポーネントを持つ Flutter のプラグインは、1 つも使わない。クラッシュ報告・解析・広告の SDK も入れない。
- `kotlinx-serialization-json` は、JSON の木を読み書きする機能だけを使う。型から変換コードを作るコンパイラーのプラグインは使わない。項目と型の検証（SEC-INP-03）を、自分で書いた 1 か所に置くためである。
- SQLite はパブリックドメインで、許可するライセンス（MIT・Apache-2.0・BSD 系）に当たらないので、オーナーの承認を得た（UD-21）。
- Flutter の組み込みライブラリが引き込む AndroidX は、台帳の「間接的な依存」に記録する。

### 5.2 開発とテストだけで使うもの

満たす要件: SEC-SUP-02、NFR-MNT-02・06

| 区分 | 使うもの | 用途 |
| --- | --- | --- |
| Dart | `pigeon` | 境界のコードの生成（BD-ARC-08） |
| Dart | `flutter_lints`、`analyzer`、`xml`、`yaml` | 静的解析と検査の道具（§6・§8） |
| Dart | `flutter_test`・`integration_test`（SDK に付属）、`test`、`fake_async` | テスト |
| Kotlin | JUnit 4（UD-13）、`kotlin-test`、`kotlinx-coroutines-test`、AndroidX Test、UI Automator | テスト |
| Kotlin | Kover | カバレッジ |
| Swift | Swift Testing・XCTest（Xcode に付属） | テスト |
| コマンド | SwiftLint、SwiftFormat、ktfmt、gitleaks | 整形・解析・秘密情報の検出 |

### 5.3 取得元と検証

満たす要件: SEC-SUP-01・07 ／ 決定: BD-DEV-08

| 対象 | 取得元 | 検証 |
| --- | --- | --- |
| Dart のパッケージ | pub.dev だけ | `pubspec.lock`（SHA-256 を含む）。検査（CI）での取得には、必ず `--enforce-lockfile` を付ける。作るときと変えるときは、表の下の手順による |
| Android の依存 | `google()`・`mavenCentral()`・Flutter エンジンの公式の取得元 | Gradle の検証メタデータ（SHA-256）と、版のロックファイル |
| Android のビルドのプラグイン（自分の設定） | `google()`・`mavenCentral()` | 同上 |
| Flutter の Gradle プラグインが使うもの | Gradle Plugin Portal | 同上（取り込んだビルドにも効く） |
| iOS のパッケージ | 外部のものはない | `Package.resolved` に外部のものが現れたら失敗 |
| Flutter SDK・JDK・道具・SQLite | 公式の配布元 | `tools/versions` の SHA-256 |

- **`pubspec.lock` を作る・変えるとき**: `--enforce-lockfile` は、`pubspec.lock` が `pubspec.yaml` の正しい解決になっていなければ失敗する（S25）。初回の作成と、意図した依存の追加・版の更新のときだけ、これを付けずに依存を解決してよい。その後は、次の順で確かめる。
  1. 生成された `pubspec.lock` を、`pubspec.yaml` と同じ PR に入れる。
  2. PR で `pubspec.lock` の差分を見る。意図した依存と、それに伴う間接的な依存だけが変わっていること、取得元が pub.dev だけであること、版と SHA-256 の変化が台帳と許可リストの変更に合うことを確かめ、結果を PR の説明に書く（[dependencies-and-costs.md](../01-requirements/dependencies-and-costs.md) §4）。
  3. 統合の前の検査は、`--enforce-lockfile` を付けて取得し直して行う。
- **結論（SEC-SUP-07 で委ねられた事項）: `gradlePluginPortal()` は、自分の設定からは外せる。** 使うプラグイン（Android・Kotlin・Kover）は、すべて `google()` か `mavenCentral()` にある。ただし、Flutter の Gradle プラグイン自身のビルドが使うので、完全にはなくせない。中身は検証メタデータの SHA-256 で固定する。
- 自分の設定は、取得元を 1 か所に集めて優先する方式（`PREFER_SETTINGS`）にする。Flutter の公式の手順（既存の Android アプリに Flutter を組み込む場合）と同じ形である（S16）。
- 取得元を差し替える環境変数（`PUB_HOSTED_URL`・`FLUTTER_STORAGE_BASE_URL`）が設定されていたら、検査を失敗にする。

### 5.4 ビルドのときに動く処理

満たす要件: SEC-SUP-08・09

| 処理 | 許すもの | 確かめ方 |
| --- | --- | --- |
| Dart のビルドフック | `sqlite3` だけ。取得はせず、リポジトリのソースをコンパイルする | 解決したパッケージのうち、フックを持つものの一覧を許可リストと比べる |
| Gradle のプラグイン | Android・Kotlin・Kover・Flutter | 許可リストと比べる |
| Xcode のスクリプト | Flutter のものと、`prod` の印の確認（§3.4）だけ | 同上 |
| 利用状況の送信 | なし。開発機で `flutter --disable-analytics` を実行し、スクリプトの中では環境変数（`FLUTTER_SUPPRESS_ANALYTICS`）でも止める | 検査の始めに、止まっていることを確かめる |

止める操作そのものは、止めたことを 1 回だけ送る（S17）。会議のデータとは関係がない。

---

## 6. 静的解析

満たす要件: NFR-MNT-01、SEC-LOG-01・04、SEC-NET-01・02、SEC-INP-03、TST-CI-03・09 ／ 決定: BD-DEV-09

### 6.1 言語ごとの道具

満たす要件: NFR-MNT-01、TST-CI-03・09

| 言語 | 既成の検査 | 独自の規則 | 整形 |
| --- | --- | --- | --- |
| Dart | `flutter analyze`。`flutter_lints` に、厳格な型の検査（`strict-casts`・`strict-inference`・`strict-raw-types`）を足す。指摘が 1 件でもあれば失敗 | `tools/checks`。公式の `analyzer` パッケージで、名前が指す宣言まで調べる | `dart format` |
| Swift | コンパイラーの警告、SwiftLint の組み込みの規則 | SwiftLint の独自の規則（正規表現。iOS 版から引き継ぐ） | SwiftFormat |
| Kotlin | コンパイラーの警告、Android Lint | `tools/checks`。注釈と文字列を除いた字句を調べる | ktfmt |

- Kotlin の独自の規則は、名前の並びで判定できるもの（`!!`・`GlobalScope`・`System.currentTimeMillis(` など）だけである。型まで見ないと分からない違反は、レビューで確かめる。
- detekt 2.0 の安定版が出たら、Kotlin の検査を移すかを見直す。規則の名前は変えない。

### 6.2 規則の台帳と、規則の試験

満たす要件: TST-CI-03、SEC-NET-01、SEC-LOG-01、SEC-PLT-05、SEC-INP-03

- 規則の一覧の正は、[security-requirements.md](../01-requirements/security-requirements.md) §10.1 の表とする。`tools/checks` の台帳に、規則の名前・言語・例外の場所・要件の写しを置き、表と名前が食い違えば失敗にする。
- 規則ごとに、言語ごとの違反例・正常例・例外の場所の例を置く。検査は毎回、違反例をすべて検出し、正常例を検出しないことを確かめてから、本番のコードを調べる。
- 独自の規則は、コメントで止められないようにする。例外は台帳の「例外の場所」にだけ書く。
- 既成の規則を止めるコメントには理由を書かせ、件数を表示する。
- **例外: Android Lint の `UnspecifiedImmutableFlag` は、理由を書いても止めさせない。** 止めると、`PendingIntent` の指定の漏れ（§8.2）を見逃すためである。止めるコメント（`//noinspection`）と注釈（`@Suppress`・`@SuppressWarnings`・`@SuppressLint`）を、この規則を名指しするものも、ほかの規則とまとめて止めるものも禁止する。独自の規則 `no_mutable_pending_intent` で見つけて失敗にし、この検査だけは、コメントと文字列を除かずに調べる。

---

## 7. 秘密情報・フック

満たす要件: SEC-SUP-03〜05、SEC-KEY-02、TST-CI-04

### 7.1 リポジトリに入れないもの

満たす要件: SEC-SUP-04・05、SEC-KEY-02

| 区分 | 例 |
| --- | --- |
| 録音と試験のデータ | `*.wav`・`*.m4a`・`*.caf`・`*.zip`・`*.sqlite`（`-wal`・`-shm` を含む） |
| 鍵・証明書・秘密情報 | `*.jks`・`*.keystore`・`key.properties`・`*.p12`・`*.cer`・`*.mobileprovision`・`.env` |
| 開発機ごとの設定 | `local.properties`・`xcuserdata/`・Team の識別子を書く設定ファイル |
| 成果物と道具 | `build/`・`.dart_tool/`・`DerivedData/`・`.gradle/`・`.tools/` |

- `.gitignore` に書くだけでなく、これらが追跡されていないことも検査する。`.gitignore` は、強制的な追加で越えられるためである。
- ひな形の `.gitignore` には、録音のデータと iOS の証明書の行がない。最初の作業単位で足す。
- 試験用の音声は、作り方の値から毎回合成する。音声ファイルを置く必要はない（TST-GEN-08）。

### 7.2 フック

満たす要件: SEC-SUP-03、TST-CI-04

| 時点 | 実行するもの | 目安 |
| --- | --- | --- |
| コミットの前 | ステージした内容に対する gitleaks、§7.1 の追跡の検査、整形と独自の規則 | 10 秒以内 |
| プッシュの前 | §8.1 の「プッシュ」の列 | 10 分以内 |

- フックは `.githooks/` に置き、`tools/setup.sh` が有効にする。
- フックを飛ばす指定（`--no-verify`）は使わない。飛ばしても、PR の説明に貼る検査の結果がなければ統合しない。

### 7.3 個人に結び付く値

満たす要件: SEC-SUP-04

Apple の Team の識別子、端末の識別子、開発機の絶対パス、メールアドレスを、リポジトリに入れない。Xcode は、画面で Team を選ぶとプロジェクトのファイルに識別子を書き込むので、書き込まれていたら検査を失敗にする。

---

## 8. 検査と成果物の検査

満たす要件: TST-CI-01〜09、TST-SEC-01・03・04・12、SEC-NET-01、SEC-PRV-03 ／ 決定: BD-DEV-01・10

### 8.1 検査の一覧

満たす要件: TST-CI-01〜09

互いに依存しない検査は並べて実行する。1 つでも失敗したら、全体を失敗とし、失敗した検査をすべて示す。

| 組 | 検査 | 要件 | コミット | プッシュ | PR |
| --- | --- | --- | --- | --- | --- |
| 準備 | 道具と SDK の版、環境変数、利用状況の送信の停止 | TST-CI-05 | — | ○ | ○ |
| 秘密情報 | gitleaks、§7.1 と §7.3 の追跡の検査 | TST-CI-04 | ○ | ○ | ○ |
| 整形と解析 | 3 つの言語の整形、`flutter analyze`、SwiftLint、独自の規則とその試験 | TST-CI-03・09 | 変えた分だけ | ○ | ○ |
| 生成したコード | Pigeon と文言のコードを生成し直して、差分がない | TST-CI-09 | — | ○ | ○ |
| 依存 | ライセンスと取得元の許可リスト、ロックファイル、ビルドフック、台帳との一致 | TST-CI-05 | — | ○ | ○ |
| 単体・結合 | Dart、Swift（Mac の上）、Kotlin（JVM の上） | TST-CI-02 | — | ○ | ○ |
| 端末上の結合 | 境界をまたぐ呼び出しと、つなぎ直し（シミュレーターとエミュレーター） | TST-CI-02 | — | ○ | ○ |
| release ビルド | 両 OS の `prod` と `dev`、Android Lint | TST-CI-01 | — | ○ | ○ |
| 成果物 | §8.2 | TST-CI-06 | — | ○ | ○ |
| 端末上の画面 | シミュレーターとエミュレーターでの画面の操作、シミュレーターでの Swift の中核の試験 | TST-CI-02・08 | — | Swift の中核の試験だけ | ○ |
| カバレッジ | 3 つの言語を分けて測る。最初は警告だけ | TST-CI-07 | — | — | ○ |
| 文書 | ID・相対リンク・節の構成 | NFR-MNT-04 | ○ | ○ | ○ |

- 統合の条件は、**統合するコミットそのもの**に対する「PR」の列の結果とする。結果とコミットのハッシュを PR の説明に貼る。PR を更新したら、やり直す。
- 作業中の変更を混ぜない。コミットの前はステージした内容だけを、プッシュと PR では、対象のコミットを別の作業ツリーに取り出して調べる。
- 検査を弱める変更（規則の削除、許可リストへの追加、対象の除外）は、理由を PR に書く。

### 8.2 成果物の検査

満たす要件: TST-SEC-01・03・04・12、SEC-NET-01・04・05、SEC-APP-03・04、SEC-PRV-03、SEC-KEY-02 ／ 決定: BD-DEV-10

対象は `prod` の release ビルドとする。

| 成果物 | 読み方 | 確かめること |
| --- | --- | --- |
| APK のマニフェストと、参照先の XML | Android SDK の `apkanalyzer` で文字に戻す | [security-requirements.md](../01-requirements/security-requirements.md) §10.1 の表の全項目。権限とコンポーネントが §4.4 と同じ |
| APK の署名 | `apksigner` | 証明書の指紋が台帳と同じ（デバッグ用の鍵でない） |
| APK の中身 | 一覧 | ネイティブのライブラリが許可リストのものだけで、arm64 だけ |
| `.app` の `Info.plist`・entitlements | macOS の標準の道具 | [security-requirements.md](../01-requirements/security-requirements.md) §10.1 の表の全項目。§4.2 と同じ。拡張と、組み込んだ framework も対象にする |
| `.app` のプライバシーマニフェスト | 同上 | §4.2 の申告と、Flutter エンジンの申告だけ |
| iOS の自作の実行ファイル | 参照しているシンボルの一覧 | 通信の API（`URLSession` など）を参照していない。iOS には通信の権限がなく、マニフェストでは確かめられないためである。例外は、下の「モデルの取得の例外」だけとする |
| 両 OS の全ファイル | 文字列の検索 | 試験用の仕掛けの印がない。アプリ ID が台帳の `prod` の値と同じ |

**モデルの取得の例外（P2）**: アプリ自身によるモデルの取得をオーナーが承認した場合（SEC-NET-04）に限り、モデルの取得の型からの、通信の API の参照だけを許す。ほかのコードからの参照は、承認の後も失敗とする（TST-SEC-01 の④）。実行ファイル全体のシンボルの一覧では、どのコードの参照かを見分けられないので、取得の型を別のモジュールに分けるなど、分けて調べる方法を P2 の基本設計で決める。承認されるまで、例外は置かない。

**`PendingIntent` の指定（TST-SEC-12）は、成果物ではなくソースで調べる。** 指定は実行時の引数で、マニフェストには現れないためである。どちらも、見つけたら検査を失敗にする。

| 見つけるもの | 検査 | §8.1 の組 |
| --- | --- | --- |
| `FLAG_MUTABLE` の指定、`UnspecifiedImmutableFlag` を止めるコメントと注釈 | 独自の規則 `no_mutable_pending_intent`（§6.2） | 整形と解析 |
| `FLAG_IMMUTABLE` も `FLAG_MUTABLE` もない | Android Lint の `UnspecifiedImmutableFlag`（S24） | release ビルド |

依存のライブラリの中のものは、この検査では見つからない。依存を足す・上げるときの中身の検査（SEC-SUP-08）で確かめる。

**見つける力を毎回確かめる。** 次の負例の成果物に同じ検査をかける。どの負例も、対象の 1 項目だけを不正にし、ほかの項目は `prod` の正しい状態にする。`dev` の成果物は 3 項目がまとめて違い、1 つの検査が効いていなくても、ほかの検査の失敗に隠れるので、負例に使わない。

| 負例 | 不正にする項目 | 対象 |
| --- | --- | --- |
| アプリ ID | ID を `dev` の値にする | 両 OS |
| 署名 | デバッグ用の鍵で署名する | Android |
| 仕掛けの印 | 試験用の仕掛けの印を入れる | 両 OS |

- 負例ごとに、対象の項目の検査だけが不合格になることを確かめる。不合格にならないか、ほかの項目も不合格になれば、検査が効いていないものとして全体を失敗にする。
- 負例は一時ディレクトリに作り、端末に入れず、検査が終わったら消す。`prod` と同じ ID と鍵を持つものがあり、実データ用のアプリを上書きできるためである。

---

## 9. テストの実行環境

満たす要件: NFR-MNT-02、TST-GEN-01・02・04・08、TST-CI-02・07・08

### 9.1 種類と実行する場所

満たす要件: TST-CI-02・08、NFR-MNT-02・07

| 種類 | 対象 | 場所 | 使うアプリ |
| --- | --- | --- | --- |
| Dart の単体 | `packages/minutes_core/`、`test/` | Mac の上 | — |
| Swift の単体 | `ios/MinutesKit/` | Mac の上と、シミュレーター（どちらも、プッシュと PR） | — |
| Kotlin の単体 | `android/recording-core/`、`:app` の純粋な部分 | JVM の上 | — |
| 端末上の試験 | `integration_test/` | シミュレーター・エミュレーター | `dev` の debug |
| OS のダイアログ | マイクと通知の許可と拒否、Android の保存先の画面 | XCUITest と UI Automator の小さな試験 | `dev` |
| 実機 | TST-DEV 群、TST-SEC の実機の項目 | 所有者の端末 | 仕掛けが要るものは `dev` の release、ほかは `prod`。TST-DEV-13・16 は例外（下の規則） |

- **実機の試験の例外**: 次の 2 つは、仕掛けが要らなくても、実データの入った `prod` では行わない。アプリの入れ直しを伴い、データを失いうるためである。
  - TST-DEV-13（初回の説明と設定画面の説明）: `dev` の release か、実データのない端末に入れた `prod` で行う。帯のない画面の配置は、`prod` を入れ直さずに、設定画面からの読み直しで確かめる（[test-requirements.md](../01-requirements/test-requirements.md) §3.7 の TST-DEV-13 の詳細）。
  - TST-DEV-16（上書きと入れ直しの後のデータ）: 両 OS とも `dev` の release で行う。最初の実録音の前に合格していることが条件である（§3.7 の 4）。
- 端末上の試験は、試験の側の開始点から、偽の部品を渡してアプリを組み立てる。ネイティブ側の差し替え（音声の入力・時計・失敗の注入）は、`dev` のソースにだけ置く（BD-DEV-06）。
- 権限は、試験の前に道具で付与するか取り消す（iOS は `simctl`、Android は `adb`）。道具で付与できないもの（iOS の通知の許可など）は、XCUITest と UI Automator で OS のダイアログを押す。
- OS のダイアログの試験は、`integration_test` では操作できない所だけに絞る。Patrol は使わない（別の道具と、ネイティブ側の設定が増える）。
- iOS の通信の検査（TST-SEC-01 の③）は、端末上の試験で URL の読み込みを差し替え（`URLProtocol`）、録音から文字起こしまでの通信の要求が 0 件であることを確かめる。
- テストの名前か注釈に、要件 ID を入れる（TST-GEN-03）。ID とテストの対応表は、詳細設計に置く。
- 偽の部品は手で書く。差し替えのライブラリ（mocktail）と Robolectric は使わない。境界が抽象の型なので、手で書いて足りる（[architecture.md](architecture.md) §11）。
- 実機の試験の結果は `docs/04-test-records/` に、定めた様式で残す。`dev` で行ったか `prod` で行ったかを観測値に書く。

### 9.2 画面の画像が要るとき

満たす要件: SEC-APP-01、TST-SEC-09 ／ 注意点: [ui.md](ui.md) NS-U-02

Android では `FLAG_SECURE` のため、`dev` のアプリでも画面を撮れない。印を外したビルドは作らず、次で代える。

| 目的 | 方法 |
| --- | --- |
| 配置や見た目の確認 | 開発機の上の部品の試験で、画像を作って比べる（golden）。合成のデータを使う |
| 動作の説明の画像 | iOS のシミュレーターで撮る |
| Android の実機での見え方 | 目で見て、文で記録する（TST-SEC-09 と同じ扱い） |

---

## 10. 最初の作業単位

満たす要件: NFR-MNT-04、CON-08〜10 ／ 決定: BD-DEV-02

| 順 | 作業 | 終わりの条件 |
| --- | --- | --- |
| 1 | 環境: `tools/setup.sh` と `tools/versions` を作る。ひな形のアプリを、Xcode 27.2 で iPhone に、手元の Android に入れて動かす | 両 OS の実機で起動する（組み合わせの確認。§11） |
| 2 | **試作**（製品のコードとは別の、使い捨てのプロジェクトで行う） | 下の 4 件の結果を記録する |
| 3 | プロジェクトの作成: §3 のフレーバーと ID、§4 の設定 | `prod` と `dev` の release ビルドができる |
| 4 | 検査: §6〜§8 のスクリプト・規則・フック | わざと壊した例で、すべての検査が失敗する |
| 5 | SQLite の組み込みと、境界の生成 | 3 つの環境（Mac・iOS・Android）で同じ版の SQLite が開く |

試作で確かめること（詳細設計の前に行う。設計が変わりうるものから先に）:

1. **手元の Android が、日本語のファイル認識に対応するか**（OQ-05、[transcription.md](transcription.md) §4.4）。結果によって、共通エンジンが MVP に入る。
2. Android で、画面とエンジンを破棄しても録音が続くか（[architecture.md](architecture.md) §15）。
3. iOS の Live Activity と継続処理のタスクが、Personal Team で動くか（TST-DEV-11・12）。
4. 上書きと、失効した後の入れ直しで、データが残るかの**予備の確認**。使い捨てのプロジェクトで行うので、結果を TST-DEV-16 の合格として扱わない。TST-DEV-16 は製品の開発用のアプリで行い、合格してから実際の会議を録音する（§3.7 の 4）。OQ-22 の取り出し（§3.6）も、このときに予備として試す。

---

## 11. 断定しない事項

満たす要件: NFR-MNT-01、SEC-SUP-01・07、CON-02・10

| 事項 | 理由 | 確かめ方と、だめだった場合 |
| --- | --- | --- |
| Flutter 3.50.4 で、Xcode 27.2・iOS 27.2 の実機のビルドと起動ができる | 対応の表は iOS 27 までの範囲で、27.2 の実機での確認は書かれていない | §10 の 1。だめなら、Flutter の修正版を待つか、版を上げる |
| 上書きと、失効した後の入れ直しで、データが残る | 公式の保証を見つけていない | TST-DEV-16（§3.7 の 4）。合格するまで、実際の会議を録音しない。入れ直しの前の書き出しは、合格の代わりにしない（失効した後は起動できず、書き出せない）。残らなければ、CON-02 の導入の方法から見直し、オーナーに確かめる |
| `get-task-allow` のない署名を、Personal Team で導入できる | macOS での説明しか確かめていない | §3.6 の 2。だめなら既定の署名を使う |
| Pigeon が作る Swift と Kotlin のコードが、警告をエラーにした設定で通る | 生成したコードは直せない | §10 の 5。通らなければ、生成したコードだけを別のモジュールに分け、そこだけ設定をゆるめる。Swift 6 モードを外す場合は、CON-04 の例外としてオーナーに確かめる |
| 組み込みの Kotlin と新しい DSL で、Flutter のビルドが通る | ひな形が無効にしている | §10 の 3。だめなら、ひな形の値で始めて、Flutter の更新のたびに試す |
| 取得元を 1 か所に集め、すべての依存を検証しても、release ビルドが通る | Flutter の Gradle プラグインは、取得元を自分で足す作りである | §10 の 3。だめなら、足された取得元の一覧を検査で照合する方式に替える |
| Kover が、組み込みの Kotlin のモジュールで動く | 対応の版の範囲が書かれていない | §10 の 4。だめなら、JaCoCo（UD-13）を使う |
| 独自の規則が、すべての違反を見つける | 字句や正規表現の判定には限界がある | 規則の試験、成果物の検査、PR のチェックリストで補う |

---

## 12. セキュリティ

満たす要件: SEC-NET-01・05・06、SEC-DAT-03・04、SEC-APP-03・04、SEC-PRV-03、SEC-KEY-02、SEC-SUP-01〜05・07〜09

### 12.1 取得から導入までの流れ

満たす要件: SEC-SUP-01・07、SEC-KEY-02

```mermaid
flowchart LR
    subgraph OUT["外の配布元"]
        PUB["pub.dev"]
        MVN["google・Maven Central<br/>Plugin Portal"]
        TOOL["Flutter・道具・SQLite の<br/>公式の配布"]
    end
    subgraph MAC["所有者の Mac"]
        VER{"SHA-256 と許可リスト"}
        SRC["リポジトリ"]
        BLD["release ビルド"]
        KEY["リリースの鍵<br/>リポジトリの外"]
        ART{"成果物の検査"}
    end
    PHONE["所有者の端末<br/>D1〜D4"]
    PUB --> VER
    MVN --> VER
    TOOL --> VER
    VER -->|"一致"| BLD
    SRC --> BLD
    KEY --> BLD
    BLD --> ART
    ART -->|"合格。上書きだけ"| PHONE
```

### 12.2 脅威と対策

満たす要件: SEC-NET-01、SEC-DAT-03、SEC-APP-03・04、SEC-KEY-02、SEC-SUP-01〜05・07〜09

| 脅威 | 対策 | 残る危険 |
| --- | --- | --- |
| T-10・15 依存とプラグイン | 直接の依存を 7 つと SQLite に絞る。版と SHA-256 を固定する。成果物で、足されたものを見つける | 固定した版そのものにある問題。版を上げるときに見直す |
| T-11 秘密情報 | gitleaks、追跡の検査、鍵をリポジトリの外に置く | 鍵の控えの管理は、所有者による |
| T-14 デバッグできるビルド | `prod` は release だけ。開発用と ID を分ける | iOS の開発用の署名（§3.6） |
| T-13 ほかのアプリ（Android） | AndroidX の公開された受信口を取り除く。許可リストで照合する | — |
| T-02・03 バックアップと通信 | マニフェスト・`Info.plist`・参照先の XML を成果物で調べる | iOS の通信は、静的解析と実機の確認（TST-SEC-02、TST-DEV-07）に頼る |
| 開発の操作による録音の消失 | 導入を専用のスクリプトに限る（BD-DEV-05） | OS の画面からの削除。画面の説明で知らせる（[ui.md](ui.md) §4.7） |

### 12.3 設計と実装で必ず確かめる注意点

満たす要件: SEC-APP-03、SEC-KEY-02、SEC-SUP-05・08

| 番号 | 注意点 | 確かめる工程 |
| --- | --- | --- |
| NS-D-01 | `prod` のアプリに、`flutter install`・`flutter run`・`adb uninstall`・`pm clear` を使わない。手順書とスクリプトにも書かない | レビュー・規則 |
| NS-D-02 | 検査のスクリプト・許可リスト・規則を変える PR では、検査が弱くなっていないかを最初に見る | レビュー |
| NS-D-03 | 依存を足す・上げるときは、成果物の検査の差分を PR に貼る | 依存の追加時 |
| NS-D-04 | 実機で録音した音声・画面の画像・端末の識別子を、試験の記録・Issue・PR に貼らない | レビュー |
| NS-D-05 | 実データの入った端末で、開発用のアプリの試験をする前に、書き出しと入れ直しの日を確かめる | 実機の試験の前 |

---

## 13. テスト観点

満たす要件: TST-CI-01〜09、TST-SEC-01・03・04・12・13

| 対象 | 観点 | 対応する試験 |
| --- | --- | --- |
| 独自の規則 | 違反例を見つけ、正常例を見つけない。例外の場所の外では見つける | TST-CI-03 |
| 秘密情報と追跡 | 試験用の鍵の形の文字列、音声ファイル、証明書を強制的に足して失敗する | TST-CI-04 |
| 依存 | 許可リストにないパッケージ・ライセンス・フック・取得元を足して失敗する。ロックファイルを 1 文字変えて失敗する。17 の系列でも、記録と違う版か配布元の JDK を指定すると失敗する | TST-CI-05 |
| 成果物 | §8.2 の項目を 1 つずつ壊した成果物で、その項目の検査だけが失敗する。アプリ ID・署名・仕掛けの印も、`dev` の成果物でまとめて確かめず、負例を分ける | TST-SEC-03・04・12 |
| 導入 | 署名の違うアプリ・古い番号のアプリを上書きしようとして、アンインストールせずに止まる（開発用のアプリで行う）。`dev` を指定して `prod` の成果物を入れようとすると、導入の前に止まる | §3.7 の 4 |
| 上書きと失効の後の入れ直し | 会議・設定・DB・文字起こしの版が残り、復旧が誤って動かない | TST-DEV-16 |
| 開発の道具 | `prod` に DevTools・`run-as` が使えない。データの取り出しの結果を記録する | TST-SEC-13 |

| 番号 | 注意点 | 対応する試験 |
| --- | --- | --- |
| NT-D-01 | 検査の所要時間を記録する。目安（§7.2）を超えたら、検査を減らさずに分けて並べる | TST-CI 群 |
| NT-D-02 | 「検査に合格した」と「実機で確かめた」を分けて記録する | [test-requirements.md](../01-requirements/test-requirements.md) §6 |
| NT-D-03 | 導入の試験は、実データのない端末か、開発用のアプリだけで行う | §3.7 |

---

## 14. 詳細設計への申し送り

満たす要件: —（引き継ぎ事項）

- 各スクリプトの引数・終了の番号・出力の形と、`tools/versions`・許可リスト・`tools/release-identity.json` の形式を決める。
- フレーバーごとの Xcode の構成と、`prod` の印の渡し方を決める。
- 成果物の検査の負例（§8.2）の作り方を決める。
- 独自の規則の対象のディレクトリ（「永続化したデータと境界の値を読む型」など）と、例外の場所の一覧を決める。
- 許可リストの確定（権限・コンポーネント・用途の文・理由コード・ネイティブのライブラリ・entitlements）。
- Gradle の wrapper を管理に入れるかを決める（ひな形は管理外にし、Flutter の道具が入れ直す）。
- ライセンスの表示に足す、ネイティブの依存と SQLite の文を決める。
- 差し替えの入口の一覧と、試験の開始点の作り方を決める。

---

## 15. 出典

満たす要件: —

確認日は、別に書いたものを除き 2026-12-30。

| 番号 | 出典 |
| --- | --- |
| S1 | Apple の会員の種類の比較（Personal Team の上限）: <https://developer.apple.com/support/compare-memberships/> |
| S2 | Flutter 3.50.4 のソース（`flutter install`）: <https://github.com/flutter/flutter/blob/3.50.4/packages/flutter_tools/lib/src/commands/install.dart> |
| S3 | Flutter 3.50.4 のソース（Android への導入）: <https://github.com/flutter/flutter/blob/3.50.4/packages/flutter_tools/lib/src/android/android_device.dart> |
| S4 | Flutter 3.50.4 の Android の組み込みライブラリの依存の一覧（配布元の POM）と、間接的な依存も含めた AndroidX の配布ファイルのマニフェスト: <https://storage.googleapis.com/download.flutter.io/io/flutter/flutter_embedding_release/1.0.0-9cd60c2018612c4602571f959abc20236181c996/flutter_embedding_release-1.0.0-9cd60c2018612c4602571f959abc20236181c996.pom>、<https://dl.google.com/android/maven2/androidx/profileinstaller/profileinstaller/1.3.1/profileinstaller-1.3.1.aar> |
| S5 | Dart SDK 3.14.4 のソース（解析のプラグインの用意）: <https://github.com/dart-lang/sdk/blob/3.14.4/pkg/analysis_server/lib/src/plugin/plugin_manager.dart> |
| S6 | Gradle の依存の検証: <https://docs.gradle.org/9.5.0/userguide/dependency_verification.html> |
| S7 | Flutter 3.50.4 のソース（Gradle プラグインのビルド）: <https://github.com/flutter/flutter/tree/3.50.4/packages/flutter_tools/gradle> |
| S8 | Gradle のプラグインの取得元の既定: <https://docs.gradle.org/9.5.0/userguide/plugins_intermediate.html> |
| S9 | detekt の対応の表: <https://detekt.dev/docs/introduction/compatibility/> |
| S10 | 組み込みの Kotlin への移行: <https://docs.flutter.dev/release/breaking-changes/migrate-to-built-in-kotlin> |
| S11 | Flutter 3.50.4 のソース（`flutter_test` の依存）: <https://github.com/flutter/flutter/blob/3.50.4/packages/flutter_test/pubspec.yaml>、`test` の版の一覧: <https://pub.dev/packages/test/versions> |
| S12 | アプリ ID に使える文字: <https://developer.apple.com/documentation/bundleresources/information-property-list/cfbundleidentifier>、<https://developer.android.com/build/configure-app-module> |
| S13 | Android のアプリの署名: <https://developer.android.com/studio/publish/app-signing> |
| S14 | `adb` の説明: <https://developer.android.com/tools/adb> |
| S15 | Flutter 3.50.4 のソース（iOS のエンジンのプライバシーマニフェスト）: <https://github.com/flutter/flutter/blob/3.50.4/engine/src/flutter/shell/platform/darwin/ios/framework/PrivacyInfo.xcprivacy>、理由コードの一覧: <https://developer.apple.com/documentation/bundleresources/app-privacy-configuration/nsprivacyaccessedapitypes/nsprivacyaccessedapitype> |
| S16 | Flutter を既存の Android アプリに組み込む手順（取得元の設定）: <https://docs.flutter.dev/add-to-app/android/project-setup> |
| S17 | Flutter の利用状況の送信: <https://docs.flutter.dev/reference/crash-reporting>、<https://github.com/flutter/flutter/blob/3.50.4/packages/flutter_tools/lib/src/reporting/unified_analytics.dart> |
| S18 | フレーバー: <https://docs.flutter.dev/deployment/flavors>、<https://docs.flutter.dev/deployment/flavors-ios> |
| S19 | Dart の workspace: <https://dart.dev/tools/pub/workspaces> |
| S20 | SQLite の配布: <https://www.sqlite.org/download.html> |
| S21 | `get-task-allow` の説明（macOS）: <https://developer.apple.com/documentation/security/resolving-common-notarization-issues> |
| S22 | `apkanalyzer`: <https://developer.android.com/tools/apkanalyzer> |
| S23 | 署名の情報（プロビジョニングプロファイル）の中身: <https://developer.apple.com/documentation/technotes/tn3125-inside-code-signing-provisioning-profiles> |
| S24 | Android Lint の `UnspecifiedImmutableFlag`（2026-12-31 確認）: <https://googlesamples.github.io/android-custom-lint-rules/checks/UnspecifiedImmutableFlag.md.html> |
| S25 | `dart pub get` の `--enforce-lockfile`（2026-12-31 確認）: <https://dart.dev/tools/pub/cmd/pub-get> |
| S26 | Android Gradle Plugin 9.3 の変更点（必要な Gradle と JDK、9.3.2 と 9.3.3 で直った不具合。2026-12-31 確認）: <https://developer.android.com/build/releases/agp-9-3-0-release-notes> |
| S27 | Eclipse Temurin 17.0.21.1+2 の配布（版と SHA-256。2026-12-31 確認）: <https://github.com/adoptium/temurin17-binaries/releases/tag/jdk-17.0.21.1%2B2> |
