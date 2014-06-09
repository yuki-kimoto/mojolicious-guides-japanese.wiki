=encoding utf8

=head1 NAME

Mojolicious::Validator::Validation - 検証の実行

=head1 使い方

  use Mojolicious::Validator;
  use Mojolicious::Validator::Validation;

  my $validator = Mojolicious::Validator->new;
  my $validation
    = Mojolicious::Validator::Validation->new(validator => $validator);
  $validation->input({foo => 'bar'});
  $validation->required('foo')->in(qw(bar baz));
  say $validation->param('foo');

=head1 DESCRIPTION

[[Mojolicious::Validator::Validation]]は[[Mojolicious::Validator]]による検証チェック
を実行します。

=head1 属性

[[Mojolicious::Validator::Validation]]は次の属性を実装しています。

=head2 csrf_token

  my $token   = $validation->token;
  $validation = $validation->token('fa6a08...');

CSRFトークン.

=head2 input

  my $input   = $validation->input;
  $validation = $validation->input({foo => 'bar', baz => [123, 'yada']});

検証されるデータ

=head2 output

  my $output  = $validation->output;
  $validation = $validation->output({});

検証されたデータ。

=head2 topic

  my $topic   = $validation->topic;
  $validation = $validation->topic('foo');

現在検証されているフィールドの名前

=head2 validator

  my $validator = $validation->validator;
  $validation   = $validation->validator(Mojolicious::Validator->new);

この検証が属する[[Mojolicious::Validator]]オブジェクト

=head1 メソッド

[[Mojolicious::Validator::Validation]]は[[Mojo::Base]]から
すべてのメソッドを継承しており、次の新しいメソッドを実装しています。

=head2 check

  $validation = $validation->check('size', 2, 7);

現在のトピック(C<topic>)のすべての値に対して、検証チェックを実行します。
最初のひとつが失敗すれば、残りの検証は行われません。

=head2 csrf_protect

  $validation = $validation->csrf_protect;

C<csrf_token>を検証し、クロスサイトリクエストフォージェリーから保護します。

=head2 error

  my $err     = $validation->error('foo');
  $validation = $validation->error(foo => ['custom_check']);

失敗した検証のために詳細を設定します。
フィールドあたりひとつだけ設定できます。

  my ($check, $result, @args) = @{$validation->error('foo')};

=head2 has_data

  my $bool = $validation->has_data;

C<input>が検証のために利用できるデータを持っているかチェックします。

=head2 has_error

  my $bool = $validation->has_error;
  my $bool = $validation->has_error('foo');

検証結果にエラーがあるかをチェックします。
デフォルトですべてのフィールドをチェックします。

=head2 is_valid

  my $bool = $validation->is_valid;
  my $bool = $validation->is_valid('foo');

検証が成功し、フィールドが値を持っているかをチェックします。
デフォルトで現在のC<topic>をチェックします。

=head2 optional

  $validation = $validation->optional('foo');

検証トピック(C<topic>)を変更します。

=head2 param

  my @names       = $validation->param;
  my $foo         = $validation->param('foo');
  my @foo         = $validation->param('foo');
  my ($foo, $bar) = $validation->param(['foo', 'bar']);

検証パラメーターにアクセスします。
[[Mojolicious::Controller]]のC<param>に似ています。

=head2 required

  $validation = $validation->required('foo');

検証のトピック(C<topic>)を変更し、値が存在する、空の文字列ではないことを確実にします。

=head1 オートロード

属性とメソッドに加えて、C<validator>で提供される[[Mojolicious::Validator::Validation]]上のすべてのチェックを利用できます。C<check>に似ています。

  $validation->required('foo')->size(2, 5)->like(qr/^[A-Z]/);
  $validation->optional('bar')->equal_to('foo');
  $validation->optional('baz')->in(qw(test 123));

=head1 参考

L<Mojolicious>, L<Mojolicious::Guides>, L<http://mojolicio.us>.

(Mojolicious 5.03を反映)

=cut
