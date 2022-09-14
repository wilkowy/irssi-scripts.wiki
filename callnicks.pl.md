# callnicks.pl v1.0 (2018-02-19)

This is spam script. Use **only** for important announcements (call to action). Sends to channel space-separated list of all nicks on channel (except own and ignored) causing _beep_ on IRC clients, if enabled. Can send additional message with explanation.

Load to irssi: `/script load callnicks.pl`

Commands:
* `/callnicks [message]` - spams channel with a list of all nicks and sends (optional) message
* `/help callnicks` - short help

Settings:
* `/set callnicks_ignore` (string) - space-separated list of nicks to omit from calling