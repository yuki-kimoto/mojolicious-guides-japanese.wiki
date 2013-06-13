=head1 NAME

Mojo::Server::Prefork - ノンブロッキングIOのHTTPとWebSocketのプリフォークサーバー

=head1 使用方法

  use Mojo::Server::Prefork;

  my $prefork = Mojo::Server::Prefork->new(listen => ['http://*:8080']);
  $prefork->unsubscribe('request');
  $prefork->on(request => sub {
    my ($prefork, $tx) = @_;

    # Request
    my $method = $tx->req->method;
    my $path   = $tx->req->url->path;

    # Response
    $tx->res->code(200);
    $tx->res->headers->content_type('text/plain');
    $tx->res->body("$method request for $path!");

    # Resume transaction
    $tx->resume;
  });
  $prefork->run;

=head1 DESCRIPTION

[[Mojo::Server::Prefork]]は完全の機能を備えたUNIXに最適化された
プリフォークの非同期IOのHTTPとWebSocketの組み込みのサーバーです。
とてもよく試験されて信頼性のある[[ Mojo::Server::Daemon]]の上に
構築されており、C<IPv6>, C<TLS>, コメット(ロングポーリング),
キープアライブ, コネクションポーリング、タイムアウト,クッキー, マルチパート, 
複数のイベントループがサポートされています。
サーバーはプロセス管理のためにシグナルを使用しているので
シグナルハンドラーをアプリケーションの中で
修正するのは避けるべきです。

オプションのモジュールとしてL<EV>(4.0+), 
L<IO::Socket::SSL>(0.16+), L<IO::Socket::INET6>(1.75+)が
透過的にサポートされ、インストールされていれば利用されます。
個々の機能はC<MOJO_NO_IPV6>とC<MOJO_NO_TLS>環境変数で無効にすることもできます。

より知りたい場合は[[Mojolicious::Guides::Cookbook]]
をみてください。

=head1 シグナル

[[Mojo::Server::Prefork]]は次の
シグナルで実行時にコントロールすることができます。

=head2 マネージャー

=over 2

=item C<INT>, C<TERM>

すぐにサーバーをシャットダウンします。

=item C<QUIT>

緩やかにサーバーをシャットダウンします。

=item C<TTIN>

ワーカープールをひとつ増やします。

=item C<TTOU>

ワーカープールをひとつ減らします。

=back

=head2 ワーカー

=over 2

=item C<INT>, C<TERM>

すぐにワーカーを停止します。

=item C<QUIT>

緩やかにワーカーを停止します。

=back

=head1 イベント

[[Mojo::Server::Prefork]]は[[Mojo::Server::Daemon]] and
can emit the following new ones.

=head2 finish

  $prefork->on(finish => sub {
    my ($prefork, $graceful) = @_;
    ...
  });

サーバーがシャットダウンしたときに発行されます。

  $prefork->on(finish => sub {
    my ($prefork, $graceful) = @_;
    say $graceful ? 'Graceful server shutdown' : 'Server shutdown';
  });

=head2 heartbeat

  $prefork->on(heartbeat => sub {
    my ($prefork, $pid) = @_;
    ...
  });

ハートビートメッセージをワーカーから受信したときに発行されます。

  $prefork->on(heartbeat => sub {
    my ($prefork, $pid) = @_;
    say "Worker $pid has a heartbeat";
  });

=head2 reap

  $prefork->on(reap => sub {
    my ($prefork, $pid) = @_;
    ...
  });

子プロセスが死んだときに発行されます。

  $prefork->on(reap => sub {
    my ($prefork, $pid) = @_;
    say "Worker $pid stopped";
  });

=head2 spawn

  $prefork->on(spawn => sub {
    my ($prefork, $pid) = @_;
    ...
  });

ワーカープロセスが生み出されたときに発行されます。

  $prefork->on(spawn => sub {
    my ($prefork, $pid) = @_;
    say "Worker $pid started";
  });

=head2 wait

  $prefork->on(wait => sub {
    my $prefork = shift;
    ...
  });

新しいハートビートメッセージを待っている
マネージャーがスタートしたときに発行されます。

  $prefork->on(wait => sub {
    my $prefork = shift;
    my $workers = $prefork->workers;
    say "Waiting for heartbeat messages from $workers workers";
  });

=head1 属性

[[Mojo::Server::Prefork]]は[[Mojo::Server::Daemon]]
からすべての属性を継承しており、
次の新しい属性を実装しています。

=head2 accept_interval

  my $interval = $prefork->accept_interval;
  $prefork     = $prefork->accept_interval(0.5);

受けいれのミューテックスを獲得しようとするための
インターバルの秒数。
デフォルトはC<0.025>。
この値を変更するとパフォーマンスとアイドルCPU使用率
に影響を与えるので注意してください。

=head2 accepts

  my $accepts = $prefork->accepts;
  $prefork    = $prefork->accepts(100);

ワーカーが緩やかに停止する前に受け入れることが可能な接続の最大数。
デフォルトはC<1000>。
この値をC<0>に設定すると、ワーカーが新しい接続を無限に受け入れる
ことを許可します。
この値の半分まではロードバランシングを改善するためにランダムに
減らされ、いったん限界に達すると、ワーカーはハートビートメッセージの送信を
停止することに注意してください。

=head2 graceful_timeout

  my $timeout = $prefork->graceful_timeout;
  $prefork    = $prefork->graceful_timeout(15);

緩やかなワーカーの停止が、強制的なものになるまでの秒数。
デフォルトはC<20>。

=head2 heartbeat_interval

  my $interval = $prefork->heartbeat_intrval;
  $prefork     = $prefork->heartbeat_interval(3);

ハートビートの間隔の秒数。デフォルトはC<5>。

=head2 heartbeat_timeout

  my $timeout = $prefork->heartbeat_timeout;
  $prefork    = $prefork->heartbeat_timeout(2);

ハートビートのないワーカーが停止するまでの秒数。
デフォルトはC<20>。

=head2 lock_file

  my $file = $prefork->lock_file;
  $prefork = $prefork->lock_file('/tmp/prefork.lock');

ミューテックスロックファイルを受け入れるためのフルパス。
デフォルトは、ランダムな一時ファイル。

=head2 lock_timeout

  my $timeout = $prefork->lock_timeout;
  $prefork    = $prefork->lock_timeout(0.5);

ミューテックスの受け入れを待つときに、
ワーカーがブロックする最大の秒数。
デフォルトはC<1>。
この値を変更するとパフォーマンスとアイドルCPU使用率
に影響を与えるので注意してください。

=head2 multi_accept

  my $multi = $prefork->multi_accept;
  $prefork  = $prefork->multi_accept(100);

一度に受け入れることができる接続の数。
デフォルトはC<50>。

=head2 pid_file

  my $file = $prefork->pid_file;
  $prefork = $prefork->pid_file('/tmp/prefork.pid');

PIDファイルのフルパス。デフォルトはアプリケーションと同じ
ディレクトリのC<hypnotoad.pid>。
この値はサーバーが停止したときにのみ変更されることに
注意してください。

=head2 workers

  my $workers = $prefork->workers;
  $prefork    = $prefork->workers(10);

ワーカープロセスの数。デフォルトはC<4>。
経験則では、CPUコアあたり2ワーカープロセスを設定するのがよいでしょう。

=head1 メソッド

[[Mojo::Server::Prefork]]は[[Mojo::Server::Daemon]]からすべてのメソッドを
継承しており、次の新しいメソッドを実装しています。

=head2 check_pid

  my $pid = $prefork->check_pid;

C<pid_file>から実行されているサーバーのために
プロセスIDを取得するか、
サーバーが実行されていなければ、それを削除します。

  say 'Server is not running' unless $prefork->check_pid;

=head2 run

  $prefork->run;

サーバーを開始します。

=head1 参考

L<Mojolicious>, L<Mojolicious::Guides>, L<http://mojolicio.us>.

(2013/6/13更新)

=cut
