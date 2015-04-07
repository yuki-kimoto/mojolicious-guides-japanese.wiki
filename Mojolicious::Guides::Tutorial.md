=encoding utf8

[[Home]] | [[Mojolicious API リファレンス]]

=head1 名前

Mojolicious::Guides::Tutorial - チュートリアル

=head1 チュートリアル

[[Mojolicious::Lite]]がどのようなものかを紹介するためのすばやいサンプルです。
ここで学んだことのほとんどすべて普通の[[Mojolicious]]アプリケーションに適用できるでしょう。

=head2 Hello World!

小さな「Hellow World」アプリケーションは次のようです。[[Mojolicious::Lite]]が読み込まれたときに、L<strict>とL<warnings>とPerl 5.10の機能が自動的に有効になり、少しの関数がインポートされます。あなたのスクリプトは完全な機能を備えたWebアプリケーションになります。

  #!/usr/bin/env perl
  use Mojolicious::Lite;

  get '/' => sub {
    my $self = shift;
    $self->render(text => 'Hello World!');
  };
  app->start;

=head2 ジェネレーター

小さなサンプルの生成を生成するヘルパーコマンドもあります。

  $ mojo generate lite_app

=head2 コマンド

すべての通常の[[Mojolicious]]コマンドオプションはコマンドラインから使用できます。通常はCGIとPSGI環境は自動的に検知され、コマンドなしでも正しく動きます。

  $ ./myapp.pl daemon
  Server available at http://127.0.0.1:3000.

  $ ./myapp.pl daemon --listen http://*:8080
  Server available at http://127.0.0.1:8080.

  $ ./myapp.pl cgi
  ...CGI output...

  $ ./myapp.pl get /
  Hello World!

  $ ./myapp.pl
  ...利用可能なコマンドが表示(あるいは自動的に環境が検知される)...

アプリケーションをどのようにデプロイするかの情報は、
[[Mojolicious::Guides::Cookbook]]のC<デプロイメント>の項目を見てください。

=head2 スタート

Mojoliciousコマンドシステムを開始するための「app->start」の呼び出しは、標準の@ARGVの用途をオーバーライドすることによってカスタマイズできます。

  app->start('cgi');

=head2 リロード

開発用のサーバーであるC<morbo>でアプリケーションを起動すれば、
アプリケーションは自動的にリロードされます。
毎回のソースコードの変更の後にサーバを再起動させる必要はありません。

  $ morbo myapp.pl
  Server available at http://127.0.0.1:3000.

=head2 ルーティング(Routes)

ルーティング(routes)は一般的にいうと異なる種類のプレースホルダを含むことのできる仮想的なパスです。
C<$self>は、HTTPリクエストとレスポンスを含んでいる[[Mojolicious::Controller]]のインスタンスです。

  # /foo
  get '/foo' => sub {
      my $self = shift;
      $self->render(text => 'Hello World!');
  };

=head2 GET/POSTパラメーター

すべてのC<GET>とC<POST>のパラメーターはC<param>を通してアクセスできます。

  # /foo?user=sri
  get '/foo' => sub {
    my $self = shift;
    my $user = $self->param('user');
    $self->render(text => "Hello $user!");
  };

=head2 スタッシュとテンプレート

[[Mojolicious::Controller]]のC<stash>はデータをテンプレートに渡すために利用されます。
テンプレートはC<DATA>セクションに埋め込むことができます。

  # /bar
  get '/bar' => sub {
    my $self = shift;
    $self->stash(one => 23);
    $self->render('baz', two => 24);
  };

  __DATA__

  @@ baz.html.ep
  The magic numbers are <%= $one %> and <%= $two %>.

テンプレートのさらなる情報については
[[Mojolicious::Guides::Rendering]]のC<埋め込みのPerl>の項目を見てください。

=head2 HTTP

[[Mojolicious::Controller]]のC<req>と[[Mojolicious::Controller]]のC<res> 
を使って、HTTPの機能と情報のすべてに完全にアクセスすることができます。

  use Mojolicious::Lite;

  # リクエストの情報にアクセス
  get '/agent' => sub {
    my $self = shift;
    my $host = $self->req->url->to_abs->host;
    my $ua   = $self->req->headers->user_agent;
    $self->render(text => "Request by $ua reached $host.");
  };

  # リクエストボディをエコーして、レスポンスのついたカスタムヘッダを送信
  post '/echo' => sub {
    my $self = shift;
    $self->res->headers->header('X-Bender' => 'Bite my shiny metal ass!');
    $self->render(data => $self->req->body);
  };

  app->start;

[[Mojolicious::Command::get]]を使って、
コマンドラインからより発展的なサンプルをすぐにテストすることができます。

  $ ./myapp.pl get -v -M POST -c 'test' /echo

=head2 組み込みの例外(C<exception>)とノットファウンド(C<not_found>)ページ

開発中は、間違いを犯したときはいつでも、
このページに遭遇するでしょう。
これは、すばらしく、アプリケーションのデバックを助けるための
たくさんの変数の情報を含んでいます。

  use Mojolicious::Lite;

  # Not found (404)
  get '/missing' => sub { shift->render('does_not_exist') };

  # Exception (500)
  get '/dies' => sub { die 'Intentional error' };

  app->start;

実際に興味がある情報だけを取り出すために、[[Mojolicious::Command::get]]
を使って必要な情報だけを取り出すこともできます。

=head2 ルーティング名

すべてのルーティング(routes)は関連付けられた名前を持つことができます。名前を付けておけばテンプレートの自動的な検索や[[Mojolicious::Controller]]のC<url_for>によるバックリファレンスや[[Mojolicious::Plugin::TagHelpers]]のC<link_to>などの多くのヘルパーを使ったりすることができます。ルーティング名を指定しない場合は自動的にルーティング名が設定されます。ルーティング名は、ワード文字以外の文字を取り除いたルーティングと等しくなります。

  # "index.html.ep"というテンプレートを描画
  get '/' => sub {
    my $self = shift;
    $self->render;
  } => 'index';

  # "hello.html.ep"というテンプレートを描画
  get '/hello';

  app->start;
  __DATA__

  @@ index.html.ep
  <%= link_to Hello  => 'hello' %>.
  <%= link_to Reload => 'index' %>.

  @@ hello.html.ep
  Hello World!

=head2 レイアウト

テンプレートはレイアウトを持つことができます。[[Mojolicious::Plugin::DefaultHelpers]]
のC<layout>ヘルパーを使って、
レイアウトの一つを選択することができ、
[[Mojolicious::Plugin::DefaultHelpers]]のC<content>
ヘルパーを使って、現在のテンプレートの結果を置換できます。

  use Mojolicious::Lite;

  get '/with_layout';

  app->start;
  __DATA__

  @@ with_layout.html.ep
  % title 'Green';
  % layout 'green';
  Hello World!

  @@ layouts/green.html.ep
  <!DOCTYPE html>
  <html>
    <head><title><%= title %></title></head>
    <body><%= content %></body>
  </html>

スタッシュや[[Mojolicious::Plugin::DefaultHelpers]]のC<title>のようなヘルパー/"title">
は追加的なデータをレイアウトに渡すために利用されます。

=head2 ブロック

テンプレートブロックはPerlスクリプトにおける関数のように利用され、いつもC<begin>とC<end>というキーワードで区分されています。これらは、多くのヘルパーの基盤です。

  use Mojolicious::Lite;

  get '/with_block' => 'block';

  app->start;
  __DATA__

  @@ block.html.ep
  % my $link = begin
    % my ($url, $name) = @_;
    Try <%= link_to $url => begin %><%= $name %><% end %>.
  % end
  <!DOCTYPE html>
  <html>
    <head><title>Sebastians frameworks</title></head>
    <body>
      %= $link->('http://mojolicio.us', 'Mojolicious')
      %= $link->('http://catalystframework.org', 'Catalyst')
    </body>
  </html>

=head2 ヘルパー

自作のでヘルパーで[[Mojolicious]]を拡張することもできます。
すべての組み込みのヘルパーのリストは[[Mojolicious::Plugin::DefaultHelpers]]と
[[Mojolicious::Plugin::TagHelpers]]で見つけることができます。

  # 訪問者を識別するヘルパー
  helper whois => sub {
    my $self  = shift;
    my $agent = $self->req->headers->user_agent || 'Anonymous';
    my $ip    = $self->tx->remote_address;
    return "$agent ($ip)";
  };

  # アクションとテンプレートのなかでヘルパーを使う
  get '/secret' => sub {
    my $self = shift;
    my $user = $self->whois;
    $self->app->log->debug("Request from $user.");
  };

  __DATA__

  @@ secret.html.ep
  We know who you are <%= whois %>.

=head2 プレースホルダー

ルーティング(routes)プレースホルダを使用すると、区切り文字である/あるいは.が出現するまでの、
リクエストパスの一部分をキャプチャすることができます。結果は[[Mojolicious::Controller]]の
C<stash>とC<param>を通して利用できます。

  use Mojolicious::Lite;

  # /foo/test
  # /foo/test123
  get '/foo/:bar' => sub {
    my $self = shift;
    my $bar  = $self->stash('bar');
    $self->render(text => "Our :bar placeholder matched $bar");
  };

  # /testsomething/foo
  # /test123something/foo
  get '/(:bar)something/foo' => sub {
    my $self = shift;
    my $bar  = $self->param('bar');
    $self->render(text => "Our :bar placeholder matched $bar");
  };

  app->start;

=head2 リラックスプレースホルダー

リラックスプレースホルダーを使えば、
C</>が出現するまでのすべてにマッチさせることができます。

  use Mojolicious::Lite;

  # /test/hello
  # /test123/hello
  # /test.123/hello
  get '/#you/hello' => 'groovy';

  app->start;
  __DATA__

  @@ groovy.html.ep
  Your name is <%= $you %>.
  
=head2 ワイルドカードプレースホルダー

ワイルドカードプレースホルダを使用するとC</>を含むすべてにマッチさせることができます。

  # /hello/test
  # /hello/test123
  # /hello/test.123/test/123
  get '/hello/*you' => 'groovy';

  __DATA__

  @@ groovy.html.ep
  Your name is <%= $you %>.

=head2 HTTPメソッド

異なったキーワードを使って、
ルーティングを特定のリクエストメソッドに制限することができます。

  use Mojolicious::Lite;

  # GET /hello
  get '/hello' => sub {
    my $self = shift;
    $self->render(text => 'Hello World!');
  };

  # PUT /hello
  put '/hello' => sub {
    my $self = shift;
    my $size = length $self->req->body;
    $self->render(text => "You uploaded $size bytes to /hello.");
  };

  # GET|POST|PATCH /bye
  any [qw(GET POST PATCH)] => '/bye' => sub {
    my $self = shift;
    $self->render(text => 'Bye World!');
  };

  # * /whatever
  any '/whatever' => sub {
    my $self   = shift;
    my $method = $self->req->method;
    $self->render(text => "You called /whatever with $method.");
  };

  app->start;

=head2 オプショナルなプレースホルダー

ルーティング(routes)では、プレースホルダをオプションにするために、デフォルト値を与えることができます。

すべてのプレースホルダーは値を必要としますが、
プレースホルダーにデフォルト値を設定することにより
キャプチャをオプショナルなものにすることができます。
プレースホルダーに属していないデフォルト値は
単純にスタッシュにマージされます。

  use Mojolicious::Lite;

  # /hello
  # /hello/Sara
  get '/hello/:name' => {name => 'Sebastian', day => 'Monday'} => sub {
    my $self = shift;
    $self->render('groovy', format => 'txt');
  };

  app->start;
  __DATA__

  @@ groovy.txt.ep
  My name is <%= $name %> and it is <%= $day %>.

=head2 制約的なプレースホルダー

プレースホルダーをより制約的なものにする最も簡単なもうひとつの方法は、
可能な値をリストすることです。

  use Mojolicious::Lite;

  # /test
  # /123
  any '/:foo' => [foo => [qw(test 123)]] => sub {
    my $self = shift;
    my $foo  = $self->param('foo');
    $self->render(text => "Our :foo placeholder matched $foo");
  };

  app->start;

すべてのプレースホルダーは内部的には正規表現にコンパイルされます。
この処理は簡単にカスタマイズすることができます。

  use Mojolicious::Lite;

  # /1
  # /123
  any '/:bar' => [bar => qr/\d+/] => sub {
    my $self = shift;
    my $bar  = $self->param('bar');
    $self->render(text => "Our :bar placeholder matched $bar");
  };

  app->start;

C<^>とC<$>を使ったりグループC<(...)>のキャプチャは行わないでください。
プレースホルダーは内部の大きな正規表現の一部だからです。
けれどもC<(?:...)>は大丈夫。

=head2 アンダー(Under)

認証や複数のルーティングの間でコードの共有はC<under>構文を使うことで簡単に実現できます。すべての続くルーティングはunderコールバックが真値を返したときだけ評価されます。

  use Mojolicious::Lite;

  # nameパラメータを元にした認証
  under sub {
    my $self = shift;

    # 認証されなかった
    my $name = $self->param('name') || '';
    return 1 if $name eq 'Bender';

    # 認証されなかった
    $self->render('denied');
    return;
  };

  # / (with authentication)
  get '/' => 'index';

  app->start;
  __DATA__;

  @@ denied.html.ep
  You are not Bender, permission denied.

  @@ index.html.ep
  Hi Bender.

プレフィックスをつけた複数のルーティングはC<under>のよい利用方法です。

  use Mojolicious::Lite;

  # /foo
  under '/foo';

  # /foo/bar
  get '/bar' => {text => 'foo bar'};

  # /foo/baz
  get '/baz' => {text => 'foo baz'};

  # /
  under '/' => {msg => 'whatever'};

  # /bar
  get '/bar' => {inline => '<%= $msg %> works'};

  app->start;

関連したルーティングをグループ化(C<group>)することもできます。
ネストされた複数のC<under>を可能にします。

  use Mojolicious::Lite;

  # Global logic shared by all routes
  under sub {
    my $self = shift;
    return 1 if $self->req->headers->header('X-Bender');
    $self->render(text => "You're not Bender.");
    return;
  };

  # Admin section
  group {

    # Local logic shared only by routes in this group
    under '/admin' => sub {
      my $self = shift;
      return 1 if $self->req->heaers->header('X-Awesome');
      $self->render(text => "You're not awesome enough.");
      return;
    };

    # GET /admin/dashboard
    get '/dashboard' => {text => 'Nothing to see here yet.'};
  };

  # GET /welcome
  get '/welcome' => {text => 'Hi Bender.'};

  app->start;

=head2 フォーマット

「フォーマット(formats)」はファイルの拡張子を見ることによって自動的に検出されます。

  use Mojolicious::Lite;

  # /detection.html
  # /detection.txt
  get '/detection' => sub {
    my $self = shift;
    $self->render('detected');
  };

  app->start;
  __DATA__

  @@ detected.html.ep
  <!DOCTYPE html>
  <html>
    <head><title>Detected</title></head>
    <body>HTML was detected.</body>
  </html>

  @@ detected.txt.ep
  TXT was detected.

制約的なプレースホルダーは、フォーマットの検知にも利用されます。

  use Mojolicious::Lite;

  # /hello.json
  # /hello.txt
  get '/hello' => [format => [qw(json txt)]] => sub {
    my $self = shift;
    return $self->render(json => {hello => 'world'})
      if $self->stash('format') eq 'json';
    $self->render(text => 'hello world');
  };

  app->start;

フォーマットの検知を無効にすることもできます。

  use Mojolicious::Lite;

  # /hello
  get '/hello' => [format => 0] => {text => 'No format detection.'};

  # Disable detection and allow the following routes selective re-enabling
  under [format => 0];

  # /foo
  get '/foo' => {text => 'No format detection again.'};

  # /bar.txt
  get '/bar' => [format => 'txt'] => {text => ' Just one format.'};

  app->start;

=head2 コンテントネゴシエーション

異なる表現のリソースの表現や本当のRESTfulなコンテントネゴーシエーションの必要のために、
[[Mojolicious::Controller]]のC<respond_to>を使用することもできます。

  use Mojolicious::Lite;

  # /hello (Accept: application/json)
  # /hello (Accept: application/xml)
  # /hello.json
  # /hello.xml
  # /hello?format=json
  # /hello?format=xml
  get '/hello' => sub {
    my $self = shift;
    $self->respond_to(
      json => {json => {hello => 'world'}},
      xml  => {text => '<hello>world</hello>'},
      any  => {data => '', status => 204}
    );
  };

  app->start;

MIMEタイプのマッピンは、[[Mojolicious]]のC<types>によって、拡張したり、変更したりすることができます。

  app->types->type(rdf => 'application/rdf+xml');

=head2 静的ファイル

テンプレートと似ていますが、単一の拡張子とBase64エンコーディングに限られますが、静的ファイルはC<DATA>セクションの中に、インラインで記述することができます。

  use Mojolicious::Lite;

  app->start;
  __DATA__

  @@ something.js
  alert('hello!');

  @@ test.txt (base64)
  dGVzdCAxMjMKbGFsYWxh

外部に配置された静的ファイルは単一の拡張子に制限されず、
C<public>ディレクトリが存在すれば自動的にサーブさｒます。

  $ mkdir public
  $ mv something.js public/something.js
  $ mv mojolicious.tar.gz public/mojolicious.tar.gz

両方ともルーティングよりも高い優先順位を持ちます。

=head2 外部テンプレート

外部テンプレートはC<templates>ディレクトリの中からレンダラーによって検索されます。
これはC<DATA>セクションよりも高い優先順位を持ちます。

  # "templates/foo/bar.html.ep"というテンプレートを描画する
  any '/external' => sub {
    my $self = shift;

    # templates/foo/bar.html.ep
    $self->render('foo/bar');
  };

=head2 条件

[[Mojolicious::Plugin::HeaderCondition]]からC<agent>やC<host>のような条件
を使用すればより強力なルーティングを構築することができます。

  use Mojolicious::Lite;

  # Firefox
  get '/foo' => (agent => qr/Firefox/) => sub {
    my $self = shift;
    $self->render(text => 'Congratulations, you are using a cool browser.');
  };

  # Internet Explorer
  get '/foo' => (agent => qr/Internet Explorer/) => sub {
    my $self = shift;
    $self->render(text => 'Dude, you really need to upgrade to Firefox.');
  };

  # http://mojolicio.us/bar
  get '/bar' => (host => 'mojolicio.us') => sub {
    my $self = shift;
    $self->render(text => 'Hello Mojolicious.');
  };

  app->start;

=head2 セッション

セッションの基礎となる署名つき(signed)クッキーは、それを使用し始めてすぐに活用できます。

  use Mojolicious::Lite;

  # アクションとテンプレートの中のセッションデータへのアクセス
  get '/counter' => sub {
    my $self = shift;
    $self->session->{counter}++;
  };

  app->start;
  __DATA__

  @@ counter.html.ep
  Counter: <%= session 'counter' %>

署名付き(signed)クッキーを本当にセキュアなものにするためにカスタマイズした
[[Mojolicious]]のC<secret>を必ず設定してください。

  app->secrets(['My secret passphrase here']);

=head2 ファイルアップロード

C<multipart/form-data>リクエストを通してアップロードされたすべてのファイルは自動的に
[[Mojo::Upload]]のインスタンスとして利用可能になります。
メモリの使用率を気にする必要はありません。
C<250KB>を超えるすべてのファイルは自動的に一時ファイルに保存されるからです。

  use Mojolicious::Lite;

  # DATAセクションのformをアップロード
  get '/' => 'form';

  # Multipartのアップロードのハンドラ
  post '/upload' => sub {
    my $self = shift;

    # ファイルサイズのチェック
    return $self->render(text => 'File is too big.', status => 200)
      if $self->req->is_limit_exceeded;

    # アップロードされたファイルを処理
    return $self->redirect_to('form')
      unless my $example = $self->param('example');
    my $size = $example->size;
    my $name = $example->filename;
    $self->render(text => "Thanks for uploading $size byte file $name.");
  };

  app->start;
  __DATA__

  @@ form.html.ep
  <!DOCTYPE html>
  <html>
    <head><title>Upload</title></head>
    <body>
      %= form_for upload => (enctype => 'multipart/form-data') => begin
        %= file_field 'example'
        %= submit_button 'Upload'
      % end
    </body>
  </html>

とても巨大なファイルのアップロードから守るために、
デフォルトでC<10MB>のグローバルな制限があります。
これはC<MOJO_MAX_MESSAGE_SIZE>環境変数で変更することができます。

  # 制限を1GBに増やす
  $ENV{MOJO_MAX_MESSAGE_SIZE} = 1073741824;

=head2 ユーザーエージェント

[[Mojo::UserAgent]]は、完全に機能を備えたHTTP 1.1とWebSocketの組み込みのユーザーエージェントです。
[[Mojolicious::Plugin::DefaultHelpers]]のC<ua>を通して利用できます。
特に[[Mojo::JSON]]と[[Mojo::DOM]]の組み合わせはとても強力なツールです。

  use Mojolicious::Lite;

  # ブロッキング
  get '/headers' => sub {
    my $self = shift;
    my $url  = $self->param('url') || 'http://mojolicio.us';
    my $dom  = $self->ua->get($url)->res->dom;
    $self->render(json => [$dom->find('h1, h2, h3')->text->each]);
  };

  # ノンブロッキング
  get '/title' => sub {
    my $self = shift;
    $self->ua->get('mojolicio.us' => sub {
      my ($ua, $tx) = @_;
      $self->render(data => $tx->res->dom->at('title')->text);
    });
  };

  # 並列のノンブロッキング
  get '/titles' => sub {
    my $self = shift;
    my $delay = Mojo::IOLoop->delay(sub {
      my ($delay, @titles) = @_;
      $self->render(json => \@titles);
    });
    for my $url ('http://mojolicio.us', 'https://metacpan.org') {
      my $end = $delay->begin(0);
      $self->ua->get($url => sub {
        my ($ua, $tx) = @_;
        $end->($tx->res->dom->html->head->title->text);
      });
    }
  };

  app->start;

ユーザーエージェントについてのより多くの情報は[[Mojolicious::Guides::Cookbook]]のC<ユーザーエージェント>の項目にあります。

=head2 WebSockets

WebSocketアプリケーションはこれまでに見たこともないくらい簡単です。
[[Mojo::Transaction::WebSocket]]のC<json>と同じイベントを、[[Mojolicious::Controller]]のC<on>を使って購読することによってメッセージを受信することができます。
[[Mojolicious::Controller]]のC<send>を使ってメッセージを返却することもできます。

  use Mojolicious::Lite;

  websocket '/echo' => sub {
    my $self = shift;
    $self->on(json => sub {
      my ($self, $hash) = @_;
      $hash->{msg} = "echo: $hash->{msg}";
      $self->send({json => $hash});
    });
  };

  get '/' => 'index';

  app->start;
  __DATA__

  @@ index.html.ep
  <!DOCTYPE html>
  <html>
    <head>
      <title>Echo</title>
      <script>
        var ws = new WebSocket('<%= url_for('echo')->to_abs %>');
        ws.onmessage = function (event) {
          document.body.innerHTML += JSON.parse(event.data).msg;
        };
        ws.onopen = function (event) {
          ws.send(JSON.stringify({msg: 'I ♥ Mojolicious!'}));
        };
      </script>
    </head>
  </html>

=head2 モード

ポータブルにデバッグメッセージを収集するために、[[Mojo]]のC<log>メソッドで[[Mojo::Log]]オブジェクトを利用することができ、[[Mojolicious]]の処理モードを変更することによって、後にプロダクションへのセットアップする場合は、自動的に無効にすることができます。
これらは[[Mojolicious]]のC<mode>属性によっても変更することができます。

  use Mojolicious::Lite;

  # startupの間にモードに特有のメッセージを準備する
  my $msg = app->mode eq 'development' ? 'Development!' : 'Something else!';

  get '/' => sub {
    my $self = shift;
    $self->app->log->debug('Rendering mode specific message.');
    $self->render(text => $msg);
  };

  app->log->debug('Starting application.');
  app->start;

デフォルトの処理モードは通常はC<development>ですが、コマンドラインオプションかC<MOJO_MODE>あるいはC<PLACK_ENV>環境変数で変更することもできます。C<development>モード以外のモードでは、C<debug>からC<info>のログレベルにあがります。

  $ ./myapp.pl daemon -m production

すべてのメッセージはC<STDERR>に出力されるか、
C<log>ディレクトリが存在している場合はC<log/$mode.log>に出力されます。

  $ mkdir log

モードの変更は、特定のC<exception>やC<not_found>テンプレートなどの、
フレームワークの他の側面にも少し影響を与えます。

=head2 試験

アプリケーションのテストをするのはとても簡単です。C<t>ディレクトリを作成して
普通のPerlの単体テストを書くだけです。[[Test::Mojo]]のおかげで、
とても楽しいです。

  use Test::More;
  use Test::Mojo;

  use FindBin;
  require "$FindBin::Bin/../myapp.pl";

  my $t = Test::Mojo->new;
  $t->get_ok('/')->status_is(200)->content_like(qr/Funky/);

  done_testing();

[[Mojolicious::Command::test]]コマンドを使ってすべての単体テストを実行できます。

  $ ./myapp.pl test
  $ ./myapp.pl test -v

テストでノイズを少なくするためにテストファイルの中でアプリケーションのログレベルを直接変更することができます。

  $t->app->log->level('debug');

=head2 さらに

あなたは今や[[Mojolicious::Guides]]を続けてゆくことができます。
楽しむのを忘れないで!
