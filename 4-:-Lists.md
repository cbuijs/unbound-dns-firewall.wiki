List are processed in the order of "Whitelist" first, and when not matched, blacklists are checked. When whitelisted it always go "passthru". E.g. you cannot blacklist a whitelisted entry.

There are four lists to consider (this repo provides them, and are updated at least once per 24 hours):

* Domain/IP Blacklist (default: /etc/unbound/domain.blacklist)
* Domain/IP Whitelist (default: /etc/unbound/domain.whitelist)
* Regex Blacklist (default: /etc/unbound/regex.blacklist)
* Regex Whitelist (default: /etc/unbound/regex.whitelist)

Note: For all lists use one entry (Domain, IP or Regex) per line. Examples:

A subnet: 10.1.1.0/22

An IP: 192.168.1.1

A Domain: bad.company.com

A Regex: ^(ad|banner)[s]*\.


IP's are only checked in RESPONSES (more processing, can be switched off by setting "`checkresponses`" to False). In the Black/Whitelists the notation is CIDR format. Like 10.1.2.0/25, single IP addresses can omit the /32 or /128.