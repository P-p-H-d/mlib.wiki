M*LIB V0.3.0:
-------------

Here are the time taken by different compiler to build 'bench-mlib.c':

  Compiler|Time
----------|-----
TCC 0.9.27| 0.4s
GCC 7.4   | 2.0s
GCC 8.3   | 2.1s
GCC 9.2   | 2.4s
CLANG 6   | 3.7s
CLANG 7   | 4.4s

Here are the results of the M\*LIB bench with different compilers:

BENCH   | GCC 7.4| GCC 8.3| GCC 9.2| CLANG 6| CLANG 7| TCC 0.9.27
--------|--------|--------|--------|--------|--------|-----------
List    | **751**|767|752|772|830|1184
Array   | **326**|332|346|616|612|4012
B+Tree  |458| 452| **445**|455|458|912
Dict    |265| 256| **253**|263|266|696
DictBig | **924**|998|989|1010|1011|1383
DictOA  | **38**| **38**|47|43|44|362
DictStr | **854**|868|871|877|888|1425
Sort    | **1679**|1686|1703|1789|1792|2612
StableS |1117| 1109| **1107**|1162|1159|2481

We can see a regression with GCC 9.
