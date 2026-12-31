# MinutesMobile Flutter 版 依存・ライセンス・費用の台帳

| 項目 | 内容 |
| --- | --- |
| 版 | 1.0（初版） |
| 作成日 | 2026-12-30 |
| 参照元 | iOS 版と Android 版の `docs/01-requirements/dependencies-and-costs.md`。参照時点は [../README.md](../README.md) §1 |
| 関連文書 | [requirements.md](requirements.md)・[security-requirements.md](security-requirements.md)・[test-requirements.md](test-requirements.md) |
| ID 規約 | [../README.md](../README.md) §3 |

**運用ルール（UD-05）**: ライブラリは最新の安定版を使い、サードパーティー製品は無償のものに限る。**費用が発生するものは、オーナーの確認を得るまで採用しない。**

**現在の状態（2026-12-30）**: 基本設計で、採用する依存と版を決めた（§3.2〜3.4 の「採用」の表）。Flutter のプロジェクトを作るときに入れる。SQLite はパブリックドメインで、許可した種類のライセンスに当たらないので、オーナーの承認を得た（UD-21）。JDK（Eclipse Temurin）は GPL-2.0 なので、オーナーの承認を待っている（§3.3）。費用が発生するものは採用していない。

## 1. 費用が発生しうる項目（COST）

費用は 2026-12-30 に公式のページで確かめた目安であり、採用の前に確かめ直す。オーナーが承認したら、状態を「承認（日付・範囲）」にし、[../README.md](../README.md) §5 に UD として記録する。

| ID | 項目 | 費用 | いつ必要か | 状態 |
| --- | --- | --- | --- | --- |
| COST-01 | Apple Developer Program | 年額 99 米ドル（<https://developer.apple.com/programs/whats-included/>） | TestFlight・App Store で配布するとき。Personal Team の制約（約 7 日での署名の失効、使えない capability）を外したいとき | 使わない（UD-02） |
| COST-02 | GitHub Actions | 公開リポジトリの標準のランナーは無償。非公開のリポジトリでは、毎月の無料の枠を超えた分が課金される。詳細は下による | CI をクラウドで動かすとき | MVP では使わない（BD-DEV-01）。ローカルの Mac で検査する（[test-requirements.md](test-requirements.md) §4、[dev-environment.md](../02-basic-design/dev-environment.md) §8）。後で使うときは、費用を確かめ直す |
| COST-03 | Xcode Cloud | COST-01 の会員は、月 25 時間まで追加の費用がない。それを超える契約は月 49.99 米ドルから（<https://developer.apple.com/xcode-cloud/>） | COST-01 を契約し、クラウドでビルドするとき | 使わない（COST-01 が前提） |
| COST-04 | 有償の SDK・有償版（商用の音声認識の SDK、Argmax Pro SDK など） | 製品による | — | 使わない |
| COST-05 | 利用の条件が付いたモデルの重み（商用の制限・申請制・独自の利用規約） | 製品による | 共通エンジン（FR-STT-11）や端末内 LLM（FR-SUM-01）のモデルを選ぶとき | 要確認（採用の前に個別に確かめる） |
| COST-06 | 実機の試験に使う追加の端末・周辺機器（Bluetooth のヘッドセット、端末内 LLM に対応した機種など） | 機器による | OQ-05・06・13 の確認と、TST-DEV 群の試験 | 要確認 |
| COST-07 | Google Play の開発者アカウントの登録 | 25 米ドル（1 回。<https://support.google.com/googleplay/android-developer/answer/6112435?hl=en>）。限定配布のアカウントは無料で、最大 50 台（<https://support.google.com/android-developer-console/answer/16561738?hl=en>） | Google Play で配布するとき。限定配布は、ADB で自分の端末へ導入できなくなったときの代わりになりうる（OQ-15） | 使わない（UD-02） |
| COST-08 | クラウドの端末での試験（Firebase Test Lab など） | 1 日ごとの無料の枠を超えた分は、実機 1 時間 5 米ドル、仮想の端末 1 時間 1 米ドル（<https://firebase.google.com/docs/test-lab/usage-quotas-pricing>） | 実機の試験を外部の端末で行うとき | 使わない（試験の音声とデータを外部へ送らない） |
| COST-09 | Gradle の有償のサービス（Develocity・ビルドスキャン） | 製品による。ビルドの情報の外部への送信も伴う | — | 使わない（SEC-SUP-07） |
| COST-10 | Flutter 向けの有償のサービス（ビルドと配布の Codemagic、ストアを通さずに更新する Shorebird など） | Codemagic: 個人は月 250 分まで無料、超えた分は Mac で 1 分 0.095 米ドルから（<https://codemagic.io/pricing/>）。Shorebird: 月 5,000 回の更新まで無料、有償のプランは月 20 米ドルから（<https://shorebird.dev/pricing/>） | iOS のビルドをクラウドで行うとき | 使わない。ストアを通さない更新は、アプリの通信が前提になり、SEC-NET-01 と両立しない |

#### COST-02 の詳細（GitHub Actions）

- GitHub Free の毎月の無料の枠は、計算の利用が 12 米ドル分、成果物の保存が 500 MB、キャッシュがリポジトリごとに 10 GB である。
- 標準のランナーの単価は、Linux（2 コア・x64）が 1 分 0.006 米ドル、macOS が 1 分 0.062 米ドルで、macOS は約 10 倍になる。iOS の検査には macOS が要る。12 米ドル分を macOS だけで使うと、約 190 分で尽きる。
- 支払い方法を登録していなければ、枠を使い切った時点で止まり、課金されない。
- 大きなランナーは、公開リポジトリでも課金される。
- 出典: <https://docs.github.com/en/billing/concepts/product-billing/github-actions>、<https://docs.github.com/en/billing/reference/actions-runner-pricing>

## 2. OS・SDK の標準の機能（追加の依存なし）

最優先で使う（NFR-MNT-03）。採否は基本設計で決めた。使わないと決めたものは、注意点に「使わない」と書く。

### 2.1 Flutter SDK・Dart SDK

| 機能 | 用途 | フェーズ | 注意点 |
| --- | --- | --- | --- |
| ウィジェット | 画面 | MVP | SDK の中の Material の部品は、Flutter 3.50 で非推奨になった。`material_ui` を使う（§3.2） |
| `ChangeNotifier`・`ValueListenable`・`InheritedWidget` | 状態管理（UD-20） | MVP | 外部のライブラリは使わない（BD-ARC-15） |
| `flutter_localizations`・`flutter gen-l10n` | 画面の文字列（NFR-L10N-01） | MVP | `intl` を伴う（Flutter 3.50.4 が求める版は `^0.20.3`） |
| `dart:isolate` | 重い処理を画面の処理から切り離す | MVP | — |
| `dart:ffi` | 共通エンジン（FR-STT-11）の呼び出し | OQ-16 による | MVP では直接は使わない（`sqlite3` が中で使う） |
| `pubspec.yaml` の `environment` | Flutter SDK の版の固定（SEC-SUP-01） | MVP | `flutter: 3.50.4` のように 1 つの版だけを許すと、違う版では依存の取得に失敗する。上限が効くのは、言語の版が 3.9 以上のとき（<https://dart.dev/tools/pub/pubspec>）。版を管理する道具（FVM など）は要らない見込みである |
| `dart format`・`flutter analyze` | 整形・静的解析（TST-CI-09） | MVP | 独自の規則は、自作の道具で調べる（BD-DEV-09）。公式の analyzer プラグイン（<https://dart.dev/tools/analyzer-plugins>）は、版を固定できないため使わない |
| `flutter_test` | 単体・画面のテスト | MVP | `fake_async` と `clock` を自分の依存として持つので、仮想時間の試験（TST-GEN-01）のために新しいコードは増えない |
| `integration_test` | 端末の上のテスト | MVP | 権限のダイアログなど、OS の画面は操作できない（XCUITest と UI Automator で補う） |
| `LicenseRegistry`・`LicensePage` | ライセンスの表示 | MVP | 自動で集まるのは、各パッケージの直下の LICENSE である。ネイティブの依存の分は、含まれるかを確かめ、足りなければ足す（<https://api.flutter.dev/flutter/foundation/LicenseRegistry-class.html>） |

### 2.2 iOS（Swift から使う）

| フレームワーク | 用途 | フェーズ | 注意点 |
| --- | --- | --- | --- |
| AVFoundation（`AVAudioEngine`・`AVAudioSession`） | 録音・再生 | MVP | 割り込みと経路の変更の通知に対応する（FR-INT 群）。録音の 16 kHz への変換は自作し、`AVAudioConverter` は使わない（BD-REC-03） |
| Speech（`SpeechAnalyzer`・`SpeechTranscriber`・`AssetInventory`） | 端末内の文字起こし | MVP | 言語アセットは OS が取得する（SEC-NET-03） |
| CryptoKit | SHA-256 | MVP | — |
| SQLite・zlib（OS 同梱） | — | — | 使わない。DB は Dart だけが開き（UD-18）、通常の書き出しの ZIP も Dart で作る（BD-EXP-01）。緊急の書き出しの ZIP は、Swift で自作する（[export.md](../02-basic-design/export.md) §7） |
| OSLog | ログ | MVP | 値の公開の範囲を指定する（SEC-LOG 群） |
| BackgroundTasks | 文字起こしの継続（OQ-03） | MVP | Personal Team で動くかは実機で確かめる（TST-DEV-11） |
| ActivityKit・WidgetKit | ロック画面での録音の状態（OQ-04） | MVP | 見た目は Swift のウィジェット拡張で作る。Push は使わない。Personal Team で動くかは実機で確かめる（TST-DEV-12） |
| UserNotifications | 中断を知らせるローカル通知 | MVP | Push 通知は使わない |
| UIKit | 共有シート、ペーストボード、サードパーティー製のキーボードの拒否 | MVP | SEC-PLT-01・06 |
| Synchronization | 録音のバッファの原子操作 | MVP | — |
| LocalAuthentication | アプリのロック | P2 | SEC-APP-02 |
| FoundationModels | 端末内の要約 | P2 | 端末内のモデルだけを使う（SEC-NET-02） |
| Swift Testing・XCTest | ネイティブ側のテスト | MVP | Xcode に含まれる |

### 2.3 Android（Kotlin から使う）

| API | 用途 | フェーズ | 注意点 |
| --- | --- | --- | --- |
| `AudioRecord`・`AudioManager`・`AudioDeviceCallback` | 録音・入力の経路・無音化の検出 | MVP | OQ-11 |
| `SpeechRecognizer`（端末内の認識） | 文字起こし | MVP | 認識モデルは認識サービスが取得する（SEC-NET-03）。端末内で完結しない認識は使わない（SEC-NET-01） |
| `Service`・`NotificationManager` | フォアグラウンドサービス・常駐通知 | MVP | OQ-04 |
| `JobScheduler` | — | — | 使わない。文字起こしは、上限時間のあるフォアグラウンドサービスで続ける（BD-STT-10） |
| `android.database.sqlite` | — | — | 使わない。DB は Dart だけが開く（UD-18） |
| `MessageDigest`・`java.util.zip` | SHA-256、緊急の書き出しの ZIP | MVP | 通常の書き出しの ZIP は Dart で作る（[export.md](../02-basic-design/export.md) §4・§7） |
| `org.json` | — | — | 使わない。録音の中核は Android に依存しないモジュールに置くので、`kotlinx-serialization-json` を使う（BD-DEV-07） |
| `StorageManager`・`StatFs` | 空き容量 | MVP | OQ-08 |
| `android.system.Os` | ファイルの同期・名前の変更と、失敗の理由の取得 | MVP | FR-SAV 群 |
| `PowerManager`・`ActivityManager`・`ApplicationExitInfo` | 温度・省電力・背面の制限の状態、前回の終了の理由 | MVP | FR-INT-08、FR-RCV-05 |
| `ClipboardManager` | コピー | MVP | コピーの型の中だけで使う（SEC-PLT-01） |
| `BiometricPrompt` | アプリのロック | P2 | SEC-APP-02 |
| `TextToSpeech` | 試験用の合成音声 | MVP（試験） | TST-GEN-08 |

### 2.4 利用の条件

Xcode・iOS SDK と Android Studio・Android SDK は無償だが、それぞれの利用許諾に同意して使う。Android SDK の利用許諾は、使用料のない利用を許し、用途を Android の互換の実装に向けたアプリの開発に限る（<https://developer.android.com/studio/terms> の §3.1・§3.2）。どちらも開発の前提で、アプリに組み込む依存ではない。

## 3. ライブラリと開発ツールの台帳

### 3.1 台帳の書き方

- 版・公開日・ライセンスは 2026-12-30 に確かめた。出典は製品名のリンク先（Dart のパッケージは pub.dev、AndroidX は Google の Maven、ほかは GitHub）である。3 か月以上経ったら、設計の着手時に確かめ直す。
- 採用したものは、§3.2〜3.4 の始めの「採用」の表に、1 件を 1 行で書く。列は、製品・用途と要件の ID・ライセンス・版・組み込み方・費用・通信・保守の状況・ネイティブ側の検査の結果（SEC-SUP-08）とし、確認日も書く。どの行でも同じ内容は、表の前にまとめて書いてよい。
- **「見送った候補」と §3.5 の製品は、費用・通信・保守の状況（§4 の手順 2・4・7）が未確認である。** 採るときは、§4 の手順で確かめて記録する（SEC-SUP-02）。
- 採用したものは、機械で照合する許可リスト（`tools/dependency-allowlist.json`。実装の最初に作る）にも、同じ PR で足す（TST-CI-05）。

### 3.2 アプリに組み込むもの（MVP）

前提となる [Flutter SDK](https://docs.flutter.dev/install/archive)（Dart SDK を含む）は 3.50.4（Dart 3.14.4。2026-12-21 公開）で、ライセンスは BSD-3-Clause である。固定の方法は [dev-environment.md](../02-basic-design/dev-environment.md) §2.1 で決めた（CON-08・10）。

#### 採用（直接の依存）

BD-ARC-16・BD-DEV-07 で決めた。2026-12-30 に、Dart の 4 件は配布物の中身と LICENSE を、Kotlin の 3 件は配布元の LICENSE を直接読んで確かめた。どの行にも共通の結果は次のとおり。

- 費用: かからない。
- アプリの実行中の通信: ない。
- 既知の脆弱性: この版に当たるものはなかった（<https://osv.dev/> への照会）。SQLite は、公式の一覧（<https://www.sqlite.org/cves.html>）で不具合と認められたものが、すべて 3.54.0 までに直っている。
- ビルド済みのバイナリ: Dart の 4 件には入っていない。

| 製品 | 用途と要件の ID | ライセンス | 版（公開日） | 組み込み方 | ビルドのときの処理・ネイティブ側の検査 | 保守の状況 |
| --- | --- | --- | --- | --- | --- | --- |
| [sqlite3](https://pub.dev/packages/sqlite3) | DB（UD-18、FR-SAV-03） | MIT | 3.9.4（2026-12-23） | Dart のパッケージ | ビルドフックを持つ。**既定ではビルド中に GitHub からバイナリを取得する**ので、リポジトリのソースをコンパイルする指定に変える（SEC-SUP-07）。権限・コンポーネント・プラットフォームのディレクトリはない | 発行者は確認済み（simonbinder.eu） |
| [SQLite](https://www.sqlite.org/copyright.html) | DB の本体 | パブリックドメイン（UD-21。2026-12-30 に承認） | 3.55.0（2026-12-07） | C のソース 1 ファイルを `third_party/sqlite/` に置き、`sqlite3` のフックでコンパイルする | 自分でコンパイルする。版の確認は [storage.md](../02-basic-design/storage.md) §7。拡張の読み込みを無効にするなどの設定は、詳細設計で決める | 公式の配布元（sqlite.org） |
| [crypto](https://pub.dev/packages/crypto) | Dart 側での SHA-256（SEC-INT-01・03） | BSD-3-Clause | 3.0.8（2026-10-26） | Dart のパッケージ | なし | 同（dart.dev） |
| [material_ui](https://pub.dev/packages/material_ui) | 画面の部品（NFR-UX 群） | BSD-3-Clause | 1.14.0（2026-12-14） | Dart のパッケージ | なし | 同（flutter.dev） |
| [intl](https://pub.dev/packages/intl) | 日時の書式と文言（NFR-L10N-01） | BSD-3-Clause | 0.20.3（2026-06-25） | Dart のパッケージ | なし | 同（dart.dev） |
| [Kotlin の標準ライブラリ](https://github.com/JetBrains/kotlin/releases/tag/v2.4.20) | 言語の標準ライブラリ（CON-04） | Apache-2.0 | 2.4.20（2026-09-07） | Maven Central | なし。最新は 2.5.0 だが、版は CON-10 の範囲に合わせる | 公式の配布元（JetBrains） |
| [kotlinx-coroutines](https://github.com/Kotlin/kotlinx.coroutines/releases)（core・android） | 非同期の処理（TST-GEN-01） | Apache-2.0 | 1.11.0（2026-05-08） | Maven Central | なし | 同上 |
| [kotlinx-serialization-json](https://github.com/Kotlin/kotlinx.serialization/releases) | 録音の記録の読み書き（SEC-INP-03） | Apache-2.0 | 1.13.0（2026-11-11） | Maven Central | コンパイラーのプラグインは使わない（[dev-environment.md](../02-basic-design/dev-environment.md) §5.1） | 同上 |

- iOS のネイティブ側は、OS のフレームワーク（§2.2）だけを使う。サードパーティー製品はない。
- **ネイティブのコード・権限・コンポーネントを持つ Flutter のプラグインは、1 つも使わない。**

#### 間接的な依存

版は、公開されている制約から求めた見込みである。プロジェクトを作るときのロックファイルで確定し、許可リストと照合する。

| 引き込むもの | 内容 | ライセンスと検査の結果 |
| --- | --- | --- |
| Dart（アプリのコードに入りうるもの） | `cupertino_ui` 1.1.8、`material_color_utilities` 0.13.0、`characters` 1.4.1、`collection` 1.19.1、`listen` 1.0.1、`meta` 1.19.0、`vector_math` 2.4.4、`typed_data` 1.4.0、`ffi` 2.2.0、`clock` 1.1.3、`path` 1.9.1、`web` 1.1.2 | BSD-3-Clause。`clock`・`material_color_utilities` は Apache-2.0。ネイティブのコードはない |
| Dart（`sqlite3` のビルドフックだけが使うもの） | `hooks` 2.2.0、`code_assets` 2.2.0、`native_toolchain_c` 0.19.7 と、それらが使う 12 件 | BSD-3-Clause。`yaml` は MIT。ビルドフックを持つのは `sqlite3` だけである |
| Android（Flutter の組み込みライブラリが使うもの） | AndroidX（lifecycle・fragment・core・window・startup・profileinstaller など）、`relinker` 1.4.5、`jspecify` 1.0.0 など、合わせて 43 件 | すべて Apache-2.0（POM の記載）。公開された受信口 `ProfileInstallReceiver` を足すので、マニフェストで取り除く（[dev-environment.md](../02-basic-design/dev-environment.md) §4.4） |

#### 見送った候補

| 製品 | 用途 | ライセンス | 版（公開日） | 見送った理由 |
| --- | --- | --- | --- | --- |
| [flutter_riverpod](https://pub.dev/packages/flutter_riverpod)・[flutter_bloc](https://pub.dev/packages/flutter_bloc) | 状態管理 | MIT | 3.5.0（2026-11-06）・9.1.4（2026-12-16） | 標準の機能で足りる（UD-20） |
| [sqflite](https://pub.dev/packages/sqflite) | DB | BSD-2-Clause | 2.4.8（2026-12-18） | OS ごとに違う版の SQLite を使い、開発機で同じ条件の試験ができない。プラグインである |
| [drift](https://pub.dev/packages/drift) | DB。型付きの問い合わせ | MIT | 2.36.0（2026-12-09） | 表は 5 つで、コードの生成を増やすほどではない |
| [path_provider](https://pub.dev/packages/path_provider) | 保存先の取得 | BSD-3-Clause | 2.1.7（2026-12-17） | 場所はネイティブ側の型が決め、`prepareStorage` で渡す（BD-ARC-03） |
| [share_plus](https://pub.dev/packages/share_plus) | 共有シート | BSD-3-Clause | 13.3.1（2026-10-01） | Android では共有シートを使わない（BD-EXP-02）。iOS は少しの呼び出しで足りる |
| [permission_handler](https://pub.dev/packages/permission_handler) | マイクと通知の権限 | MIT | 13.1.1（2026-12-07） | 要る権限は 2 つだけで、境界の 1 つの命令で足りる |
| [just_audio](https://pub.dev/packages/just_audio)・[audio_session](https://pub.dev/packages/audio_session) | 原音の再生 | Apache-2.0 と MIT・MIT | 0.10.6・0.2.4（どちらも 2026-06-29） | 再生は Chunk の WAV を順に鳴らすだけである。音声の設定を、録音の側と取り合わないようにする |
| [AndroidX core-ktx](https://dl.google.com/android/maven2/androidx/core/core-ktx/maven-metadata.xml) | OS の版の違いの吸収 | Apache-2.0 | 1.20.0（2026-12-30 確認） | 対応する OS が新しく（API 34 以上）、フレームワークの API を直接使えば足りる |
| [WorkManager](https://dl.google.com/android/maven2/androidx/work/work-runtime-ktx/maven-metadata.xml) | 文字起こしのバックグラウンド実行 | Apache-2.0 | 2.12.0（2026-12-30 確認） | 通信の状態を調べる権限（ACCESS_NETWORK_STATE）を加える（SEC-NET-01、BD-STT-10） |

### 3.3 開発ツール（アプリに組み込まない）

#### 採用

どれも費用はかからない。Dart のパッケージは、間接的な依存も含めた 62 件（§3.4 の `test` と `fake_async` を含む）の LICENSE を配布物から読み、BSD-3-Clause・MIT・Apache-2.0 だけであること、ビルドフックとビルド済みのバイナリがないことを確かめた（2026-12-30）。コマンドの道具が通信しないことは、入れるときに、通信を止めた状態で動かして確かめる。

| 製品 | 用途 | ライセンス | 版（公開日） | 固定の方法・注意点 |
| --- | --- | --- | --- | --- |
| [pigeon](https://pub.dev/packages/pigeon) | ネイティブ境界のコードの生成（NFR-MNT-06、BD-ARC-08） | BSD-3-Clause | 32.0.0（2026-12-29） | `pubspec.lock` |
| [flutter_lints](https://pub.dev/packages/flutter_lints) | Dart の静的解析の規則（NFR-MNT-01） | BSD-3-Clause | 6.0.0（2025-05-27） | 同上 |
| [analyzer](https://pub.dev/packages/analyzer) | Dart の独自の規則（BD-DEV-09） | BSD-3-Clause | 14.8.0（2026-12-16） | 同上。`tools/checks` だけが使う |
| [xml](https://pub.dev/packages/xml)・[yaml](https://pub.dev/packages/yaml) | 設定と成果物の検査（BD-DEV-10） | MIT | 7.4.0（2026-12-25）・3.1.4（2026-08-28） | 同上 |
| [SwiftLint](https://github.com/realm/SwiftLint/releases) | Swift の静的解析と独自の規則 | MIT | 0.65.1（2026-08-21） | 下の SHA-256 |
| [SwiftFormat](https://github.com/swiftformat/SwiftFormat/releases) | Swift の整形 | MIT | 0.64.8（2026-12-06） | 下の SHA-256。配布元は GitHub の `nicklockwood` から `swiftformat` に移った |
| [ktfmt](https://github.com/Kotlin/ktfmt/releases) | Kotlin の整形 | Apache-2.0 | 0.65.1（2026-11-25） | 下の SHA-256 |
| [gitleaks](https://github.com/gitleaks/gitleaks/releases) | 秘密情報の検出（SEC-SUP-03） | MIT | 8.30.1（2026-03-21） | 下の SHA-256。コマンドの道具を直接使う（§3.6） |
| [Gradle](https://github.com/gradle/gradle/releases/tag/v9.5.0) | Android のビルド | Apache-2.0 | 9.5.0（2026-04-28） | 下の SHA-256。最新は 9.9.4 だが、版は CON-10 の範囲に合わせる |
| [Eclipse Temurin](https://github.com/adoptium/temurin17-binaries/releases/tag/jdk-17.0.21.1%2B2)（JDK） | Android のビルドと、Kotlin の検査・テストの実行 | GPL-2.0（Classpath Exception 付き）。**オーナーの承認待ち（UD-05）。承認されるまで導入しない** | 17.0.21.1+2（2026-11-18。2026-12-31 確認） | 下の SHA-256。配布元は Eclipse Adoptium。最新の長期サポートの系列は 25 だが、Android Gradle Plugin 9.3 が既定とする 17 の系列に合わせる（[dev-environment.md](../02-basic-design/dev-environment.md) §2.1） |
| [Android Gradle Plugin](https://dl.google.com/android/maven2/com/android/tools/build/gradle/maven-metadata.xml)（Android Lint を含む） | Android のビルド・静的解析 | Apache-2.0 | 9.3.3（2026-09-17） | Gradle の検証メタデータ。最新は 9.5.3 だが、版は CON-10 の範囲に合わせる。ひな形の版（9.3.1）は、JDK 17 で Lint が異常終了することがあるので使わない（[dev-environment.md](../02-basic-design/dev-environment.md) §2.1） |
| [Kover](https://github.com/Kotlin/kotlinx-kover/releases) | Kotlin のカバレッジ（TST-CI-07） | Apache-2.0（POM の記載。リポジトリの直下に LICENSE が見当たらない） | 0.9.11（2026-09-29） | 同上。組み込みの Kotlin で動くかは未確認。動かなければ JaCoCo にする |

#### 配布ファイルの SHA-256

`tools/versions` に写し、導入のスクリプトが照合する（BD-DEV-03）。値は、2026-12-30（Temurin は 2026-12-31）に公式の配布元の一覧から写した。

| 配布ファイル | SHA-256 |
| --- | --- |
| Flutter 3.50.4（macOS・Apple シリコン） | `1a2b7f8d79929ac65234d9e779f88be6f7ef94b1244abd694637c371ed72f8ed` |
| Flutter 3.50.4（macOS・Intel） | `e8bda45ddb055a6358e5d466f98390a713e52de3703980fd248e9660be03a539` |
| SwiftLint 0.65.1 `portable_swiftlint.zip` | `c1e429b0599cf1b516f369a2d9ec04eaf0e436f3c12b637df8851fa52ff694d0` |
| SwiftFormat 0.64.8 `swiftformat.zip` | `0e72c4bbd35c795723fcb1d9baf672eecac1a9569fed1bd8afc2f79f0c0ce67b` |
| ktfmt 0.65.1 `ktfmt-0.65.1-with-dependencies.jar` | `97caf2a7f78fe4d129e96b53d6df238d00540c2fc35cb930a86548ebfeb36da1` |
| gitleaks 8.30.1（darwin_arm64） | `b40ab0ae55c505963e365f271a8d3846efbc170aa17f2607f13df610a9aeb6a5` |
| gitleaks 8.30.1（darwin_x64） | `dfe101a4db2255fc85120ac7f3d25e4342c3c20cf749f2c20a18081af1952709` |
| Temurin 17.0.21.1+2（macOS・Apple シリコン。`OpenJDK17U-jdk_aarch64_mac_hotspot_17.0.21.1_2.tar.gz`） | `2a88ccb044a8fb00957be93245da6357c11b55717511509d147cbcc5d93b2109` |
| Temurin 17.0.21.1+2（macOS・Intel。`OpenJDK17U-jdk_x64_mac_hotspot_17.0.21.1_2.tar.gz`） | `63a1469b52a8063a9f70e539f815093f3a33ef71e6f901b5f43545dbe4e72858` |
| Gradle 9.5.0（`gradle-9.5.0-bin.zip`） | `553c78f50dafcd54d65b9a444649057857469edf836431389695608536d6b746` |
| Gradle 9.5.0 の wrapper の JAR | `497c8c2a7e5031f6aa847f88104aa80a93532ec32ee17bdb8d1d2f67a194a9c7` |

SQLite の `sqlite-amalgamation-3550000.zip` は、公式のページが SHA3-256 で示している: `d1ae05ff834bde94ce8d795034d3727ea12fae09711b96703539ba580b824214`。照合した後に、`sqlite3.c` の SHA-256 をここに足す。

#### 見送った候補

| 製品 | 用途 | ライセンス | 版（公開日） | 見送った理由 |
| --- | --- | --- | --- | --- |
| [ffigen](https://pub.dev/packages/ffigen)・[jnigen](https://pub.dev/packages/jnigen)・[swiftgen](https://pub.dev/packages/swiftgen) | OS の API を Dart から直接呼ぶコードの生成 | BSD-3-Clause | 23.0.0（2026-10-06）・1.1.1（2026-11-24）・0.2.0（2026-09-08） | OS の型への依存が Dart 側に広がる（BD-ARC-08） |
| [very_good_analysis](https://pub.dev/packages/very_good_analysis) | Dart の静的解析の規則 | MIT | 11.1.0（2026-12-01） | `flutter_lints` に、厳格な型の検査を足せば足りる |
| [analysis_server_plugin](https://pub.dev/packages/analysis_server_plugin)・[custom_lint](https://pub.dev/packages/custom_lint) | Dart の独自の規則 | BSD-3-Clause・Apache-2.0 | 0.3.27（2026-12-16）・0.8.1（2025-09-09） | 前者は、プラグインの依存の版を固定できない（[dev-environment.md](../02-basic-design/dev-environment.md) §1.1）。後者は、公式の仕組みではない |
| [detekt](https://github.com/detekt/detekt/releases) | Kotlin の静的解析と独自の規則 | Apache-2.0 | 1.23.8（2025-02-21） | 安定版が Kotlin 2.4 に対応していない。2.0 の安定版が出たら見直す |
| [ktlint](https://github.com/ktlint/ktlint/releases) | Kotlin の整形 | MIT | 2.0.0（2026-12-07） | ktfmt を選んだ。設定がほとんどなく、規則の議論が要らない |
| [JaCoCo](https://github.com/jacoco/jacoco/releases) | Kotlin のカバレッジ | EPL-2.0（UD-13） | 0.8.16（2026-10-26） | Kover を選んだ。Kover が動かない場合に使う |

### 3.4 テストだけで使うもの（アプリに組み込まない）

#### 採用

どれも費用はかからない。

| 製品 | 用途 | ライセンス | 版（公開日か確認日） | 注意点 |
| --- | --- | --- | --- | --- |
| [test](https://pub.dev/packages/test) | Dart だけのパッケージの試験 | BSD-3-Clause | 1.32.0（2026-09-02 公開） | 最新は 1.34.0。Flutter 3.50.4 が固定する `test_api` に合わせる（[dev-environment.md](../02-basic-design/dev-environment.md) §1.1） |
| [fake_async](https://pub.dev/packages/fake_async) | 仮想時間の試験（TST-GEN-01） | Apache-2.0 | 1.3.3（2025-01-28 公開） | `flutter_test` も同じものを使う |
| [JUnit 4](https://github.com/junit-team/junit4/releases) | Kotlin の単体テスト。端末の上のテストで事実上必要 | EPL-1.0（UD-13） | 4.13.2（2021-02-13 公開） | — |
| kotlin-test | Kotlin の単体テストの判定 | Apache-2.0 | 2.4.20（2026-09-07 公開） | Kotlin と同じ版にする |
| [kotlinx-coroutines-test](https://github.com/Kotlin/kotlinx.coroutines/releases) | 仮想時間の試験（TST-GEN-01） | Apache-2.0 | 1.11.0（2026-05-08 公開） | kotlinx-coroutines と同じ版にする |
| AndroidX Test（[runner](https://dl.google.com/android/maven2/androidx/test/runner/maven-metadata.xml)・[rules](https://dl.google.com/android/maven2/androidx/test/rules/maven-metadata.xml)・[ext-junit](https://dl.google.com/android/maven2/androidx/test/ext/junit/maven-metadata.xml)）・[UI Automator](https://dl.google.com/android/maven2/androidx/test/uiautomator/uiautomator/maven-metadata.xml) | Android の端末の上のテスト | Apache-2.0 | 1.7.0・1.7.0・1.3.0・2.4.1（2026-12-30 確認） | — |

#### 見送った候補

| 製品 | 用途 | ライセンス | 版（公開日） | 見送った理由 |
| --- | --- | --- | --- | --- |
| [mocktail](https://pub.dev/packages/mocktail) | Dart のテストでの差し替え | MIT | 1.0.5（2026-04-10） | 境界が抽象の型なので、手書きの偽物で足りる |
| [patrol](https://pub.dev/packages/patrol) | OS のダイアログを含む端末の上のテスト | Apache-2.0 | 4.12.0（2026-11-24） | 別の道具と、ネイティブ側の設定が増える。XCUITest と UI Automator の小さな試験で足りる |
| [JUnit Jupiter](https://github.com/junit-team/junit-framework/releases) | Kotlin の単体テスト | EPL-2.0（UD-13） | 6.1.3（2026-08-07） | 端末の上のテストで要る JUnit 4 に、1 つにそろえる |
| [Robolectric](https://github.com/robolectric/robolectric/releases) | パソコンの上での Android の API の試験 | MIT（一部のファイルは Apache-2.0） | 4.18.1（2026-11-18） | OS の API に触れる部分は薄くし、端末の上で試験する |

### 3.5 P2 以降の候補

モデルの候補と大きさは [requirements.md](requirements.md) §11.6 に置く。共通エンジンは、OQ-05 の結果によって MVP に繰り上げる（UD-14）。

| 製品 | 用途 | ライセンス | 版（公開日か確認日） | 注意点 |
| --- | --- | --- | --- | --- |
| [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx/releases)（Dart のパッケージは [sherpa_onnx](https://pub.dev/packages/sherpa_onnx)） | 共通エンジン（FR-STT-11、OQ-16）の筆頭 | Apache-2.0 | 2.0.4（2026-12-09 公開） | ビルド済みのバイナリを含む（Android では ONNX Runtime（MIT）も入っている）。PC・Web 用のパッケージも依存に入る。pub.dev で発行者が確認されていない |
| [whisper.cpp](https://github.com/ggml-org/whisper.cpp/releases)（Dart のパッケージの例は [whisper_ggml](https://pub.dev/packages/whisper_ggml)） | 共通エンジンの比較の対象 | MIT | 1.9.6（2026-11-23 公開）。whisper_ggml は 2.14.1（2026-12-07 公開） | whisper_ggml には、pub.dev の Swift Package Manager 対応の印がない |
| [llama.cpp](https://github.com/ggml-org/llama.cpp/releases) | 端末内 LLM の実行環境（FR-SUM-01、OQ-06） | MIT | 1.2.0（2026-12-16 公開） | — |
| [local_auth](https://pub.dev/packages/local_auth) | アプリのロック（SEC-APP-02） | BSD-3-Clause | 3.0.4（2026-12-15 公開） | 代わり: LocalAuthentication・`BiometricPrompt` をネイティブ境界から呼ぶ |
| [AndroidX biometric](https://dl.google.com/android/maven2/androidx/biometric/biometric/maven-metadata.xml) | アプリのロック（SEC-APP-02） | Apache-2.0 | 1.4.0（2026-12-30 確認） | 同上 |

### 3.6 採用しないもの

| 製品 | 理由 |
| --- | --- |
| [record](https://pub.dev/packages/record)（録音の中核として） | 音声を 1 つのファイルか Dart のストリームへ渡す作りで、バックグラウンドでの録音はプラグイン自身では対応しないと[明記している](https://github.com/llfbandit/record/blob/main/doc/bg_recording.md)。Chunk ごとの保存（FR-SAV 群）、画面からの切り離し（FR-REC-10）、音声を Dart に渡さないこと（NFR-PRF-05）を満たせない |
| [flutter_foreground_task](https://pub.dev/packages/flutter_foreground_task)（録音のサービスとして） | サービスの中の処理を Dart で書く作りで、録音を Dart 側の停止から切り離せない（FR-REC-10） |
| [speech_to_text](https://pub.dev/packages/speech_to_text) | 端末内での完結が保証されず、ファイルの音声を渡せない（[requirements.md](requirements.md) §11.5） |
| [live_activities](https://pub.dev/packages/live_activities) | 導入の手順が Push Notifications の capability を求める。無料の Personal Team では使えない（UD-02、iOS 版 §11.4） |
| [WhisperKit](https://github.com/argmaxinc/argmax-oss-swift) | Apple の OS だけに対応し、両 OS で同じモデルを使う共通エンジン（UD-09）にならない。上位の Pro 版は有償（COST-04） |
| ML Kit（GenAI の音声認識・要約を含む） | 診断データを Google へ送る（SEC-NET-06）。P2 の要約での扱いは OQ-06 で判断する |
| 解析・広告・クラッシュ報告の SDK（Firebase Analytics・Crashlytics など） | 外部へ通信する（SEC-NET-06、SEC-LOG-05） |
| クラウドの音声認識・LLM の API | 会議のデータを端末の外へ送る（SEC-NET-01・02） |
| 通信のライブラリ（Dart の `http`・`dio`、Android の OkHttp・Ktor など） | アプリは通信しない（SEC-NET-01） |
| ストアを通さない更新（Shorebird など） | コードを外から取得して差し替える（SEC-NET-01、COST-10） |
| Gradle のビルドスキャン・Develocity | ビルドの情報を外部へ送る（SEC-SUP-07、COST-09） |
| gitleaks の GitHub Action（v2 以降） | 独自の利用条件になった（iOS 版の台帳 §3）。コマンドの道具（MIT）を直接使う |
| CocoaPods | レジストリが 2026-12-02 から読み取り専用になった（[requirements.md](requirements.md) §11.2）。Swift Package Manager を使う |
| [sqlite3_flutter_libs](https://pub.dev/packages/sqlite3_flutter_libs) | 提供が終わった（最後の版は 0.6.0+eol）。sqlite3 の 3.x が代わりになる |

## 4. 依存を追加するときの手順

依存（アプリに組み込むもの・開発ツール・テストだけで使うもの・モデル）を足すときは、次の手順をすべて踏む。**1 つでも満たさなければ採用しない（またはオーナーに確認する）。** 版を上げるときも同じ手順をとり、有償や独自のライセンスに変わっていないかを確かめる。

1. **必要性**: OS・SDK の標準の機能（§2）で代わりにならないか（NFR-MNT-03）。ネイティブ境界に少しの呼び出しを足すだけで済むなら、プラグインを採らない。
2. **費用**: 無償か。有償版・利用量による課金・利用者数の上限がないか。あれば §1 に COST を起票し、オーナーに確認する。
3. **ライセンス**: MIT・Apache-2.0・BSD 系か。ほか（GPL 系・EPL・独自のライセンス・モデルの利用規約）はオーナーに確認する。pub.dev や GitHub の自動の判定に頼らず、LICENSE を直接読む。同梱のコードとビルド済みのバイナリ、**間接的な依存（ロックファイルに現れるすべて）**も同じ基準で確かめる。Apache-2.0 の NOTICE と、アプリ内での帰属の表示の要否を記録する。
4. **通信**: 解析・テレメトリ・自動の更新・モデルの自動の取得を含め、外部へ通信しないか。アプリの実行中とビルド中の両方を、間接的な依存も含めて確かめる。通信を伴う SDK と診断データを送る SDK は採らない（SEC-NET-06）。その例外、INTERNET 権限の追加、アプリによるモデルの取得（SEC-NET-04）は、オーナーの確認を要する。
5. **ネイティブ側の中身**（プラグインと、ネイティブのライブラリ）: SEC-SUP-08 の項目を検査する。iOS の Swift Package Manager と、Android の組み込みの Kotlin（[requirements.md](requirements.md) §11.2）に対応しているかも確かめる。pub.dev の印は目安とし、配布されたファイルの中身で判断する。
6. **最新の安定版と版の固定**: 公式の配布元で最新の安定版を確かめ、確認日を記録する。CON-10 の範囲があるものは、その範囲の中で選ぶ。固定の方法は SEC-SUP-01、取得元は SEC-SUP-07 に従う。開発ツールとモデルは、版・取得元・SHA-256 も記録する。
7. **保守の状況**: 直近の更新、未対応の脆弱性（pub と GitHub の勧告）、pub.dev での発行者の確認の有無、使う Flutter SDK と両 OS の版への対応を確かめる。
8. **記録**: §3.1 の列に結果と確認日を書き、PR の説明にも書く。同じ PR で許可リストにも足す（識別子・取得元・版・ライセンス・台帳の行。オーナーの確認が要ったものは承認日。モデルと、ビルド済みのバイナリを含むものは SHA-256）。**台帳と許可リストの一方だけを直した PR は統合しない。**
