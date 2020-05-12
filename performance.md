Micro Benchmark :
-----------------

Benchmark code is available in bench directory.

For the following results, the best within 5% has been selected:
more than 10 tries of the bench have been launch, then
the selected value is the minimum bound of the longest segments
of all values within 5%.
It is then compared to the average value, and the value is only
kept if the best within value is lower or equal to the average,
and if the average is not greater than 5% than this value.
This produces quite reproducible results.


Type    |List|  Array   |Tree|  Dict S  |Dict B|        Sort
----------|----|----------|----|----------|------|------------
M*LIB     | 572 ms | 316 ms | **296 ms** | **32 ms** | 704 ms | 888 ms
M*LIB+    | **148 ms** | 320 ms | 300 ms | 36 ms | **532 ms** | 884 ms
STL    | 616 ms | 772 ms | 1228 ms | 424 ms | 1028 ms | **740 ms**
QT    | 596 ms | 1172 ms | 1300 ms | 456 ms | 840 ms | 816 ms
GLIB    | 592 ms | 1356 ms | 2056 ms | 424 ms | 728 ms | 1300 ms
KLIB    | 812 ms | **308 ms** | 436 ms | 56 ms | 756 ms | 784 ms
CollectionC| 720 ms | 1624 ms | 1284 ms | 452 ms | 1200 ms | 2696 ms
LIBDYNAMIC | NA | 1092 ms | NA | 120 ms | 676 ms | NA
TOMMY DS| 624 ms | 752 ms | 1380 ms | 184 ms | 584 ms | NA
UTHASH| 564 ms | 328 ms | NA | 420 ms | 1276 ms | 1276 ms
QLIBC TO | 1476 ms | 3196 ms | 1872 ms | NA | NA | NA
LIBSRT| NA | 2192 ms | NA | NA | NA | 1252 ms
DENSE HMAP | NA | NA | NA | 48 ms | 804 ms | NA
FLAT HMAP| NA | NA | NA | 92 ms | 808 ms | NA
EMILIB | NA | NA | NA | 44 ms | 644 ms | NA
HOPSCOTCHMAP | NA | NA | NA | 80 ms | 844 ms | NA
RIGTORP HMAP | NA | NA | NA | 40 ms | 960 ms | NA

The used versions are:

COMPONENT      | VERSION
---------------|-----------------------------------------
CPU            | Intel(R) Core(TM) i5-4690K CPU @ 3.50GHz
GCC            | 10.1
M\*LIB         | da0ab5ea987a7ae8753c292a7da3ee44bb96140e
Qt             | 5.7.1
GLIB           | 2.50.3
KLIB           | 928581a78413bed4efa956731b35b18a638f20f3
CollectionsC   | 775447bfa379417382b2db8454f19039f4d3deb4
ConcurrentQueue| 38e6a6f0185a98c3aaf2a95aa109ba041221d527
Emilib         | 0d90f4c0cd44813f6898b417bf3f4ef574a5b136
Flast HMAP     | 2c4687431f978f02a3780e24b8b701d22aa32d9c
Rigtorp HMAP   | 2f91f0cf97e9a5b6881a8cdf37bf5fbd470b3ee6
Hopscotch HMAP | 59e03db96365fa22de26729a412d632e0b06df3b
LibCollections | c259a9a781fa03a4a02b6b7d5118fd202574c347
LibDynamic     | d680409177b23ee649c0521c4a1ef647478c1f2f
LibSRT         | e3c8a7091f42dbb3a055252bee6bccb171a6eddc
LibLFDS        | 7.1.1
QLIBC          | 25d5f5ce44ec4c863edbeaecdcb4d3c05dcf3aa7
RapidString    | 2a3ef51e29f37c6dbc62b46c8d39f058689d40c9
SDS            | fb463145c9c245636feb28b5aac0fc897e16f67e
Dense HMAP     | f93c0c69e959c1c77611d0ba8d107aa971338811
SparsePP       | 5dc50f795b9783ce5778c03b6cad5d1c7d0d29ea
Tommy DS       | 8a99599168ef7e56276ed3dbdeee40a27b039da7
UTHASH         | 28334219b5327937cb05a593dc2d6ba622ce5bcb



Old results:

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

_Notes:_

* Tree means "Totally Sorted Tree": Red-Black Tree, B-Tree or equivalent.
* Dict S: Dictionary with 8 bytes type, whereas Dict B: Dictionary with 256 bytes type .
* M\*LIB+: M\*LIB with mempool option activated (replacing malloc).
* LB: Lock Based LF: Lock Free.
* M\*LIB's Dict S used [Open Addressing](https://en.wikipedia.org/wiki/Open_addressing) and M\*LIB's Dict B used [separate chaining](https://en.wikipedia.org/wiki/Hash_table#Separate_chaining). 
* Qt5 doesn't have a container which is a set offering total ordering. As such, it was QMap which was tested instead.
* Glib uses its own memory allocator (gslice).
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
