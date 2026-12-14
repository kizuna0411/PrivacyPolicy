# プライバシー・法務ページ調査台帳

調査日: 2026-07-31。対象はこのワークスペース内で利用者に提供するアプリ／SaaSを、同一プロダクトの旧実装をまとめて数えた22件です。`policy.html` はこの台帳の実装根拠に対応します。

| 区分 | プロダクト | 主な情報・権限 | 外部送信／委託先 | アカウント・販売 |
|---|---|---|---|---|
| 金融・記録 | DorePay | 家計・決済入力、端末情報 | Firebase、Supabase、AdMob | アカウント、App Store課金 |
| 情報 | Currency Window | 任意の位置、設定 | 為替API、Apple | App Store課金 |
| 位置・共有 | DokoIku | 位置、共有地点・メモ | MapKit、CloudKit | 共有機能 |
| 文書 | ESWriter | メール、応募書類 | Firebase Auth/Firestore | アカウント |
| 記録 | FlightRecord | 位置、写真、飛行記録 | Firebase Functions、Apple | App Store課金 |
| 生産性 | ZenTree | タイマー、通知、端末情報 | Firebase、AdMob（旧版） | - |
| 気象 | HareTenki | 位置、地点、端末情報 | Firebase、MapKit、Apple | App Store課金 |
| 気象 | KasaCat | 位置、地点、通知設定 | WeatherKit、MapKit | - |
| 画像 | MatchDayFrame | 写真、試合入力 | Firebase、Mapbox | - |
| ゲーム | NomiSugoroku | 表示名、対戦、動画・写真・音声 | Cloudflare Workers/DO/R2 | 共有・対戦 |
| 記録 | ReadingLog | 読書記録、カメラ、端末情報 | AdMob、RevenueCat、Firebase（旧版） | App Store課金 |
| 生産性 | Readrop | URL、メモ、通知設定 | なし（端末内） | - |
| 旅行 | TabiPlot | 認証、旅程、位置、写真、連絡先 | Firebase、AdMob、Google Maps | アカウント |
| 位置・写真 | TomeLog | 駐車位置、写真、通知 | MapKit | - |
| 生産性 | わすれな | リマインダー、端末情報 | AdMob、Apple | App Store課金 |
| 予定 | Yohaku | メール、Apple ID、予定、カレンダー、通知 | Firebase、Cloudflare | アカウント |
| 在庫 | Zaikoff | 在庫、カメラ、写真・書類、通知 | Supabase（旧版） | アカウント（旧版） |
| 学習 | 合格ログ | 学習記録、通知、端末情報 | Firebase、AdMob、Apple | App Store課金 |
| 生産性 | Subscription | 契約情報、通知 | CloudKit、為替API | - |
| 就職 | 就活管理 | 応募・予定、カレンダー、端末情報 | Firebase、AdMob | - |
| 精算 | われっと | 認証、精算、画像、メッセージ | Supabase | アカウント・削除機能 |
| 開発支援 | AppleStoreConnectAutotranslate | APIキー、翻訳対象テキスト | Apple、OpenAI/Gemini/Z.AI | 利用者のAPIキー |

## 購入実装の再監査

旧来の共通雛形にあった「サブスクリプション／買い切り」の文言は、各アプリの実装を再確認して、該当する4プロダクトにのみ独立ページで残しました。`StoreKit` のレビュー依頼だけを行う Currency Window と HareTenki、端末で契約を記録するだけの Subscription は、アプリ内課金を実装していないため対象から除外しています。

| プロダクト | 確認した実装 | ページ上の扱い |
|---|---|---|
| DorePay | `Creditcard/apps/ios/DorePay/Services/SubscriptionManager.swift`：月額・年額、購入、復元 | 月額・年額のサブスクリプション規約・特商法表示 |
| ReadingLog | `ReadingLog/readinglog/readinglog/Services/SubscriptionManager.swift`：RevenueCat購入・復元、月額／年額／買い切りの提示候補 | 購入画面に表示するプランを対象とする規約・特商法表示 |
| 合格ログ | `goukaku-log/examlog/examlog/Services/PurchaseService.swift`：月額・年額・買い切り、購入、復元 | 3商品を明記した規約・特商法表示 |
| FlightRecord | `FlightRecord/FlightLog/FlightLog/Support/PremiumStore.swift`：月額・年額、購入、復元 | 月額・年額のサブスクリプション規約・特商法表示 |

## 対象外

ASO、AppStoreReleaseTemplate、firebase-ad、各 `Store`・スクリーンショット生成フォルダ、設計資料およびビルド生成物は、単独で利用者向けサービスを提供せず、独自の個人データ処理も確認できなかったため、公開ポリシーの対象外としました。

## リリース前に必ず確定する事項

1. 有料販売するプロダクトは、販売事業者の住所・電話番号、価格、追加負担、支払時期・方法、提供時期、解約・返品条件を確定し、特定商取引法に基づく表記と購入最終確認画面に掲載すること。
2. アカウントを作成できる ESWriter、TabiPlot、Yohaku、Zaikoff（旧版）、われっと、DorePay は、アプリ内の削除開始導線と公開の削除案内URLを実装・検証すること。
3. App Store ConnectのApp Privacy、Google PlayのData safety、ATT、各OS権限の直前説明を、実際に組み込むSDK・リリースビルドに合わせて更新すること。
4. 広告SDK・分析SDK・認証／クラウドの追加・削除時は、`policy.html` と該当ストア申告を同一リリースで更新すること。

---

## 2026-12-14 再監査（App Store 配信中アプリ）

App Store（販売者 kizuna yoshihara）で配信中の13本について、配信中バージョンのコードと照合し、各 `products/<slug>/` のポリシーを全面改訂した。各ページは、個人情報保護法の公表事項（事業者、利用目的、開示等の手続、安全管理措置、苦情窓口、外国にある第三者）、電気通信事業法の外部送信規律（送信先・情報・目的の表）、App Store 審査ガイドライン 5.1.1 に沿った15項目構成。

| アプリ | 照合した版 | 主な外部送信 | 課金 | ページ |
|---|---|---|---|---|
| DorePay | 2.1.0 | Firebase（Analytics・Messaging）、AdMob・Unity Ads・UMP、Supabase、MapKit、Tally | 月額・年額 | `products/dorepay/` |
| 合格ログ | 1.1.0（Swift版・未コミットの作業ツリー） | Firebase Analytics、AdMob（Unity・AppLovin・Meta メディエーション）・UMP、Tally | 月額・年額・買い切り | `products/goukaku-log/` |
| KasaCat | 1.1.1（`ffc11a5`） | WeatherKit・MapKit、Tally | なし | `products/kasacat/` |
| わすれな | 1.1.1（`c9f3aba`） | Firebase Analytics、AdMob | 買い切り・月額 | `products/wasurena/` |
| TabiPlot | 1.3.0（Swift版） | Firebase（匿名認証・Firestore・Storage・Functions・Analytics 等）、AdMob | なし | `products/tabiplot/` |
| 集中の木 - ZenTree | 1.0（旧 Expo 版） | なし（広告SDKは同梱のみで未使用） | なし | `products/zentree/` |
| 就活マネージャー | 1.2（`8948d02`） | Firebase Analytics、AdMob、Tally | なし | `products/syukatu-kanri/` |
| 晴れ日和 | 1.0.1 | Firebase（Firestore・Analytics）、Tally | なし | `products/haretenki/` |
| Zaikoff | 1.0（`89b3b9b`） | Amazon（リンク遷移）、Tally | なし | `products/zaikoff/privacy-policy.html` |
| ReadingLog | 1.0.1（Swift版） | Google Books API、AdMob | なし（旧ページの課金記載を削除） | `products/readinglog/` |
| TomeLog | 1.0 | MapKit・CLGeocoder | なし | `products/tomelog/` |
| SubscriptionManager | 1.0（`6938b07`） | iCloud（手動バックアップ）、ExchangeRate-API、Tally | なし | `products/subscription/` |
| GRAZE BREAK | 1.1.0 | Firebase Analytics、AdMob・Unity Ads・UMP、Game Center | 広告非表示（買い切り） | `products/grazebreak/` |

App Store 以外（Google Play、Web）で一般公開済みのプロダクトは確認されなかった（公開前のプロダクトは `policy.html` に「公開準備中」として掲載）。

### サイト側で同時に直したこと

- アプリ内リンクの転送元（`DorePay/` `KasaCat/` `HareTenki/` `TomeLog/` `ZenTree/` `goukaku-log/` `reading-log/` `syukatu-kanri/` `tabiPlot/` `wasurena/` の `index.html`、`ZenTree/index_en.html`）に残っていた旧規約・旧特商法の本文を削除し、正本への転送ページに置き換えた。
- `policy.html` がトップへ自動転送されていたため、各ページから「通信販売に関する表示」へ到達できなかった。製品ポリシーの一覧と共通の特商法表記を載せたページに改めた。
- サポートページ：`DorePay/support.html`・`goukaku-log/support.html` の存在しない「アカウント削除」案内、`ZenTree/support.html` の合格ログの内容を修正した。
- `DorePay/home.html` の「個人情報を外部サーバーに送信しない」を、広告・分析の送信と矛盾しない表現に修正した。
- `showcase/data.js` と `apps/<slug>/` で、配信中の7本（合格ログ、KasaCat、わすれな、ZenTree、晴れ日和、Zaikoff、SubscriptionManager）を「App Storeで配信中」に更新した。

### アプリ側で対応が必要な事項

| 重要度 | 対象 | 内容 |
|---|---|---|
| 高 | 全13本 | App Store Connect の「App のプライバシー」申告を、改訂後のポリシーと照合する（申告内容はリポジトリに記録がない）。 |
| 高 | DorePay・わすれな・TabiPlot・就活マネージャー・ReadingLog・TomeLog・SubscriptionManager・KasaCat・GRAZE BREAK | アプリ本体の `PrivacyInfo.xcprivacy` が無い（UserDefaults 等の理由付きAPIを使用）。晴れ日和は収集データ種別が空、合格ログは宣言と実装がずれている。 |
| 高 | わすれな・TabiPlot・就活マネージャー・ReadingLog | AdMob を配信しているが UMP（EEA・英国の同意取得）が無い。合格ログ・GRAZE BREAK は Firebase Analytics が同意前に開始される。 |
| 高 | TabiPlot | 旅行を削除してもサーバー上の共有データが消えない（`softDeleteTrip` 未呼出）。匿名アカウントの削除導線が無い。 |
| 高 | GRAZE BREAK | アプリ内にプライバシーポリシーへのリンクが無い（ガイドライン 5.1.1(i)）。 |
| 高 | TomeLog | `docs/store_app-store-info.md` のポリシー・サポートURLがプレースホルダ（`tomememo.example.com`）。App Store Connect の登録値を確認する。 |
| 中 | DorePay | 位置情報の許可文言「端末の外に送信しません」が、MapKit へ検索座標を送る実装と矛盾する。検索履歴の削除UIが無い。 |
| 中 | Zaikoff | リポジトリの bundle ID が `com.zaikoff.app`、App Store は `com.kizuna0411.zaikoff`。 |
| 中 | ReadingLog | ATT を要求しないのに `NSUserTrackingUsageDescription` が残っている。 |
| 中 | 未リリース版 | KasaCat 1.1.2、Zaikoff 1.1.0、SubscriptionManager、TomeLog、ZenTree 2.0.0 は Firebase 等の追加を予定・作業中。出荷と同時にポリシーと App Privacy 申告を更新する。 |
| 低 | `showcase/data.js` | ZenTree（1.0 に通知機能なし）と TomeLog（1.0 に通知機能なし）の紹介文に「通知」がある。 |
