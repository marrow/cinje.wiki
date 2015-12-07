## Engines

| Engine            | Version | Py 2     | Py 3     | Tech.      | Pkg. SLoC    | Tmpl. SLoC  |
|-------------------|---------|:--------:|:--------:|------------|-------------:|------------:|
| bottle            | 0.12.9  |     Y    |          | 1, 2       |              |             |
| chameleon         | 2.24    |     Y    |          |            |              |             |
| cheetah           | 2.4.4   |     Y    |          |            |              |             |
| cinje             | 1.0     |     Y    |     Y    |            |              |             |
| cinje_fancy_all   | 1.0     |     Y    |     Y    |            |              |             |
| cinje_fancy_first | 1.0     |     Y    |     Y    |            |              |             |
| cinje_flush_all   | 1.0     |     Y    |     Y    |            |              |             |
| cinje_flush_first | 1.0     |     Y    |          |            |              |             |
| cinje_unsafe      | 1.0     |     Y    |          |            |              |             |
| django            | 1.8.7   |     Y    |          |            |              |             |
| jinja2            | 2.8     |     Y    |          |            |              |             |
| list_append       | N/A     |     Y    |          |            |              |             |
| list_extend       | N/A     |     Y    |          |            |              |             |
| mako              | 1.0.3   |     Y    |          |            |              |             |
| tenjin            | 1.1.1   |     Y    |          |            |              |             |
| tenjin_unsafe     | 1.1.1   |     Y    |          |            |              |             |
| tornado           | 4.3     |     Y    |          |            |              |             |
| web2py            | 2.1.1   |     Y    |          |            |              |             |
| wheezy.template   | 0.1.167 |     Y    |          |            |              |             |

1. Class-Based
2. Regular Expressions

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