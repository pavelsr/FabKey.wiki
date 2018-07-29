Test telegram servers:

`curl -x socks5://user2:secret2@localhost:1080 https://web.telegram.org`

`curl https://api.telegram.org`


```
Mojo::Reactor::Poll: Timer failed: ERROR: SSL connect attempt failed
 at /usr/local/share/perl/5.20.2/WWW/Telegram/BotAPI.pm line 208.
	WWW::Telegram::BotAPI::api_request() called at /usr/local/share/perl/5.20.2/WWW/Telegram/BotAPI.pm line 76
	WWW::Telegram::BotAPI::AUTOLOAD(WWW::Telegram::BotAPI=HASH(0x25d0c60)) called at bot_embedded.pl line 221
	main::__ANON__(Mojo::IOLoop=HASH(0x2280110)) called at /usr/local/share/perl/5.20.2/Mojo/IOLoop.pm line 226
	Mojo::IOLoop::__ANON__(Mojo::Reactor::Poll=HASH(0x194d4a8)) called at /usr/local/share/perl/5.20.2/Mojo/Reactor/Poll.pm line 143
	eval {...} called at /usr/local/share/perl/5.20.2/Mojo/Reactor/Poll.pm line 143
	Mojo::Reactor::Poll::_try(Mojo::Reactor::Poll=HASH(0x194d4a8), "Timer", CODE(0x29c3380)) called at /usr/local/share/perl/5.20.2/Mojo/Reactor/Poll.pm line 81
	Mojo::Reactor::Poll::one_tick(Mojo::Reactor::Poll=HASH(0x194d4a8)) called at /usr/local/share/perl/5.20.2/Mojo/Reactor/Poll.pm line 99
	Mojo::Reactor::Poll::start(Mojo::Reactor::Poll=HASH(0x194d4a8)) called at /usr/local/share/perl/5.20.2/Mojo/IOLoop.pm line 136
	Mojo::IOLoop::start(Mojo::IOLoop=HASH(0x2280110)) called at /usr/local/share/perl/5.20.2/Mojo/Server/Daemon.pm line 39
	Mojo::Server::Daemon::run(Mojo::Server::Daemon=HASH(0x29de380)) called at /usr/local/share/perl/5.20.2/Mojolicious/Command/daemon.pm line 23
	Mojolicious::Command::daemon::run(Mojolicious::Command::daemon=HASH(0x29de980), "-l", "http://*:8080") called at /usr/local/share/perl/5.20.2/Mojolicious/Commands.pm line 54
	Mojolicious::Commands::run(Mojolicious::Commands=HASH(0x29de368), "daemon", "-l", "http://*:8080") called at /usr/local/share/perl/5.20.2/Mojolicious.pm line 192
	Mojolicious::start(Mojolicious::Lite=HASH(0x2781bf8)) called at bot_embedded.pl line 245
```