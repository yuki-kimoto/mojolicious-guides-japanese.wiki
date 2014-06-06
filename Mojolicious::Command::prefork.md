=encoding utf8

=head1 名前

Mojolicious::Command::prefork - プリフォークコマンド

=head1 使い方

  Usage: APPLICATION prefork [OPTIONS]

    ./myapp.pl prefork -m production -l http://*:8080
    ./myapp.pl prefork -l http://127.0.0.1:8080 -l https://[::]:8081

  Options:
    -A, --accepts <number>               Number of connections for workers to
                                         accept, defaults to 1000.
    -a, --accept-interval <seconds>      Accept interval, defaults to 0.025.
    -b, --backlog <size>                 Listen backlog size, defaults to
                                         SOMAXCONN.
    -c, --clients <number>               Maximum number of concurrent clients,
                                         defaults to 1000.
    -G, --graceful-timeout <seconds>     Graceful timeout, defaults to 20.
    -g, --group <name>                   Group name for process.
        --heartbeat-interval <seconds>   Heartbeat interval, defaults to 5.
    -H, --heartbeat-timeout <seconds>    Heartbeat timeout, defaults to 20.
    -i, --inactivity <seconds>           Inactivity timeout, defaults to the
                                         value of MOJO_INACTIVITY_TIMEOUT or
                                         15.
        --lock-file <path>               Path to lock file, defaults to a
                                         random file.
    -L, --lock-timeout <seconds>         Lock timeout, defaults to 1.
    -l, --listen <location>              One or more locations you want to
                                         listen on, defaults to the value of
                                         MOJO_LISTEN or "http://*:3000".
        --multi-accept <number>          Number of connection to accept at
                                         once, defaults to 50.
    -P, --pid-file <path>                Path to process id file, defaults to
                                         a random file.
    -p, --proxy                          Activate reverse proxy support,
                                         defaults to the value of
                                         MOJO_REVERSE_PROXY.
    -r, --requests <number>              Maximum number of requests per
                                         keep-alive connection, defaults to
                                         25.
    -u, --user <name>                    Username for process.
    -w, --workers <number>               Number of workers, defaults to 4.

=head1 説明

[[Mojolicious::Command::prefork]]は[[Mojo::Server::Prefork]]のバックエンドで
アプリケーションを開始します。

This is a core command, that means it is always enabled and its code a good
example for learning to build new commands, you're welcome to fork it.

See L<Mojolicious::Commands/"COMMANDS"> for a list of commands that are
available by default.

=head1 ATTRIBUTES

L<Mojolicious::Command::prefork> inherits all attributes from
L<Mojolicious::Command> and implements the following new ones.

=head2 description

  my $description = $prefork->description;
  $prefork        = $prefork->description('Foo!');

Short description of this command, used for the command list.

=head2 usage

  my $usage = $prefork->usage;
  $prefork  = $prefork->usage('Foo!');

Usage information for this command, used for the help screen.

=head1 METHODS

L<Mojolicious::Command::prefork> inherits all methods from
L<Mojolicious::Command> and implements the following new ones.

=head2 run

  $prefork->run(@ARGV);

Run this command.

=head1 SEE ALSO

L<Mojolicious>, L<Mojolicious::Guides>, L<http://mojolicio.us>.

=cut