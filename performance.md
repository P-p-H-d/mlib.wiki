Micro Benchmark ([Best of](https://en.wikipedia.org/wiki/Greatest_hits_album) 3 runs):
---------------------------------

Type      |  M\*LIB  | M\*LIB+  | G++ STL | KLIB    | Qt      | GLIB   |Size
-----------|---------|---------|---------|---------|---------|---------|----
**List**   |1840 ms  | **684 ms**  | 1988 ms | 2912 ms | 1932 ms | 1616 ms | 1E7
**Array**  | 592 ms  | **580 ms**  | 1716 ms | 612 ms  | 3264 ms | 3224 ms | 1E8
**Rbtree** | 2700 ms | 2364 ms | 2840 ms | **596 ms**  | 2884 ms | 4968 ms | 1E6
**Dict S** | 640 ms  | 492 ms  | 1036 ms | **208 ms**  | 880 ms  | 760 ms  | 1E6
**Dict S C11** | 472 ms  | 328 ms  | NA | NA  | NA  | NA  | 1E6
**Dict B** | 2400 ms | **1792 ms** | 2836 ms | 3084 ms | 2604 ms | 2084 ms | 1E6
**Sort**   | 2868 ms | 2980 ms | **1440 ms** | 1584 ms | 1564 ms | 3288 ms | 1E7

Versions used:

* G++: 6.1
* M\*LIB (m star lib): 7f339f1358731da493ca18dbb0a700671df69e1b
* KLIB: 325683f81164988acfc7a3014cf80d85efc39229
* Qt 5.3.2
* Glib: 2.42.1

Notes:

* M\*LIB+: M\*LIB with mempool option activated (replacing malloc).
* Dict S: Dictionary with 8 bytes type, whereas Dict B: Dictionary with 256 bytes type.
* Dict S C11: Compiled in C11 instead of C99 (only for M\*lib) resulting in more specialized code being used.
* RBtree bench for KLIB uses B-Tree
* Qt5 doesn't have a container whish is a set offering total ordering. As such, it was QMap which was tested instead.
* Glib uses its own memory allocator (gslice).
* Exe Size means the compiled executable size in bytes.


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
with use of M\*LIB mempool allocators:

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

           M*LIB mempool (Small):    465ms
             M*LIB mempool (Big):    353ms
     M*LIB mempool w/ free (Mix):    275ms
 
                tfw_pool (Small):    858ms
        tfw_pool w/ free (Small):    290ms
                  tfw_pool (Big):    312ms
          tfw_pool w/ free (Big):    111ms
          tfw_pool w/ free (Mix):    302ms
           tfw_pool cr. & destr.:    99ms

Performance of M\*LIB is very good!