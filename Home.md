Welcome to the unbound-dns-firewall wiki!

All of this began when I started to search for an alternative for using <a href="https://unbound.net/">UNBOUND's</a> <a href="https://unbound.net/documentation/unbound.conf.html">"local-zone/data"</a> which doesn't scale very well with large lists and trashes memory. I also wanted to stay on <a href="https://unbound.net/">UNBOUND</a> for my DNS resolution purposes. Also liked the concept of <a href="https://github.com/conformal/adsuck">ADSUCK</a> using regex (ADSUCK has been abandoned though). During my search I tripped over a Python <a href="https://github.com/ohitz/unbound-domainfilter">script</a> by <a href="https://github.com/ohitz">Oliver Hitz</a>, started to test it, optimized it, added regexp and REFUSED feature, and some more informative logging.

Check the topics in the side-bar for more information. Also check the remarks/comments in [dns-firewall.py](https://github.com/cbuijs/unbound-dns-firewall/blob/master/dns-firewall.py).
