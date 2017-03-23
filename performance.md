# M*LIB:

Type|Time|Size
----|----|----
List  |1840 ms | n = 10000000
Array | 1288 ms | n = 100000000
Rbtree | 2696 ms | n = 1000000
Dict| 1232 ms|n = 1000000

# G++ STL 6.1:

Type|Time|Size
----|----|----
List  |1964 ms | n = 10000000
Array | 2636 ms | n = 100000000
rbtree(set) | 2800 ms | n = 1000000
Dict| 2040 ms|n = 1000000

# CLANG++ STL 4.0:

Type|Time|Size
----|----|----
List  |2020 ms | n = 10000000
Array | 2736 ms | n = 100000000
rbtree(set) | 2908 ms | n = 1000000
Dict| 1640 ms|n = 1000000



