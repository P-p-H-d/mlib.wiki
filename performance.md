Micro Benchmark ([Best of](https://en.wikipedia.org/wiki/Best_of) 3 runs):
---------------------------------

Benchmark code is available in bench directory.

## Intel Core 2 Duo T6500 @2.1GHz

Type     |   List  |  Array  |   Tree  |  Dict S | Dict B  | Sort
---------|---------|---------|---------|---------|---------|-----
M\*LIB   | 1840 ms | 592 ms  | 2700 ms |  **148 ms** | 2400 ms | 2868 ms
M\*LIB+  |  **684 ms** | **580 ms**  | 2364 ms |  152 ms | **1792 ms** | 2980 ms
G++ STL  | 1988 ms | 1716 ms | 2840 ms | 1036 ms | 2836 ms | **1440 ms**
KLIB     | 2912 ms | 612 ms  | **596  ms** |  208 ms | 3084 ms | 1584 ms
Qt       | 1932 ms | 3264 ms | 2884 ms |  880 ms | 2604 ms | 1564 ms
GLIB     | 1616 ms | 3224 ms | 4968 ms |  760 ms | 2084 ms | 3288 ms
LIBDYNAMIC|   NA   | 2100 ms |  NA     |  380 ms | 1800 ms | NA
Size     | 1E7     | 1E8     | 1E6     | 1E6     | 1E6     | 1E7

Versions used:

* G++: 6.1
* M\*LIB (m star lib): 1919d33602f5e5b46ee270626a34964ebf20726c
* KLIB: 325683f81164988acfc7a3014cf80d85efc39229
* Qt 5.3.2
* Glib: 2.42.1
* LIBDYNAMIC: 78e0362763af20ab6f9070c4a7dbcc4bd68ad29f

## Intel Core I5 4690K @ 3.5GHz

Type     |  List  |  Array |  Tree  | Dict S | Dict B | Sort
---------|--------|--------|--------|--------|--------|-----
M\*LIB   | 528 ms | 288 ms | 852 ms |  36 ms | 728 ms | 1276 ms
M\*LIB+  |  **116 ms** | **256 ms** | 700 ms | **32 ms** | 616 ms | 1276 ms
G++ STL  | 568 ms | 680 ms | 932 ms | 396 ms | 1076 ms | **760 ms**
KLIB     | 788 ms | **256 ms** | **212 ms** |  48 ms | 648 ms | 776 ms
Qt       | 572 ms | 952 ms | 1052 ms | 324 ms | 840 ms | 812 ms
GLIB     | 620 ms | 1304 ms | 1516 ms | 260 ms | 752 ms | 1336 ms
LIBDYNAMIC|   NA  | 1080 ms |  NA   | 116 ms | 652 ms | NA
SPARSEPP |   NA   | NA     |  NA   | 184 ms | 1204 ms | NA
FLAT HMAP | NA | NA    |  NA   | 116 ms | 904 ms | NA
HOPSCOTCH MAP | NA | NA    |  NA   | 68 ms  | 744 ms | NA
DENSE HMAP| NA | NA |  NA   | 52 ms | 760 ms | NA
COLLECTIONC|  648 ms | 1452 ms | 676 ms(1)| 12ms(1) | 704ms(1) | 2748 ms 
TOMMYDS  | 572 ms | 572 ms | 1116 ms | 200 ms | **584 ms**| NA 
UTHASH   | 536 ms | 852 ms | NA    | 456 ms | 1312 ms | 1296 ms
QLIBC    | 1.37 s | 3052 ms | 1804 ms | NA | NA      | NA
Size     | 1E7    | 1E8    | 1E6   | 1E6    | 1E6     | 1E7

Versions used:

* G++: 7.1
* M\*LIB (m star lib): d3669fab53560a04eef02f524e1bbc58ad86cc0a
* KLIB: 857b492d494715fd7e08715c697dd8ac6a5b5502
* Qt 5.3.2
* Glib: 2.42.1
* LIBDYNAMIC: 78e0362763af20ab6f9070c4a7dbcc4bd68ad29f
* SPARSEPP: 42ea9cccc00d101ebf9d3ff19ccfc479263d2e61
* Flat Hash Map: 2ceada9f7fb5c6d808e33546882fc63662e10e79
* Hopscotch Map: 0f3e23e07488dfad685e747ed32a69ecdcd39f85
* CollectionsC: cc2bbb51958329daf3c0ce72bdcac51dbbe7616a
* Tommy DS: 853695fae0467d61e9fa15f3747aafdbd987328c
* UTHASH : 30eb2ea184e369febebf147594b4ded432d21a5e
* QLIBC: 03a8ce035391adf88d6d755f9a26967c16a1a567
* GOOGLE DENSE HASH MAP/SPARSE HASH MAP: 4cb924025b8c622d1a1e11f4c1e9db15410c75fb

Type     |  Queue MPMC  
---------|--------
M\*LIB   | 583 ms 
M\*LIB+  |  **95 ms** 
LIBLFDS  | 105 ms  
CONCURRENT QUEUE   | 280 ms 
BOOST LOCKFREE    | 337 s 
Size     | 1E6    

* G++: 7.1
* M\*LIB (m star lib): cfb16e06cc97965087dbd64f030e6907a289e0b8
* LIBLFDS: 7.1.1
* CONCURRENT QUEUE: b276773a1babd702b020a91ea2443985a65bab11
* BOOST: 1.55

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
* M\*LIB+: M\*LIB with mempool option activated (replacing malloc). For queue, it means use of the lock-free queue instead of the classic buffer.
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

This is ***awesome***! Despite having ***a lot*** more of codes (due to the push_back operator checking that it doesn't have to realloc the array to be able to push the data), all this code have been ***optimized out*** by the compiler!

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

The M\*lib code used by the benchmark is:

        #include <string.h>
        #include "benchmark.h"
        #include "m-dict.h"
        #include "m-mempool.h"
        
        /* NOTE: Using mempool interface is slighty faster */
        DICT_DEF2(dict_int, int, M_OPLIST_CAT( (MEMPOOL(mpool_int), MEMPOOL_LINKAGE(static)), M_DEFAULT_OPLIST), int, M_DEFAULT_OPLIST)
        DICT_DEF2(dict_str, const char *, M_OPLIST_CAT ((MEMPOOL(mpool_str), MEMPOOL_LINKAGE(static)), M_CSTR_OPLIST), int, M_DEFAULT_OPLIST)
        
        int test_int(int N, const unsigned *data)
        {
          int ret;
          mempool_list_dict_pair_int_init(mpool_int);
          M_LET(h, DICT_OPLIST(int)) {
            for (int i = 0; i < N; ++i) {
              if (dict_int_get (h, data[i]) == NULL) {
                dict_int_set_at (h, data[i], i);
              } else {
                dict_int_remove(h, data[i]);
              }
            }
            ret = (int)dict_int_size(h);
          }
          mempool_list_dict_pair_int_clear(mpool_int);  
          return ret;
        }
        int test_str(int N, char * const *data)
        {
          int ret;
          mempool_list_dict_pair_str_init(mpool_str);
          M_LET(h, DICT_OPLIST(str)) {
            for (int i = 0; i < N; ++i) {
              if (dict_str_get (h, data[i]) == NULL) {
                dict_str_set_at (h, data[i], i);
              } else {
                dict_str_remove(h, data[i]);
              }
            }
            ret = (int)dict_str_size(h);
          }
          mempool_list_dict_pair_str_clear(mpool_str);
          return ret;
        }
        int main(int argc, char *argv[])
        {
          return udb_benchmark(argc, argv, test_int, test_str);
        }

The results for N=5000000 (default value) for a Core 2 Duo are:

Library|Integer Time|String Time
-------|------------|-----------
**mlib/dict_oa**|**0.520** | 3.040
google_dense|0.660 | 2.800
khash|0.820 | 2.620
**mlib/dict**|0.870 | **2.590**
unordered_map_gcc|1.840 | 3.750
sgi_hash_map|2.160 | 3.380
glib_hash|2.580 | 3.040
google_sparse|2.580 | 6.780
uthash|2.720 | 3.730
boost_hash|2.720 | 3.670
stb_hash|2.840 | 7.990
stx_btree|3.220 | 14.590
kbtree|4.000 | 14.740
sgi_map|7.470 | 14.700
NP_rbtree|8.810 | 16.080
glib_tree|14.120 | 18.890

M\*LIB performs also ery good on this test.


Note:

* Performance of M\*LIB Open Adressing with string has to be investigated further.

String Benchmark
---------------

This benchmark is taken from [Bstring benchmark](http://bstring.sourceforge.net/features.html)

This table show the number of operations per second on a core i5 4690K :

   Operations    |   GCC STL  |  CBString  |   M\*LIB
-----------------|------------|------------|-------------
Empty Constructor|**3883237520.6**| 51046092.4 | 3879814654.4
Non-empty ctror  | 40062181.6 | 37571681.3 | **49278916.5**
Assignement      | 148490720.8|105879336.7 | **432586534.5**
Extraction       | 860737969.3|857736276.4 | **865184993.8**
Scan             | 21490547.6 | 35415236.0 | **1946679044.4**
Concatenation    | 93116390.1 | 95936980.8 | **392972178.4**
Replace          | 33301388.1 | 25434572.3 | **59704319.8**

The same table but normalized:

   Operations    |   GCC STL  |  CBString  |   M\*LIB
-----------------|------------|------------|-------------
Empty Constructor|**100.0**| 1.1 | 99.9
Non-empty ctror  | 100.0 | 93.8 | **123.0**
Assignement      | 100.0 | 71.3 | **291.3**
Extraction       | 100.0 | 99.6 | **100.0**
Scan             | 100.0 | 164.8 | **9058.3**
Concatenation    | 100.0 | 103.0 | **422.0**
Replace          | 100.0 | 76.3 | **179.3**

Notes: 

* GCC 7.1, 
* M\*LIB f0c03853f8c1c74ab3c86da66720893654bfeadf
* Better String f0ff1e808102a42cdc7204a4bb6fe231a24c4546
* This benchmark is a little bit unfair for Better String as operations on constants strings can be optimized very heavily for STL & M\*LIB.

