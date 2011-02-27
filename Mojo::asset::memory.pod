=encoding utf8

=head1 Mojo::Asset::Memory

=head1 NAME

Mojo::Asset::Memory - インメモリー資源

=head1 使い方

  use Mojo::Asset::Memory;

  my $asset = Mojo::Asset::Memory->new;
  $asset->add_chunk('foo bar baz');
  print $asset->slurp;

=head1 説明

[[Mojo::Asset::Memory]]はインメモリー資源のためのコンテナです。

=head1 メソッド

[[Mojo::Asset::Memory]]は[[Mojo::Asset]]のすべてのメソッドを継承しており、
次の新しいメソッドを実装しています。

=head2 C<new>

  my $asset = Mojo::Asset::Memory->new;

[[Mojo::Asset::Memory]]オブジェクトを構築します。

=head2 C<add_chunk>

  $asset = $asset->add_chunk('foo bar baz');

データのチャンクを資源に追加します。

=head2 C<contains>

  my $position = $asset->contains('bar');

資源が特定の文字列を含んでいるかをチェックします。

=head2 C<get_chunk>

  my $chunk = $asset->get_chunk($offset);

特定の位置から始まる、データのチャンクを取得します。

=head2 C<move_to>

  $asset = $asset->move_to('/foo/bar/baz.txt');

資源データを指定したファイルに移動します。

=head2 C<size>

  my $size = $asset->size;

資源データのバイトサイズです。

=head2 C<slurp>

  my $string = $file->slurp;

一度にすべての資源データを読み込みます。

=head1 参考

L<Mojolicious>, L<Mojolicious::Guides>, L<http://mojolicio.us>.

=cut