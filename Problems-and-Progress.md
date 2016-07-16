This is a running blog of what works and what doesn't

### 16 July 2016
*Progress*: This is no real solution, but if I run PyCharm instead of Spyder, the problem disappears.

### 14 July 2016
[*Problem*:][1] The standard tests (e.g. https://github.com/mc2-umd/ethereumlab/blob/master/Examples/mutual_credit_system.py) cause python to freeze at the call to `utils.privtoaddr(tester.k0)` and `u.sha3('cow')`, for example. The same works, however, if I run python (2.7.11+) from terminal.

