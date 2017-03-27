Micro Benchmark (Best of 3 runs):
---------------------------------


Type|M*LIB|G++ STL|KLIB|Qt|GLIB|Size
----|-----|-------|----|--|----|----
**List**  |1828 ms | 2080 ms | 2912 ms | 1932 ms | 1616 ms | n = 10000000
**Array** | 636 ms | 1912 ms | 612 ms | 3264 ms | 3224 ms | n = 100000000
**Rbtree** | 2684 ms | 2840 ms | 596 ms | 2884 ms | 4968 ms | n = 1000000
**Dict S** | 864 ms | 1036 ms | 300 ms | 880 ms | 760 ms | n = 1000000
**Dict B** | 2440 ms | 2836 ms | 3084 ms | 2604 ms | 2084 ms | n = 1000000
**Sort** | 2900 ms | 1440 ms | 1584 ms | 1564 ms | 3288 ms | n = 10000000
**Exe Size** |14'512 | 25'088 | 23'800 | 28'912 | 12'992 | in bytes

Versions used:

* G++: 6.1
* M\*LIB (m star lib): b0b70c6e5d225ec3805ecf1359b77270db7db1ef
* KLIB: 325683f81164988acfc7a3014cf80d85efc39229
* Qt 5.3.2
* Glib: 2.42.1

Notes:

* Dict S: Dictionary with 8 bytes type.
* Dict B: Dictionary with 256 bytes type.
* RBtree bench for KLIB uses B-Tree
* Qt5 doesn't have a container whish is a set offering total ordering. As such, it was QMap which was tested instead.
* Glib uses its own memory allocator (gslice).
* Exe Size means the compiled executable size in bytes.