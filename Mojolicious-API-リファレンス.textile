[[Mojoliciousガイド|Home]]

h1. Mojolicious API リファレンス 日本語訳

* [[Mojo]] - ザ・ボックス
* [[Mojo::Asset]] - 資源ベースクラス
* [[Mojo::Asset::File]] - ファイル資源 
* [[Mojo::Asset::Memory]] - インメモリー資源 
* [[Mojo::Base]] - Mojoプロジェクトのための小さなベースクラス 
* [[Mojo::ByteStream]] - バイトストリーム
* [[Mojo::Cache]] - 素朴なインメモリーキャッシュ 
* [[Mojo::Collection]] - コレクション
* [[Mojo::Command]] - コマンドの基底クラス 
* [[Mojo::Content]] - HTTP 1.1のコンテントの基底クラス 
* [[Mojo::Content::MultiPart]] - HTTP 1.1 MultiPart Content Container 
* [[Mojo::Content::Single]] - HTTP 1.1コンテントのコンテナ 
* [[Mojo::Cookie]] - HTTP 1.1クッキーの基底クラス 
* [[Mojo::Cookie::Request]] - HTTP 1.1リクエストのクッキーのコンテナ 
* [[Mojo::Cookie::Response]] - HTTP 1.1レスポンスのクッキーのコンテナ 
* [[Mojo::CookieJar]] - HTTP 1.1ユーザーエージェントのためのクッキージャー 
* [[Mojo::DOM]] - CSS3セレクタを利用できる小さなXML/HTML5のDOMパーサー
* [[Mojo::DOM::CSS]] - CSS3セレクタエンジン
* [[Mojo::DOM::HTML]] - HTML5/XMLエンジン
* [[Mojo::Date]] - HTTP 1.1の日付のコンテナ
* [[Mojo::EventEmitter]] - イベント放射体の基底クラス
* [[Mojo::Exception]] - 状況つきの例外
* [[Mojo::Headers]] - ヘッダー 
* [[Mojo::HelloWorld]] - Hello World! 
* [[Mojo::Home]] - Mojoにおけるプロジェクトのルートディレクトリの検知とアクセス
* [[Mojo::IOLoop]] - 非同期TCPクライアントとサーバのための小さな装置
* [[Mojo::IOLoop::Client]] - 非同期のTCPクライアント
* [[Mojo::IOLoop::Delay]] - イベントの同期
* [[Mojo::IOLoop::Server]] - 非同期のTCPサーバー
* [[Mojo::IOLoop::Stream]] - 非同期のI/Oストリーム
* [[Mojo::IOWatcher]] - 非同期のI/Oウォッチャー
* [[Mojo::IOWatcher::EV]] - EV 非同期のI/Oウォッチャー
* [[Mojo::JSON]] - 小さなJSON 
* [[Mojo::Loader]] - ローダー 
* [[Mojo::Log]] - Mojoのためのシンプルなロガー
* [[Mojo::Message]] - HTTP 1.1 メッセージの基底クラス
* [[Mojo::Message::Request]] - HTTP 1.1リクエストのコンテナ
* [[Mojo::Message::Response]] - HTTP 1.1レスポンスのコンテナ
* [[Mojo::Parameters]] - パラメーターのコンテナ
* [[Mojo::Path]] - パス
* [[Mojo::UserAgent]] - 非同期IOのHTTP 1.1とWebSocketのユーザーエージェント
* [[Mojo::Server]] - HTTPサーバーの基底クラス
* [[Mojo::Server::CGI]] - CGIサーバー
* [[Mojo::Server::Daemon]] - 非同期IOのHTTP 1.1とWebSocketのサーバー
* [[Mojo::Server::Hypnotoad]] - 非同期IOのHTTP 1.1とWebSocketのプリフォークサーバー(ALL GLORY TO THE HYPNOTOAD!)
* [[Mojo::Server::PSGI]] - PSGIサーバー
* [[Mojo::Template]] - Perl的なテンプレート
* [[Mojo::Transaction]] - トランザクションの基底クラス
* [[Mojo::Transaction::HTTP]] - HTTP 1.1トランザクションのコンテナ
* [[Mojo::Transaction::WebSocket]] - WebSocketトランザクションのコンテナ
* [[Mojo::URL]] - URL
* [[Mojo::Upload]] - アップロードのコンテナ
* [[Mojo::Util]] - ポータブルなユーティリティ関数
* [[Mojolicious]] - ザ・ウェブ・イン・ザ・ボックス 1.11
* [[Mojolicious::Command::Cgi]] - CGIコマンド
* [[Mojolicious::Command::Daemon]] - デーモンコマンド
* [[Mojolicious::Command::Eval]] - Evalコマンド
* [[Mojolicious::Command::Fastcgi]] - FastCGIコマンド
* [[Mojolicious::Command::Generate]] - 生成コマンド
* [[Mojolicious::Command::Generate::App]] - アプリケーション生成コマンド
* [[Mojolicious::Command::Generate::Gitignore]] - Gitignore生成コマンド
* [[Mojolicious::Command::Generate::Hypnotoad]] - Hypnotoad生成コマンド
* [[Mojolicious::Command::Generate::LiteApp]] - Lite App生成コマンド
* [[Mojolicious::Command::Generate::Makefile]] - Makefile生成コマンド
* [[Mojolicious::Command::Get]] - Getコマンド
* [[Mojolicious::Command::Inflate]] - Inflateコマンド
* [[Mojolicious::Command::Psgi]] - PSGIコマンド
* [[Mojolicious::Command::Routes]] - ルート(Routes)コマンド
* [[Mojolicious::Command::Test]] - 試験コマンド
* [[Mojolicious::Command::Version]] - バージョンコマンド
* [[Mojolicious::Commands]] - コマンド
* [[Mojolicious::Controller]] - コントローラーの基底クラス
* [[Mojolicious::Lite]] - マイクロウェブフレームワーク
* [[Mojolicious::Plugin]] - プラグイン基底クラス
* [[Mojolicious::Plugin::AgentCondition]] - エージェント条件プラグイン
* [[Mojolicious::Plugin::Config]] - コンフィグプラグイン
* [[Mojolicious::Plugin::Charset]] - 文字セットプラグイン
* [[Mojolicious::Plugin::DefaultHelpers]] - デフォルトヘルパープラグイン
* [[Mojolicious::Plugin::EpRenderer]] - EP描画プラグイン
* [[Mojolicious::Plugin::EplRenderer]] - EPL描画プラグイン
* [[Mojolicious::Plugin::HeaderCondition]] - ヘッダー条件プラグイン
* [[Mojolicious::Plugin::I18n]] - 国際化プラグイン
* [[Mojolicious::Plugin::JsonConfig]] - JSONコンフィグプラグイン
* [[Mojolicious::Plugin::PodRenderer]] - PODレンダラープラグイン
* [[Mojolicious::Plugin::PoweredBy]] - Powered Byプラグイン
* [[Mojolicious::Plugin::RequestTimer]] - リクエストタイマープラグイン
* [[Mojolicious::Plugin::TagHelpers]] - タグヘルパープラグイン
* [[Mojolicious::Plugins]] - プラグイン
* [[Mojolicious::Renderer]] - MIMEタイプに基づく描画
* [[Mojolicious::Routes]] - いつもルート(Routes)によって行き先を発見する
* [[Mojolicious::Routes::Match]] - ルート(Routes)の訪問
* [[Mojolicious::Routes::Pattern]] - ルート(Routes)のパターン
* [[Mojolicious::Sessions]] - 暗号化クッキーに基づくセッション
* [[Mojolicious::Static]] - スタティックファイルのサーバー
* [[Mojolicious::Types]] - MIMEタイプ
* [[Test::Mojo]] - Mojoの試験
* [[ojo]] - Mojoを使った楽しいワンライナー
　　　　 　  　　　    
(初回訳出 2011年3月ごろ)
(2011/6/3までのAPIの変更をすべて反映)

