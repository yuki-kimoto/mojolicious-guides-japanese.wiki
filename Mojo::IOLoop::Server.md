=encoding utf8

[[Mojolicious API リファレンス]]

=head1 名前

Mojo::IOLoop::Server - 非同期のTCPサーバー

=head1 使い方

  use Mojo::IOLoop::Server;

  # リッスンソケットを生成
  my $server = Mojo::IOLoop::Server->new;
  $server->on(accept => sub {
    my ($server, $handle) = @_;
    ...
  });
  $server->listen(port => 3000);

  # コネクションの受け入れの開始と終了
  $server->resume;
  $server->pause;

=head1 説明

[[Mojo::IOLoop::Server]]は[[Mojo::IOLoop]]のためにTCPコネクションを受け入れます。
このモジュールは実験的なもので、警告なしに変更される可能性があることに注意してください。

=head1 イベント

L<Mojo::IOLoop::Server>次のイベントを放射することができます。

=head2 C<accept>

  $server->on(accept => sub {
    my ($server, $handle) = @_;
  });

それぞれの受け入れた接続のために安全に放射されます。

=head1 属性

[[Mojo::IOLoop::Server]]は次の属性を実装しています。

=head2 C<accepts>

  my $accepts = $server->accepts;
  $server     = $server->accepts(10);

一度に受け入れることが可能な接続の数。デフォルトはC<10>です。

=head2 C<iowatcher>

  my $watcher = $server->iowatcher;
  $server     = $server->iowatcher(Mojo::IOWatcher->new);

低レベルのイベントウォッチャー。
デフォルトはグローバルな[[Mojo::IOLoop]]シングルトンのC<iowatcher>属性の値です。

=head1 メソッド

[[Mojo::IOLoop::Server]]は[[Mojo::EventEmitter]]からすべてのメソッドを継承し、
次の新しいメソッドを実装しています。

=head2 C<listen>

  my $id = $loop->listen(port => 3000);

新しいリッスン(listen)ソケットを生成します。
TLSのサポートはL<IO::Socket::SSL>にIPv6のサポートはL<IO::Socket::IP>
に依存していることに注意してください。

下記のオプションが現在利用できます。

=over 2

=item C<address>

リッスンするローカルアドレス。デフォルトはすべてをリッスンします。

=item C<backlog>

最大のバックログサイズ。デフォルトはC<SOMAXCONN>。

=item C<port>

リッスンするポート。

=item C<tls>

TLSを有効にします。

=item C<tls_cert>

TLS証明書ファイルのパス。デフォルトは組み込みのテスト証明書です。

=item C<tls_key>

TLSキーファイルへのパス。デフォルトは組み込みのテストキーです。

=item C<tls_ca>

TLS認証局ファイルかディレクトリ。

=back

=head2 C<generate_port>

  my $port = $server->generate_port;

フリーのTCPポートを検索します。

=head2 C<pause>

  $server->pause;

接続の受け入れを停止します。

=head2 C<resume>

  $server->resume;

接続の受け入れを開始します。

=head1 参考

L<Mojolicious>, L<Mojolicious::Guides>, L<http://mojolicio.us>.

(2011/12/11更新)

=cut


