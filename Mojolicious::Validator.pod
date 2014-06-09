=encoding utf8

=head1 名前

Mojolicious::Validator - パラメーターの検証

=head1 SYNOPSIS

  use Mojolicious::Validator;

  my $validator  = Mojolicious::Validator->new;
  my $validation = $validator->validation;
  $validation->input({foo => 'bar'});
  $validation->required('foo')->like(qr/ar$/);
  say $validation->param('foo');

=head1 説明

[[Mojolicious::Validator]]は[[Mojolicious]]のためにパラメーターを検証します。

=head1 チェック

これらの検証チェックがデフォルトで利用可能です。

=head2 equal_to

  $validation->equal_to('foo');

値がもうひとつのフィールドの値に等しいことを必要とする。

=head2 in

  $validation->in(qw(foo bar baz));

値が、リストにある複数の値のひとつにマッチすることを必要とする。

=head2 like

  $validation->like(qr/^[A-Z]/);

値が、正規表現にマッチすることを必要とする。

=head2 size

  $validation->size(2, 5);

文字列の値の長さが、これらの二つの値の間にあることを必要とする。

=head1 属性

[[Mojolicious::Validator]]は次の属性を実装しています。

=head2 checks

  my $checks = $validator->checks;
  $validator = $validator->checks({size => sub {...}});

検証チェックを登録します。デフォルトでC<equal_to>, C<in>,
C<like>とC<size>が利用できます。

=head1 メソッド

[[Mojolicious::Validator]]は[[Mojo::Base]]を継承しており、
次の新しいものを実装しています。

=head2 add_check

  $validator = $validator->add_check(size => sub {...});

新しい検証チェックを登録します。

=head2 validation

  my $validation = $validator->validation;

検証を実行するための[[Mojolicious::Validator::Validation]]オブジェクトを生成します。

  my $validation = $validator->validation;
  $validation->input({foo => 'bar'});
  $validation->required('foo')->size(1, 5);
  say $validation->param('foo');

=head1 参考

L<Mojolicious>, L<Mojolicious::Guides>, L<http://mojolicio.us>.

(Mojolicious 5.03を反映)

=cut
