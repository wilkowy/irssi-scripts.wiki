# matchusers.pl v1.0 (2018-02-18)

Find users matching given pattern. Supports multiple networks.

Load to irssi: `/script load matchusers.pl`

Commands:
* `/matchusers [-options] pattern [channel]` - find users globally or on given/active channel
* `/help matchusers` - short help

Options:
* `-a` - match against `nick!ident@host` (default option)
* `-n` - match against nicks
* `-i` - match against idents
* `-h` - match against hosts
* `-r` - match against real names (excluded from default search)
* `-f` - display full hostname

Pattern wildcards:
* `*` - zero or more characters (any)
* `?` - one character (any)
* `%` - one digit (0-9)
* `&` - one alpha character (a-z)
