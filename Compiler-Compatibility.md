Any C99 compliant compiler should work. Here is the result of the test suite against different systems:

compiler | support
---------|--------
Linux gcc 4.9 | ok
Linux gcc 6.1 | ok
Linux clang 3.5 | ok
Linux clang 4.0 | ok
Window mingw gcc | ok
Windows MS CL | ko
Linux Intel ICC 17 |ok
Linux-tcc GIT|ko


NOTE 1: Variadic macros are not properly supported by Microsoft Visual C++ compiler, resulting in huge incompatibility with M\*LIB. See [here](https://docs.microsoft.com/en-us/cpp/visual-cpp-language-conformance#note_3) or [here](http://stackoverflow.com/questions/5134523/msvc-doesnt-expand-va-args-correctly#5134656)
NOTE 2: clang 3.5 shall have a working stdatomic.h.
