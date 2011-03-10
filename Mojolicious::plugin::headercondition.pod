=encoding utf8

[[Mojolicious API リファレンス]]

=head1 Mojolicious::Plugin::HeaderCondition

=head1 NAME

Mojolicious::Plugin::HeaderCondition - ヘッダー条件プラグイン

=head1 SYNOPSIS

  # Mojolicious
  $self->plugin('header_condition');

  # Must match all of these headers
  $self->routes->route('/:controller/:action')->over(headers => {
    X-Secret-Header => 'Foo',
    Referer => qr/^https?:\/\/example\.com\//
  })->to('foo#bar');

  # Mojolicious::Lite
  plugin 'header_condition';
  get '/' => (headers => {'Referer' => qr/^https?:\/\/example\.com\//})
    => sub {...};

=head1 DESCRIPTION

L<Mojolicous::Plugin::HeaderCondition> is a routes condition for header based
routes.

=head1 METHODS

L<Mojolicious::Plugin::HeaderCondition> inherits all methods from
L<Mojolicious::Plugin> and implements the following new ones.

=head2 C<register>

  $plugin->register;

Register condition in L<Mojolicious> application.

=head1 SEE ALSO

L<Mojolicious>, L<Mojolicious::Guides>, L<http://mojolicio.us>.

=cut