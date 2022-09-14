# findclones.pl v1.0 (2018-02-19)

Security script to find clones (same ident, host, etc.). Supports multiple networks.

Load to irssi: `/script load findclones.pl`

Commands:
* `/findclones [-options] [channel]` - find clones globally or on given/active channel
* `/help findclones` - short help

Options:
* `-a` - find all clones (default option)
* `-h` - find host clones (`*!*@host`)
* `-i` - find ident clones (`*!ident@*`)
* `-u` - find user clones (`*!ident@host`)
* `-p` - find proxy clones (`xxx.xxx.xxx.*`, `XXXX:XXXX:XXXX:XXXX:*`, `*.domain.tld`; excluded from default search)
* `-l` - if ident is prefixed [^~+=-] then uses `*ident`
