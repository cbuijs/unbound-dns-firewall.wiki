* UNBOUND V1.6.x or newer compiled with "--with-pythonmodule" (tested with 1.6.7)
* Python 2.7 or newer (tested with 2.7.13)
* Python <a href="https://pypi.python.org/pypi/regex">**regex**</a> module (`pip install regex`)
    * Make sure the `sys.path.append` line points to the `lib` directory where regex can be found
    * Note: Alternatively you could use standard `re` instead, but is slower and has backtrack issues
* Python <a href="https://pypi.python.org/pypi/pysubnettree">**pysubnettree**</a> module (`pip install pysubnettree`)
    * Make sure the `sys.path.append` line points to the `lib` directory where pysubnettree can be found
* Python <a href="https://pypi.python.org/pypi/expiringdict">**expiringdict**</a> module (`pip install expiringdict`)
    * Make sure the `sys.path.append` line points to the `lib` directory where expiringdict can be found
