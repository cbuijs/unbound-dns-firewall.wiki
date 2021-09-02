# **THIS NEEDS TO BE UPDATED!**
### Wiki is way behind, I will do a major update soon/never. (ABANDONED).
<hr>
Welcome to the unbound-dns-firewall wiki!

All of this began when I started to search for an alternative for using <a href="https://unbound.net/">UNBOUND's</a> <a href="https://unbound.net/documentation/unbound.conf.html">"local-zone/data"</a> to block unwanted domains, which doesn't scale very well with large lists and trashes memory/CPU.

I also wanted to stay on <a href="https://unbound.net/">UNBOUND</a> for my DNS resolution purposes, but also liked the concept of <a href="https://github.com/conformal/adsuck">ADSUCK</a> using regex (ADSUCK has been abandoned though).

During my search/research I tripped over a Python <a href="https://github.com/ohitz/unbound-domainfilter">script</a> by <a href="https://github.com/ohitz">Oliver Hitz</a>, started to test it, optimized it, added regexp and a REFUSED feature, and some more informative logging.

And that is how they say: it all started!

Check the topics in the side-bar for more information. Also check the remarks/comments in [dns-firewall.py](https://github.com/cbuijs/unbound-dns-firewall/blob/master/dns-firewall.py).
