At start, it reads the following files (included in this repo, updated every 24 hours):

**NEEDS TO BE UPDATED, THIS IS OUTDATED**
- domain.blacklist  : contains a domain or IP per line to block.
- regex.blacklist   : contains a regex per line to match a domain or IP to block.
- domain.whitelist  : contains a domain or IP per line to pass through.
- regex.whitelist   : contains a regex per line to match a domain or IP to pass through.

Note: IP's will only be checked against responses. Also, IPv6 addresses need to be fully written
out, no shortcuts, all nibbles padded with zeroes and lower-case.
(example: 2001:cafe:0002:0bad:ba1d:babe:0123:beef).

For every query sent and response received to unbound, the extension checks if name/ip is
in the lists and matches. If it is in the whitelist, processing continues
as usual (i.e. unbound will resolve it). If it is in the blacklist, unbound
stops resolution and returns the IP address configured in intercept_address (or
REFUSED if left empty).

**Note**: The whitelist has precedence over blacklist (you cannot blacklist a whitelisted entry).

The whitelist and blacklist domain/ip matching is done with every requested domain
and includes it subdomains (so "`doubleclick.net`" will block that domain and all it's subs).

The regex versions will match whatever is defined. It will match sequentially
and stops processing after the first hit.

