Here are the time taken by different compiler to preprocess the file bench-mlib.c:

Compiler|Time
--------|-----
TCC GIT | 0.434s
CLANG 3.5 | 0.547s
GCC 7.1 | 0.956s
GCC 4.9 | 0.987s
CLANG 4.0| 1.436s

And here are the results of the M\*LIB bench with different compilers:

BENCH       | GCC 4.9 | CLANG 3.5 | GCC 7.1 | CLANG 4.0 | TCC GIT20180324
------------|---------|-----------|---------|-----------|----------------
List        | **1780**    |  1816     | 1820    | 1816      | 2288
Array       | 1080    |  1092     | **544**     | 1072      | 5964
RBTree      | 2384    |  2372     | **2352**    | 2552      | 2784
Dict        | 452     |  624      | **444**     | 468       | 1084
DictB       | 2256    |  2348     | 2252    | **2212**      | 2716 
DictOA      | **156**     |  260      | 160     | 160       | 664 
DictS       | **1796**    |  1840     | 1812    | 1828      | 2444
Sort        | 2860    |  2916     | 2848    | **2744**      | 4636
Stable Sort | **1660**    |  1764     | 1728    | 1816      | 3756

I don't know what GCC7 does for the array but it seems very effective!