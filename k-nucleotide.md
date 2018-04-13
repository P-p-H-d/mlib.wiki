This page is the result at the benchmark described at https://benchmarksgame-team.pages.debian.net/benchmarksgame/performance/knucleotide.html

Code source of M*LIB is available in bench/nucleotide directory of the repository.
Other code sources are available at the original benchmark page.

# Intel(R) Core(TM) i5-4690K CPU @ 3.50GHz

Target | secs | factor
-------|------|--------
C++ G++ #2|1.694s | x0.87
C M*LIB GCC  | 1.946s | x1.00
Rust #4| 2.402s | x1.23
Rust #6| 2.487s | x1.27
C GCC  | 2.598s | x1.33
C++ G++ #3 | 3.815s| x1.96
C++ G++ #1 | 5.058 s | x2.59

GCC 7.3
M*LIB b7c86ee01eda29caed26b9443ec24379c0c04b8d

Due to the low adoption rate of M*LIB, this contribution is not part of the official benchmark. See [here](https://alioth.debian.org/tracker/index.php?func=detail&aid=315927&group_id=100815&atid=413122) for details.
