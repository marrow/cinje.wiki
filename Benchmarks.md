## Engines

| Engine          | Version |  Python | Technology | Package SLoC | Engine SLoC |
|-----------------|---------|:-------:|------------|-------------:|------------:|
| bottle          | 0.12.9  |    2    | 1, 2       |       2, 736 |       2,736 |
| chameleon       | 2.24    |   2, 3  | 1, 2, 3    |       17,604 |      17,604 |
| cheetah         | 2.4.4   |   C, 2  | 1, 2, 3    |        9,403 |       9,403 |
| cinje           | 1.0     |   2, 3  | 4          |          965 |         965 |
| django          | 1.8.7   |   2, 3  | 1, 2, 3    |       73,757 |       3,656 |
| jinja2          | 2.8     |   2, 3  | 1, 2, 3    |        6,438 |       6,438 |
| mako            | 1.0.3   |   2, 3  | 1, 2, 3    |        5,026 |       5,026 |
| tenjin          | 1.1.1   |   2, 3  | 1, 2       |        1,374 |       1,374 |
| tornado         | 4.3     | C, 2, 3 | 1          |       22,839 |         542 |
| web2py          | 2.1.1   |    2    | 1, 2, 3    |       54,866 |         413 |
| wheezy.template | 0.1.167 |   2, 3  | 1, 2, 3    |        1,039 |       1,039 |

1. Class-Based Usage
2. Regular Expressions
3. Complete Parser/Compiler/AST

## Big Table

The big table test emits a 1000 row by 10 column table generated from a concrete list of dictionaries.  Results are broken down by runtime environment; not all engines are available under every version of Python.  Benchmarks are run with `MarkupSafe` optimizations in place, as this would represent a typical production deployment environment.

Variants marked as `unsafe` have escaping unceremoniously disabled.  Variants marked as `all` and `first` represent streaming results instead of monolithic buffered results.  Variants marked `first` only count the time to first iteration or "responsiveness", whereas `all` represents total iteration.

### Python 2.7

| Python 2.7 Engine | msec/gen |   gen/sec | total calls | unique calls |
|-------------------|---------:|----------:|------------:|-------------:|
| bottle            |    33.36 |     29.97 |     163,016 |           23 |
| chameleon         |    31.12 |     32.13 |     161,031 |           24 |
| cheetah           |    71.98 |     13.89 |     225,019 |           22 |
| cinje             |    24.17 |     41.38 |      84,010 |           15 |
| cinje_fancy_all   |    25.14 |     39.77 |      88,038 |           24 |
| cinje_fancy_first |     0.03 | 36,805.05 |          92 |           16 |
| cinje_flush_all   |    24.70 |     40.49 |      84,030 |           15 |
| cinje_flush_first |     0.03 | 38,775.11 |          92 |           16 |
| cinje_unsafe      |     5.87 |    170.38 |      14,010 |           11 |
| jinja2            |    19.72 |     50.71 |      60,018 |           26 |
| list_append       |    11.37 |     87.95 |      93,007 |           10 |
| list_extend       |    10.81 |     92.54 |      53,007 |           10 |
| mako              |    18.81 |     53.17 |      93,035 |           36 |
| tenjin            |    20.30 |     49.27 |     123,010 |           15 |
| tenjin_unsafe     |     6.57 |    152.11 |      13,010 |           11 |
| tornado           |    34.28 |     29.17 |     233,021 |           23 |
| web2py            |    72.87 |     13.72 |     295,015 |           20 |
| wheezy.template   |    12.63 |     79.17 |      93,009 |           12 |