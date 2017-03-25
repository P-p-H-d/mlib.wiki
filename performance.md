(Best of 3 runs)

Type|M*LIB|G++ STL|KLIB|Size
----|-----|-------|----|----
List  |1784 ms | 1960 ms | 2960 ms | n = 10000000
Array | 324 ms | 1600 ms | 368 ms | n = 100000000
Rbtree | 2720 ms | 2852 ms | 576 ms | n = 1000000
Dict S| 860 ms | 1028 ms | 228 ms | n = 1000000
Dict B| 2444 ms | 2816 ms | 3056 ms | n = 1000000

Versions used:

* G++: 6.1
* M\*LIB: b0b70c6e5d225ec3805ecf1359b77270db7db1ef
* KLIB: 325683f81164988acfc7a3014cf80d85efc39229

Notes:

* Dict S: Dictionary with 8 bytes type.
* Dict B: Dictionary with 256 bytes type.
* RBtree bench for KLIB uses B-Tree