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
|    optcarrot    | 56.51 ± 0.46 fps  | 28.15 ± 0.07 fps | x 2.01 |
| optcarrot --opt | 129.66 ± 1.09 fps | 95.14 ± 0.32 fps | x 1.36 |

\* With --opt option, optcarrot rewrites its own code for optimization.  
Frames per seconds are shown.  
The higher, the better.

## Execution time

|     benchmark      |     CRuby     |     ruruby     |  rate  |
| :----------------: | :-----------: | :------------: | :----: |
|   loop_times.rb    | 0.73 ± 0.00 s | 0.74 ± 0.04 s  | x 1.02 |
|    loop_for.rb     | 0.79 ± 0.01 s | 0.87 ± 0.00 s  | x 1.09 |
| loop_whileloop.rb  | 0.53 ± 0.00 s | 0.54 ± 0.00 s  | x 1.03 |
| so_concatenate.rb  | 0.52 ± 0.01 s | 0.56 ± 0.00 s  | x 1.07 |
| string_scan_str.rb | 0.63 ± 0.00 s | 0.87 ± 0.01 s  | x 1.37 |
| string_scan_re.rb  | 0.95 ± 0.01 s | 0.86 ± 0.01 s  | x 0.91 |
|  so_mandelbrot.rb  | 1.16 ± 0.01 s | 1.44 ± 0.00 s  | x 1.24 |
| app_mandelbrot.rb  | 0.83 ± 0.00 s | 1.06 ± 0.00 s  | x 1.27 |
|    app_fibo.rb     | 0.55 ± 0.01 s | 0.96 ± 0.01 s  | x 1.74 |
|   app_aobench.rb   | 5.80 ± 0.02 s | 12.24 ± 0.03 s | x 2.11 |
|    so_nbody.rb     | 0.77 ± 0.00 s | 1.21 ± 0.00 s  | x 1.58 |
|     collatz.rb     | 5.80 ± 0.01 s | 6.96 ± 0.02 s  | x 1.20 |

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
Memory consumption of ruruby is around 20%-25% as compared with CRuby. ~~but extremely high in some benchmarks (probably due to undetermined bugs)~~ fixed.

|     benchmark      | CRuby  | ruruby |  rate  |
| :----------------: | :----: | :----: | :----: |
|   loop_times.rb    | 26.8M  |  3.6M  | x 0.13 |
|    loop_for.rb     | 26.9M  |  3.6M  | x 0.13 |
| loop_whileloop.rb  | 26.8M  |  3.6M  | x 0.13 |
| so_concatenate.rb  | 79.6M  | 34.2M  | x 0.43 |
| string_scan_str.rb | 28.5M  |  6.2M  | x 0.22 |
| string_scan_re.rb  | 28.9M  |  6.0M  | x 0.21 |
|  so_mandelbrot.rb  | 27.2M  |  4.5M  | x 0.17 |
| app_mandelbrot.rb  | 27.2M  |  4.5M  | x 0.17 |
|    app_fibo.rb     | 26.8M  |  3.7M  | x 0.14 |
|   app_aobench.rb   | 27.4M  |  5.9M  | x 0.22 |
|    so_nbody.rb     | 26.8M  |  3.8M  | x 0.14 |
|     collatz.rb     | 26.8M  |  3.7M  | x 0.14 |
|     optcarrot      | 101.3M | 72.1M  | x 0.71 |
|  optcarrot --opt   | 117.9M | 94.8M  | x 0.80 |
