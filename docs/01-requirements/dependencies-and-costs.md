# MinutesMobile Flutter 版 依存・ライセンス・費用の台帳

| 項目 | 内容 |
| --- | --- |
| 版 | 1.0（初版） |
| 作成日 | 2026-12-30 |
| 参照元 | iOS 版と Android 版の `docs/01-requirements/dependencies-and-costs.md`。参照時点は [../README.md](../README.md) §1 |
| 関連文書 | [requirements.md](requirements.md)・[security-requirements.md](security-requirements.md)・[test-requirements.md](test-requirements.md) |
| ID 規約 | [../README.md](../README.md) §3 |

**運用ルール（UD-05）**: ライブラリは最新の安定版を使い、サードパーティー製品は無償のものに限る。**費用が発生するものは、オーナーの確認を得るまで採用しない。**

**現在の状態（2026-12-30）**: 採用した依存はまだない（Flutter のプロジェクトを作っていない）。費用が発生するもので、承認されたものもない。§3 の候補から何を採るかは、基本設計で決める。

## 1. 費用が発生しうる項目（COST）

費用は 2026-12-30 に公式のページで確かめた目安であり、採用の前に確かめ直す。オーナーが承認したら、状態を「承認（日付・範囲）」にし、[../README.md](../README.md) §5 に UD として記録する。

| ID | 項目 | 費用 | いつ必要か | 状態 |
| --- | --- | --- | --- | --- |
| COST-01 | Apple Developer Program | 年額 99 米ドル（<https://developer.apple.com/programs/whats-included/>） | TestFlight・App Store で配布するとき。Personal Team の制約（約 7 日での署名の失効、使えない capability）を外したいとき | 使わない（UD-02） |
| COST-02 | GitHub Actions | 公開リポジトリの標準のランナーは無償。非公開のリポジトリでは、毎月の無料の枠を超えた分が課金される。詳細は下による | CI をクラウドで動かすとき | 要確認。当面はローカルの Mac で検査する（[test-requirements.md](test-requirements.md) §4）。使うかは開発環境の基本設計で決める |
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

最優先で使う（NFR-MNT-03）。採否と使い方は基本設計で決める。

### 2.1 Flutter SDK・Dart SDK

| 機能 | 用途 | フェーズ | 注意点 |
| --- | --- | --- | --- |
| ウィジェット（Material・Cupertino） | 画面 | MVP | — |
| `ValueNotifier`・`InheritedWidget` など | 状態管理（OQ-17 の候補） | MVP | これで足りるなら、外部のライブラリを使わない |
| `flutter_localizations`・`flutter gen-l10n` | 画面の文字列（NFR-L10N-01） | MVP | `intl` を伴う（Flutter 3.50.4 が求める版は `^0.20.3`） |
| `dart:isolate` | 重い処理を画面の処理から切り離す | MVP | — |
| `dart:ffi` | 共通エンジン（FR-STT-11）や、共通のライブラリ（OQ-20）の呼び出し | OQ-16・20 による | — |
| `pubspec.yaml` の `environment` | Flutter SDK の版の固定（SEC-SUP-01） | MVP | `flutter: 3.50.4` のように 1 つの版だけを許すと、違う版では依存の取得に失敗する。上限が効くのは、言語の版が 3.9 以上のとき（<https://dart.dev/tools/pub/pubspec>）。版を管理する道具（FVM など）は要らない見込みである |
| `dart format`・`flutter analyze` | 整形・静的解析（TST-CI-09） | MVP | 独自の規則は、公式の analyzer プラグインの仕組み（Dart 3.10 以降）で足せる（<https://dart.dev/tools/analyzer-plugins>） |
| `flutter_test` | 単体・画面のテスト | MVP | `fake_async` と `clock` を自分の依存として持つので、仮想時間の試験（TST-GEN-01）のために新しいコードは増えない |
| `integration_test` | 端末の上のテスト | MVP | 権限のダイアログなど、OS の画面は操作できない（§3.4 の Patrol か、OS のテストの道具で補う） |
| `LicenseRegistry`・`LicensePage` | ライセンスの表示 | MVP | 自動で集まるのは、各パッケージの直下の LICENSE である。ネイティブの依存の分は、含まれるかを確かめ、足りなければ足す（<https://api.flutter.dev/flutter/foundation/LicenseRegistry-class.html>） |

### 2.2 iOS（Swift から使う）

| フレームワーク | 用途 | フェーズ | 注意点 |
| --- | --- | --- | --- |
| AVFoundation（`AVAudioEngine`・`AVAudioSession`・`AVAudioConverter`） | 録音・変換・再生 | MVP | 割り込みと経路の変更の通知に対応する（FR-INT 群） |
| Speech（`SpeechAnalyzer`・`SpeechTranscriber`・`AssetInventory`） | 端末内の文字起こし | MVP | 言語アセットは OS が取得する（SEC-NET-03） |
| CryptoKit | SHA-256 | MVP | — |
| SQLite・zlib（OS 同梱） | メタデータの保存（OQ-02）、書き出しの ZIP の CRC-32 | MVP | 同じ DB は、1 つの SQLite だけから開く（[requirements.md](requirements.md) §11.3） |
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
| `JobScheduler` | バックグラウンドの処理（WorkManager を使わない場合） | MVP | OQ-03 |
| `android.database.sqlite` | メタデータの保存（OQ-02） | MVP | 同じ DB は、1 つの SQLite だけから開く（[requirements.md](requirements.md) §11.3） |
| `MessageDigest`・`java.util.zip` | SHA-256、書き出しの ZIP と CRC-32 | MVP | — |
| `org.json` | 小さな記録の読み書き | MVP | 採否は基本設計で決める |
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
- **§3.2〜3.5 の製品はすべて候補で、費用・通信・保守の状況（§4 の手順 2・4・7）は未確認である。** 確かめて記録するまで採用しない（SEC-SUP-02）。
- 採用するときは、この節に「採用した依存」の表を作り、1 件を 1 行で書く。列は、製品・用途と要件の ID・ライセンス・版・組み込み方・費用・通信・保守の状況・ネイティブ側の検査の結果（SEC-SUP-08）とし、確認日も書く。
- 採用したものは、機械で照合する許可リスト（`tools/dependency-allowlist.json`。実装の最初に作る）にも、同じ PR で足す（TST-CI-05）。

### 3.2 アプリに組み込む候補（MVP）

前提となる [Flutter SDK](https://docs.flutter.dev/install/archive)（Dart SDK を含む）は 3.50.4（Dart 3.14.4。2026-12-21 公開）で、ライセンスは BSD-3-Clause である。版は基本設計の着手時に確かめて固定する（CON-08・10）。

**Dart のパッケージ:**

| 製品 | 用途 | ライセンス | 版（公開日） | 標準の機能での代わり | 注意点 |
| --- | --- | --- | --- | --- | --- |
| [flutter_riverpod](https://pub.dev/packages/flutter_riverpod) | 状態管理（OQ-17） | MIT | 3.5.0（2026-11-06） | `ValueNotifier`・`InheritedWidget` など | flutter_bloc と比べる |
| [flutter_bloc](https://pub.dev/packages/flutter_bloc) | 状態管理（OQ-17） | MIT | 9.1.4（2026-12-16） | 同上 | flutter_riverpod と比べる |
| [sqflite](https://pub.dev/packages/sqflite) | メタデータの保存（OQ-02） | BSD-2-Clause | 2.4.8（2026-12-18） | ネイティブ側で OS 同梱の SQLite を使う | OS 同梱の SQLite を使い、自分のコピーを持たない |
| [sqlite3](https://pub.dev/packages/sqlite3) | メタデータの保存（OQ-02） | MIT | 3.9.4（2026-12-23） | 同上 | 既定では、ビルド中に GitHub から SQLite のバイナリを取得し（SHA-256 は照合する）、アプリに同梱する。取得元（SEC-SUP-07）とビルド時の処理（SEC-SUP-08）の確認が要る。ネイティブ側と同じ DB を開かない（[requirements.md](requirements.md) §11.3） |
| [drift](https://pub.dev/packages/drift) | メタデータの保存（OQ-02）。型付きの問い合わせ | MIT | 2.36.0（2026-12-09） | 同上 | sqlite3 に依存するので、同じ注意が当てはまる |
| [path_provider](https://pub.dev/packages/path_provider) | 保存先のディレクトリの取得 | BSD-3-Clause | 2.1.7（2026-12-17） | ネイティブ側で場所を決める | iOS の `getApplicationDocumentsDirectory()` は、使わないと決めた `Documents` を返す（SEC-DAT-04） |
| [crypto](https://pub.dev/packages/crypto) | Dart 側での SHA-256 の照合（SEC-INT-01・03） | BSD-3-Clause | 3.0.8（2026-10-26） | ネイティブ側の CryptoKit・`MessageDigest` | — |
| [share_plus](https://pub.dev/packages/share_plus) | 共有シート（FR-EXP-01） | BSD-3-Clause | 13.3.1（2026-10-01） | ネイティブ境界から OS の共有の画面を呼ぶ | 一時ファイルの消し方（SEC-DAT-06）と、足されるコンポーネント（SEC-APP-04）を確かめる |
| [permission_handler](https://pub.dev/packages/permission_handler) | マイクと通知の権限 | MIT | 13.1.1（2026-12-07） | ネイティブ境界から OS の API を呼ぶ | 要るのは 2 つの権限だけなので、代わりで足りるかを先に確かめる |
| [just_audio](https://pub.dev/packages/just_audio)・[audio_session](https://pub.dev/packages/audio_session) | 原音の再生（FR-TRV-01） | Apache-2.0 と MIT・MIT | 0.10.6・0.2.4（どちらも 2026-06-29） | ネイティブ境界から OS の再生の API を呼ぶ | 音声の設定を、録音の側と取り合わないかを確かめる |

**Android のネイティブ側（Kotlin）:**

| 製品 | 用途 | ライセンス | 版（公開日か確認日） | 標準の機能での代わり | 注意点 |
| --- | --- | --- | --- | --- | --- |
| [Kotlin の標準ライブラリ](https://github.com/JetBrains/kotlin/releases/tag/v2.4.20) | 言語の標準ライブラリ | Apache-2.0 | 2.4.20（2026-09-07 公開） | なし | 最新は 2.5.0 だが、版は CON-10 の範囲に合わせる |
| [kotlinx-coroutines](https://github.com/Kotlin/kotlinx.coroutines/releases) | 非同期の処理 | Apache-2.0 | 1.11.0（2026-05-08 公開） | スレッドと `Handler` | — |
| [AndroidX core-ktx](https://dl.google.com/android/maven2/androidx/core/core-ktx/maven-metadata.xml) | OS の版の違いの吸収 | Apache-2.0 | 1.20.0（2026-12-30 確認） | フレームワークの API を直接使う | compileSdk 37 以上と Android Gradle Plugin 9.1.0 以上が要る（CON-01・10 の範囲で満たせる） |
| [WorkManager](https://dl.google.com/android/maven2/androidx/work/work-runtime-ktx/maven-metadata.xml) | 文字起こしのバックグラウンド実行（OQ-03） | Apache-2.0 | 2.12.0（2026-12-30 確認） | `JobScheduler`・フォアグラウンドサービス | — |

iOS のネイティブ側は OS のフレームワーク（§2.2）で足りる見込みで、候補に挙げるサードパーティー製品はない。

### 3.3 開発ツールの候補（アプリに組み込まない）

| 製品 | 用途 | ライセンス | 版（公開日） | 注意点 |
| --- | --- | --- | --- | --- |
| [pigeon](https://pub.dev/packages/pigeon) | ネイティブ境界のコードの生成（NFR-MNT-06） | BSD-3-Clause | 32.0.0（2026-12-29） | 第一候補 |
| [ffigen](https://pub.dev/packages/ffigen)・[jnigen](https://pub.dev/packages/jnigen)・[swiftgen](https://pub.dev/packages/swiftgen) | C・Kotlin・Swift の API を Dart から直接呼ぶコードの生成 | BSD-3-Clause | 23.0.0（2026-10-06）・1.1.1（2026-11-24）・0.2.0（2026-09-08） | pigeon の代わりと、共通のライブラリ（OQ-20）の呼び出しに比べる |
| [flutter_lints](https://pub.dev/packages/flutter_lints)・[very_good_analysis](https://pub.dev/packages/very_good_analysis) | Dart の静的解析の規則（NFR-MNT-01） | BSD-3-Clause・MIT | 6.0.0（2025-05-27）・11.1.0（2026-12-01） | どちらか 1 つを選ぶ |
| [analysis_server_plugin](https://pub.dev/packages/analysis_server_plugin) | Dart の独自の規則（[security-requirements.md](security-requirements.md) §10.1） | BSD-3-Clause | 0.3.27（2026-12-16） | 公式の仕組み。足りなければ [custom_lint](https://pub.dev/packages/custom_lint)（Apache-2.0、0.8.1、2025-09-09）と比べる |
| [SwiftLint](https://github.com/realm/SwiftLint/releases) | Swift の静的解析と独自の規則 | MIT | 0.65.1（2026-08-21） | iOS 版で使用中 |
| [SwiftFormat](https://github.com/swiftformat/SwiftFormat/releases) | Swift の整形 | MIT | 0.64.8（2026-12-06） | iOS 版で使用中。配布元は GitHub の `nicklockwood` から `swiftformat` に移った |
| [Gradle](https://github.com/gradle/gradle/releases/tag/v9.5.0) | Android のビルド | Apache-2.0 | 9.5.0（2026-04-28） | 最新は 9.9.4 だが、版は CON-10 の範囲に合わせる |
| [Android Gradle Plugin](https://dl.google.com/android/maven2/com/android/tools/build/gradle/maven-metadata.xml)（Android Lint を含む） | Android のビルド・静的解析 | Apache-2.0 | 9.3.1（ひな形の版）〜9.4.1（2026-12-30 確認） | 最新は 9.5.3 だが、版は CON-10 の範囲に合わせる。API 37 には 9.1.1 以上が要る |
| [detekt](https://github.com/detekt/detekt/releases) | Kotlin の静的解析と独自の規則 | Apache-2.0 | 1.23.8（2025-02-21） | 2.0 はまだアルファ版。Kotlin 2.4 に対応するかを確かめる |
| [ktlint](https://github.com/ktlint/ktlint/releases)・[ktfmt](https://github.com/Kotlin/ktfmt/releases) | Kotlin の整形 | MIT・Apache-2.0 | 2.0.0（2026-12-07）・0.65.1（2026-11-25） | どちらか 1 つを選ぶ |
| [Kover](https://github.com/Kotlin/kotlinx-kover/releases)・[JaCoCo](https://github.com/jacoco/jacoco/releases) | Kotlin のカバレッジ（TST-CI-07） | Apache-2.0・EPL-2.0 | 0.9.11（2026-09-29）・0.8.16（2026-10-26） | どちらか 1 つを選ぶ。EPL は UD-13 の範囲で使える |
| [gitleaks](https://github.com/gitleaks/gitleaks/releases) | 秘密情報の検出（SEC-SUP-03） | MIT | 8.30.1（2026-03-21） | コマンドの道具を直接使う（§3.6） |

### 3.4 テストだけで使う候補（アプリに組み込まない）

| 製品 | 用途 | ライセンス | 版（公開日か確認日） | 注意点 |
| --- | --- | --- | --- | --- |
| [mocktail](https://pub.dev/packages/mocktail) | Dart のテストでの差し替え（TST-GEN-04） | MIT | 1.0.5（2026-04-10 公開） | 手書きの偽物で足りるなら使わない |
| [patrol](https://pub.dev/packages/patrol) | OS のダイアログを含む端末の上のテスト | Apache-2.0 | 4.12.0（2026-11-24 公開） | 別のコマンドの道具（`patrol_cli`）も要る。XCUITest・UI Automator と比べる |
| [JUnit 4](https://github.com/junit-team/junit4/releases) | Kotlin の単体テスト。端末の上のテストで事実上必要 | EPL-1.0 | 4.13.2（2021-02-13 公開） | UD-13 の範囲で使える |
| [JUnit Jupiter](https://github.com/junit-team/junit-framework/releases) | Kotlin の単体テスト | EPL-2.0 | 6.1.3（2026-08-07 公開） | 同上 |
| [kotlinx-coroutines-test](https://github.com/Kotlin/kotlinx.coroutines/releases) | 仮想時間の試験（TST-GEN-01） | Apache-2.0 | 1.11.0（2026-05-08 公開） | kotlinx-coroutines と同じ版にする |
| [Robolectric](https://github.com/robolectric/robolectric/releases) | パソコンの上での Android の API の試験 | MIT（一部のファイルは Apache-2.0） | 4.18.1（2026-11-18 公開） | — |
| AndroidX Test（[runner](https://dl.google.com/android/maven2/androidx/test/runner/maven-metadata.xml)・[rules](https://dl.google.com/android/maven2/androidx/test/rules/maven-metadata.xml)・[ext-junit](https://dl.google.com/android/maven2/androidx/test/ext/junit/maven-metadata.xml)）・[UI Automator](https://dl.google.com/android/maven2/androidx/test/uiautomator/uiautomator/maven-metadata.xml) | Android の端末の上のテスト | Apache-2.0 | 1.7.0・1.7.0・1.3.0・2.4.1（2026-12-30 確認） | — |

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
