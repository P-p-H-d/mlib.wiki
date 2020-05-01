Micro Benchmark ([Best of](https://en.wikipedia.org/wiki/Best_of) 3 runs):
---------------------------------

Benchmark code is available in bench directory.

## Intel Core 2 Duo T6500 @2.1GHz

Type     |   List  |  Array  |   Tree  |  Dict S | Dict B  | Sort
---------|---------|---------|---------|---------|---------|-----
M\*LIB   | 1780 ms | 560 ms  | **812 ms** |  **156 ms** | 2272 ms | 2984 ms
M\*LIB+  |  **680 ms** | **588 ms**  | **812 ms** |  **156 ms** | **1720 ms** | 2992 ms
G++ STL  | 1988 ms | 1716 ms | 2840 ms | 1036 ms | 2836 ms | **1440 ms**
KLIB     | 2900 ms | **588 ms**  | 1240  ms |  208 ms | 3032 ms | 1524 ms
Qt       | 1932 ms | 3264 ms | 2884 ms |  880 ms | 2604 ms | 1564 ms
GLIB     | 1616 ms | 3224 ms | 4968 ms |  760 ms | 2084 ms | 3288 ms
LIBDYNAMIC|   NA   | 2100 ms |  NA     |  380 ms | 1800 ms | NA
Size     | 1E7     | 1E8     | 1E6     | 1E6     | 1E6     | 1E7

Versions used:

* G++: 7.1
* M\*LIB (m star lib): d7ece50ed0a42b73d725b7b450282afa12b511ad
* KLIB: 56eb0a09a4be92471e62d3bb945e444ebd167615
* Qt 5.3.2
* Glib: 2.42.1
* LIBDYNAMIC: 78e0362763af20ab6f9070c4a7dbcc4bd68ad29f

## Intel Core I5 4690K @ 3.5GHz

Type     |  List  |  Array |  Tree  | Dict S | Dict B | Sort
---------|--------|--------|--------|--------|--------|-----
M\*LIB   | 552 ms | **256 ms** | 300 ms |  **32 ms** | 688 ms | 1284 ms
M\*LIB+  |  **136 ms** | **256 ms** | **288 ms** | **32 ms** | **488 ms** | 1276 ms
G++ STL  | 568 ms | 680 ms | 932 ms | 396 ms | 1076 ms | **760 ms**
KLIB     | 796 ms | 260 ms | 432 ms |  52 ms | 644 ms | 772 ms
Qt       | 572 ms | 952 ms | 1052 ms | 324 ms | 840 ms | 812 ms
GLIB     | 620 ms | 1304 ms | 1516 ms | 260 ms | 752 ms | 1336 ms
LIBDYNAMIC|   NA  | 1080 ms |  NA   | 116 ms | 652 ms | NA
SPARSEPP |   NA   | NA     |  NA   | 184 ms | 1204 ms | NA
FLAT HMAP | NA | NA    |  NA   | 116 ms | 904 ms | NA
HOPSCOTCH MAP | NA | NA    |  NA   | 68 ms  | 744 ms | NA
DENSE HMAP| NA | NA |  NA   | 52 ms | 760 ms | NA
COLLECTIONC|  756 ms | 1596 ms |1548 ms | 360 ms | 1088 ms | 3204 ms
TOMMYDS  | 572 ms | 572 ms | 1116 ms | 200 ms | 584 ms| NA 
UTHASH   | 536 ms | 852 ms | NA    | 456 ms | 1312 ms | 1296 ms
QLIBC    | 1.37 s | 3052 ms | 1804 ms | NA | NA      | NA
Size     | 1E7    | 1E8    | 1E6   | 1E6    | 1E6     | 1E7

Versions used:

* G++: 7.1
* M\*LIB (m star lib): d7ece50ed0a42b73d725b7b450282afa12b511ad
* KLIB: 56eb0a09a4be92471e62d3bb945e444ebd167615
* Qt 5.3.2
* Glib: 2.42.1
* LIBDYNAMIC: 78e0362763af20ab6f9070c4a7dbcc4bd68ad29f
* SPARSEPP: 42ea9cccc00d101ebf9d3ff19ccfc479263d2e61
* Flat Hash Map: 2ceada9f7fb5c6d808e33546882fc63662e10e79
* Hopscotch Map: 0f3e23e07488dfad685e747ed32a69ecdcd39f85
* CollectionsC: c51e17802ed4510a7cc6bf1918a61e36b57e3d51
* Tommy DS: 853695fae0467d61e9fa15f3747aafdbd987328c
* UTHASH : 30eb2ea184e369febebf147594b4ded432d21a5e
* QLIBC: 03a8ce035391adf88d6d755f9a26967c16a1a567
* GOOGLE DENSE HASH MAP/SPARSE HASH MAP: 4cb924025b8c622d1a1e11f4c1e9db15410c75fb

Type     |  Queue MPMC  
---------|--------
M\*LIB LB   | 384 ms 
M\*LIB LF  |  **92 ms** 
LIBLFDS  | 105 ms  
CONCURRENT QUEUE   | 280 ms 
BOOST LOCKFREE    | 348 s 
Size     | 1E6    

* G++: 7.3
* M\*LIB (m star lib): d7ece50ed0a42b73d725b7b450282afa12b511ad
* LIBLFDS: 7.1.1
* CONCURRENT QUEUE: b23e0eac9b7a611bb8142db82789f307f2f0ad1c33
* BOOST: 1.62

## Intel Core i5 4590 @3.3GHz

Type     |   List  |  Array  |   Tree  |  Dict S | Dict B  | Sort
---------|---------|---------|---------|---------|---------|-----
M\*LIB   | 2433 ms | 421 ms  | 1279 ms |  **93 ms** | 1154 ms | 1544 ms
M\*LIB+  |  **249 ms** | **390 ms**  | 904 ms |  ***93 ms*** | **889 ms** | 1591 ms
VC++ STL  | 1331 ms | 1789 ms | 1306 ms | 396 ms | 1426 ms | **1044 ms**
Size     | 1E7     | 1E8     | 1E6     | 1E6     | 1E6     | 1E7

Versions used:

* G++: 6.1
* M\*LIB (m star lib): b49e286ae2142946b5cc4260609a01b1c42f890c
* VC++ 19.00.24210

_Notes:_

* Tree means "Totally Sorted Tree": Red-Black Tree, B-Tree or equivalent.
* Dict S: Dictionary with 8 bytes type, whereas Dict B: Dictionary with 256 bytes type .
* M\*LIB+: M\*LIB with mempool option activated (replacing malloc).
* LB: Lock Based LF: Lock Free.
* M\*LIB's Dict S used [Open Addressing](https://en.wikipedia.org/wiki/Open_addressing) and M\*LIB's Dict B used [separate chaining](https://en.wikipedia.org/wiki/Hash_table#Separate_chaining). 
* Qt5 doesn't have a container which is a set offering total ordering. As such, it was QMap which was tested instead.
* Glib uses its own memory allocator (gslice).
* (1) Bench program doesn't return the expected result. Need to be investigated (Results are likely wrong).
* Tommy DS doesn't have a insert_or_replace function, as such, it is insert alone which is benched (two equal keys can both be appended in the dictionary).
* QLibC hash functions support only const char pointer as keys.

Code generation analysis:
---------------------------------

Let's compare two equivalent code. One with M\*Lib, the other one with standard classic array.
The code is inspired by [this question](http://stackoverflow.com/questions/3664272/is-stdvector-so-much-slower-than-plain-arrays/3664349#3664349).

The classic C version:

      const int dimension = 999;
      struct Pixel * pixels = malloc(sizeof(struct Pixel) * dimension * dimension);
      for(int i = 0 ; i < dimension * dimension; ++i)
        {
          pixels[i].r = 255;
          pixels[i].g = 0;
          pixels[i].b = 0;
        }
      free(pixels);

The equivalent M\*lib version:

      const int dimension = 999;
      array_pixel_t pixels;
      array_pixel_init(pixels);
      array_pixel_reserve(pixels, dimension * dimension);
      for(int i = 0; i < dimension * dimension; ++i)
        {
          const struct Pixel p = { 255, 0, 0};
          array_pixel_push_back (pixels, p);
        }
      array_pixel_clear(pixels);

Let's compare the timings (gcc -O2 -march=native)

Code|Time
----|----
classic C|1972ms
M\*Lib|1972ms

Both timings are ***identical***! However M\*Lib performs much more work with the data (the push\_back operator may realloc the data if needed). How is it possible?

Let's deep into the generated code. For the classic version:

	movl	$2994003, %edi
	call	malloc
	leaq	2994003(%rax), %rcx
	movq	%rax, %rdx
	.L18:
	movb	$-1, (%rdx)
	addq	$3, %rdx
	movb	$0, -2(%rdx)
	movb	$0, -1(%rdx)
	cmpq	%rcx, %rdx
	jne	.L18
	movq	%rax, %rdi
	call	free

This is a fair and simple translation of the C code: the inner loop is simple and efficient. Now let's look for the M\_*lib version:

	xorl	%edi, %edi
	movl	$2994003, %esi
	call	realloc
	testq	%rax, %rax
	je	.L2
	xorl	%ecx, %ecx
	.L3:
	leaq	(%rcx,%rcx,2), %rdx
	addq	$1, %rcx
	addq	%rax, %rdx
	je	.L4
	movb	$-1, (%rdx)
	movb	$0, 1(%rdx)
	movb	$0, 2(%rdx)
	.L4:
	cmpq	$998001, %rcx
	jne	.L3
	movq	%rax, %rdi
	call	free

Despite having ***a lot*** more of codes (due to the push_back operator checking that it doesn't have to realloc the array to be able to push the data), all this code have been ***optimized out*** by the compiler!

The inner loop have been translated into a simple and efficient version. Not as simple as the pure array version, but simple enough to be at a point where CPU can execute both versions at similar speeds for x86-64 CPU!

There is only one instruction I found suspicious: the je .L4 (I don't know what it is for. It seems like a nop operation in this context as %rdx can't be null).

Mempool benchmark
-------------------

Benchmark from http://natsys-lab.blogspot.fr/2015/09/fast-memory-pool-allocators-boost-nginx.html
with use of M\*LIB mempool allocators on a core 2 duo:

               small object size:    24
                 big object size:    240
                huge object size:    8305

              mallocfree (Small):    1763ms
      mallocfree w/ free (Small):    1149ms
                mallocfree (Big):    858ms
        mallocfree w/ free (Big):    541ms

             GLib slices (Small):    2228ms
     GLib slices w/ free (Small):    1345ms
               GLib slices (Big):    725ms
       GLib slices w/ free (Big):    381ms
 
             boost::pool (Small):    965ms
     boost::pool w/ free (Small):    562ms
               boost::pool (Big):    526ms
       boost::pool w/ free (Big):    470ms
        boost::pool cr. & destr.:    264ms

                ngx_pool (Small):    806ms
                  ngx_pool (Big):    445ms
          ngx_pool w/ free (Mix):    2767ms
           ngx_pool cr. & destr.:    216ms

                tfw_pool (Small):    858ms
        tfw_pool w/ free (Small):    290ms
                  tfw_pool (Big):    312ms
          tfw_pool w/ free (Big):    111ms
          tfw_pool w/ free (Mix):    302ms
           tfw_pool cr. & destr.:    99ms

           M*LIB mempool (Small):    465ms
             M*LIB mempool (Big):    353ms
     M*LIB mempool w/ free (Mix):    275ms
 
M\*LIB performs very good on this test.

UDP Benchmark
---------------

UDP Benchmark is an integer / string benchmark for associated arrays (hash tables, Red/Black Tree, etc.)
developed by the author of KLIB.
It can be found [here](https://github.com/attractivechaos/benchmarks/tree/master/udb).
More information about the benchmark is available [here](https://attractivechaos.wordpress.com/2008/08/28/comparison-of-hash-table-libraries/).

The results for N=5000000 (default value) for a Core 2 Duo are:

Library|Integer Time|String Time
-------|------------|-----------
stx_btree|3.160 | 13.620
mlib-oa|**0.550** | **2.500**
google_dense|0.610 | 2.690
stb_hash|2.680 | 7.500
glib_tree|13.940 | 18.790
khash|0.800 | 2.580
mlib|0.850 | 2.560
uthash|2.710 | 3.670
boost_hash|2.690 | 3.640
sgi_map|7.420 | 14.230
sgi_hash_map|1.930 | 3.340
unordered_map_gcc|1.710 | 3.470
NP_rbtree|7.800 | 14.430
glib_hash|2.540 | 2.970
google_sparse|2.540 | 6.500
kbtree|3.880 | 14.660

String Benchmark
---------------

This benchmark is taken from [Bstring benchmark](http://bstring.sourceforge.net/features.html)

This table show the number of operations per second on a core i5 4690K normalized with the STL:

   Operations    |   GCC STL  |  CBString  |   LIBSRT    | M\*LIB | SDS  | RAPIDSTRING | GLIB
-----------------|------------|------------|-------------|--------|------|-------------|-----
empty constructor|100|13|9|**174**|10|**174**|5
non-empty constructor|100|91|44|**108**|77|104|39
small non-empty constructor|100|27|13|450|22|**451**|11
char * assignment|100|76|41|**303**|58|216|47
char extraction|**100**|81|30|81|93|81|93
scan|100|166|226|399|**428**|NA|**428**
concatenation|100|93|16|**273**|43|165|48
replace|100|68|NA|**162**|6|22|NA

And the master benchmark which consists in creating 2000000 strings based on random integers, concatenating them into a single string and replacing 2 sub-strings in it:

   Library    |   Time 
--------------|------------
M\*LIB        | **0.368s**
STL           | 0.452s
BSTRLIB       | 0.628s
SDS           | 9.77s
RAPIDSTRING   | 10.276s

Notes: 

* GCC 7.3, 
* M\*LIB b00d6a96554fc13c118c69c7a657f46367801caf
* Better String f0ff1e808102a42cdc7204a4bb6fe231a24c4546
* LIBSRT d4840d7e0b4653baa95beff5c8ddd1b67a919d04
* SDS 0bb446eb4035b329774e77cf1c2668e3448078c8
* RAPIDSTRING 2a3ef51e29f37c6dbc62b46c8d39f058689d40c9
* The operations-benchmark may be unfair for non-inline libraries (like Better String µ/ LIBSRT / SDS) as operations on constants strings can be optimized very heavily with inline implementation (like STL & M\*LIB).
* Master benchmark counter-performance of SDS & RAPIDSTRING is due to their replace function performance.
