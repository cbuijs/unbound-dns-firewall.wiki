* <a href="http://unbound.net/">**UNBOUND**</a> V1.6.x or newer compiled with "--with-pythonmodule" (tested with 1.6.7).
* <a href="https://www.python.org/">**Python**</a> 2.7 or newer (tested with 2.7.13).
    * With standard modules **sys**, **commands** and **datetime** (should be part of the python distribution).
* Python <a href="https://pypi.python.org/pypi/regex">**regex**</a> module (`pip install regex`).
    * Tested/Works with version 2018.01.10.
    * Make sure the `sys.path.append` line points to the `lib` directory where regex can be found.
    * Note: Alternatively you could use standard `re` instead, but is slower and has backtrack issues.
* Python <a href="https://github.com/jsommers/pytricia">**pytricia**</a> module (`pip install pytricia`).
    * Tested/Works with version 1.0.0</a>.
    * Make sure the `sys.path.append` line points to the `lib` directory where pysubnettree can be found.
* Python <a href="https://pypi.python.org/pypi/expiringdict">**expiringdict**</a> module (`pip install expiringdict`).
    * Tested/Works with version 1.1.4.
    * Make sure the `sys.path.append` line points to the `lib` directory where expiringdict can be found.

**Note:** Everything tested/works on <a href="https://www.debian.org">Debian</a> version 9.3 (Stretch).