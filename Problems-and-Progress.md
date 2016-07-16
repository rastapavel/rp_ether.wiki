This is a running blog of what works and what doesn't

### 16 July 2016
*Progress*: This is no real solution, but if I run PyCharm instead of Spyder as my IDE, the calls to `utils` work just fine.

### 14 July 2016
*Problem*: The standard tests (e.g. https://github.com/mc2-umd/ethereumlab/blob/master/Examples/mutual_credit_system.py) cause python to freeze at the call to `utils.privtoaddr(tester.k0)` and `utils.sha3('cow')`, for example. The same works, however, if I run python (2.7.11+) from terminal.

