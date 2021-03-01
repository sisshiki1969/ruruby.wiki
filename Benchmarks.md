Currently, performance of ruruby in speed is not satisfactory.  
Here is a preliminary report:

## Preface

Each program was run on MacOS 11.1 using machine with Apple M1 (4+4 cores, 16GB RAM).  
All data were compared with CRuby3.0.0.

## Optcarrot benchmark results

Optcarrot is a NES emulator, and a semi-official benchmark program for Ruby, on <https://github.com/mame/optcarrot>.  
You can see the results of optcarrot benchmark for ruruby and other Ruby implementations [here](https://github.com/mame/optcarrot/blob/master/doc/benchmark.md).

|    benchmark    |       CRuby       |      ruruby      |  rate  |
| :-------------: | :---------------: | :--------------: | :----: |
|    optcarrot    | 56.34 ± 0.18 fps  | 26.32 ± 0.10 fps | x 2.14 |
| optcarrot --opt | 129.34 ± 1.00 fps | 96.41 ± 1.13 fps | x 1.34 |

\* With --opt option, optcarrot rewrites its own code for optimization.  
Frames per seconds are shown.  
The higher, the better.

## Execution time

|     benchmark      |     CRuby     |     ruruby     |  rate  |
| :----------------: | :-----------: | :------------: | :----: |
|   loop_times.rb    | 0.72 ± 0.01 s | 0.34 ± 0.00 s  | x 0.47 |
|    loop_for.rb     | 0.78 ± 0.01 s | 0.36 ± 0.01 s  | x 0.47 |
| loop_whileloop.rb  | 0.52 ± 0.00 s | 0.42 ± 0.00 s  | x 0.81 |
| so_concatenate.rb  | 0.52 ± 0.00 s | 0.48 ± 0.01 s  | x 0.94 |
| string_scan_str.rb | 0.63 ± 0.00 s | 0.79 ± 0.00 s  | x 1.25 |
| string_scan_re.rb  | 0.95 ± 0.00 s | 0.79 ± 0.01 s  | x 0.83 |
|  so_mandelbrot.rb  | 1.17 ± 0.04 s | 1.30 ± 0.01 s  | x 1.11 |
| app_mandelbrot.rb  | 0.84 ± 0.00 s | 0.81 ± 0.00 s  | x 0.97 |
|    app_fibo.rb     | 0.54 ± 0.00 s | 0.94 ± 0.00 s  | x 1.73 |
|   app_aobench.rb   | 5.84 ± 0.00 s | 13.93 ± 0.05 s | x 2.39 |
|    so_nbody.rb     | 0.77 ± 0.00 s | 1.28 ± 0.00 s  | x 1.67 |
|     collatz.rb     | 5.81 ± 0.01 s | 5.86 ± 0.01 s  | x 1.01 |

<br>
Mean and SD of execution time (executed 8 times) in seconds are shown.

The lower, the better.  
These programs are available on <https://github.com/ruby/ruby/blob/master/benchmark>.

The characteristics of the benchmark programs are described below.

##### loop_times.rb

Simply execute a `times` method with block repeatedly.

##### loop_for.rb

Simply execute a for-loop repeatedly.

##### loop_whileloop.rb

Simply execute a while-loop repeatedly.

##### so_concatenate.rb

Join small strings repeatedly.

##### so_mandelbrot.rb

A lot of arythmetic calculations with local variables in for-loop, producing almost no objects.

##### app_mandelbrot.rb

Produce and consume a lot of objects, and execute numerous method calls.

##### app_fibo.rb

A huge number of recursive method calls.

##### app_aobench.rb

Produce and consume a lot of objects, executing a huge number of floating point calculations and method calls.

## Memory consumption

To investigate memory consumption, maximum resident set size was measured using gnu-time.
Memory consumption of ruruby is around 20%-25% as compared with CRuby, but extremely high in some benchmarks (probably due to undetermined bugs).

|     benchmark      | CRuby  | ruruby |  rate  |
| :----------------: | :----: | :----: | :----: |
|   loop_times.rb    | 26.5M  |  3.1M  | x 0.12 |
|    loop_for.rb     | 26.5M  |  3.1M  | x 0.12 |
| loop_whileloop.rb  | 26.5M  |  3.1M  | x 0.12 |
| so_concatenate.rb  | 82.2M  | 33.4M  | x 0.41 |
| string_scan_str.rb | 28.0M  |  5.3M  | x 0.19 |
| string_scan_re.rb  | 28.2M  |  5.2M  | x 0.19 |
|  so_mandelbrot.rb  | 27.0M  |  4.0M  | x 0.15 |
| app_mandelbrot.rb  | 26.9M  |  4.0M  | x 0.15 |
|    app_fibo.rb     | 26.6M  |  3.2M  | x 0.12 |
|   app_aobench.rb   | 27.1M  |  9.1M  | x 0.34 |
|    so_nbody.rb     | 26.5M  |  3.3M  | x 0.13 |
|     collatz.rb     | 26.5M  |  3.2M  | x 0.12 |
|     optcarrot      | 101.1M | 68.7M  | x 0.68 |
|  optcarrot --opt   | 114.9M | 999.1M | x 8.70 |
