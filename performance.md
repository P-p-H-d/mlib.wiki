(Best of 3 runs)

# M*LIB:

Type|Time|Size
----|----|----
List  |1784 ms | n = 10000000
Array | 324 ms | n = 100000000
Rbtree | 2720 ms | n = 1000000
Dict| 860 ms|n = 1000000

# G++ STL 6.1:

Type|Time|Size
----|----|----
List  |1960 ms | n = 10000000
Array | 1600 ms | n = 100000000
rbtree(set) | 2888 ms | n = 1000000
Dict| 1052 ms|n = 1000000

# CLANG++ STL 4.0:

Type|Time|Size
----|----|----
List  |2020 ms | n = 10000000
Array | 1432 ms | n = 100000000
rbtree(set) | 2908 ms | n = 1000000
Dict| 1040 ms|n = 1000000

# KLIB:

Type|Time|Size
----|----|----
List  |3000 ms | n = 10000000
Array | 400 ms | n = 100000000
Btree | 576 ms | n = 1000000
Dict| 228 ms|n = 1000000
