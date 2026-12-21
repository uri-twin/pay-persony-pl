# AGENTS.md — uri-twin/pay-persony-pl

Follow `/home/tom/github/AGENTS.md` and `.governance/manifest.json`.
- Authentication via PersonAuth (`pay-persony-pl`) is mandatory (`HTTP 401` when unauthenticated).
- Keep channel HMAC secrets strictly outside Git in `/var/www/vhosts/persony.pl/pay-persony-pl-private/channel.config.php`.
- Run `make test` and `wellman check` before claiming done.
