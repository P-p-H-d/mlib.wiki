Micro Benchmark (Best of 3 runs):
---------------------------------

Type      |  M\*LIB  | M\*LIB+  | G++ STL | KLIB    | Qt      | GLIB    |LIBDYNAMIC|Size
-----------|---------|---------|---------|---------|---------|---------|---------|----
**List**   |1840 ms  | 684 ms  | 1988 ms | 2912 ms | 1932 ms | 1616 ms | NA      | n = 10000000
**Array**  | 592 ms  | 580 ms  | 1716 ms | 612 ms  | 3264 ms | 3224 ms | 2100 ms | n = 100000000
**Rbtree** | 2700 ms | 2364 ms | 2840 ms | 596 ms  | 2884 ms | 4968 ms | NA      | n = 1000000
**Dict S** | 640 ms  | 492 ms  | 1036 ms | 300 ms  | 880 ms  | 760 ms  | 448 ms  | n = 1000000
**Dict B** | 2400 ms | 1792 ms | 2836 ms | 3084 ms | 2604 ms | 2084 ms | 1884 ms | n = 1000000
**Sort**   | 2868 ms | 2980 ms | 1440 ms | 1584 ms | 1564 ms | 3288 ms | NA      | n = 10000000
**Exe Size** |15'384 | 16'760  | 25'088  | 23'800  | 28'912  | 12'992  | 17680   | in bytes 

Versions used:

* G++: 6.1
* M\*LIB (m star lib): 7f339f1358731da493ca18dbb0a700671df69e1b
* KLIB: 325683f81164988acfc7a3014cf80d85efc39229
* Qt 5.3.2
* Glib: 2.42.1
* LIBDYNAMIC: 78e0362763af20ab6f9070c4a7dbcc4bd68ad29f

Notes:

* M\*LIB+: M\LIB with mempool option activated (replacing malloc).
* Dict S: Dictionary with 8 bytes type, whhereas Dict B: Dictionary with 256 bytes type.
* RBtree bench for KLIB uses B-Tree
* Qt5 doesn't have a container whish is a set offering total ordering. As such, it was QMap which was tested instead.
* Glib uses its own memory allocator (gslice).
* Exe Size means the compiled executable size in bytes.