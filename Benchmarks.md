Currently, performance of ruruby in speed is not satisfactory.  
Here is a preliminary report:

## Preface

Each program was run on Ubuntu 20.04.1 LTS on WSL2 on Windows10 using machine with Intel(R) Core(TM) i7-8700K CPU @ 3.70GHz.  
All data were compared with CRuby(3.0.0-preview1).

## Execution time

|     benchmark      | CRuby(3.0.0)  |     ruruby     |  rate  |
| :----------------: | :-----------: | :------------: | :----: |
|   loop_times.rb    | 0.83 ± 0.03 s | 1.09 ± 0.03 s  | x 1.31 |
|    loop_for.rb     | 0.94 ± 0.13 s | 1.43 ± 0.03 s  | x 1.53 |
| loop_whileloop.rb  | 0.39 ± 0.00 s | 0.53 ± 0.01 s  | x 1.35 |
| so_concatenate.rb  | 2.94 ± 0.44 s | 2.98 ± 0.01 s  | x 1.02 |
| string_scan_str.rb | 0.16 ± 0.00 s | 0.17 ± 0.01 s  | x 1.09 |
| string_scan_re.rb  | 0.20 ± 0.00 s | 0.18 ± 0.01 s  | x 0.86 |
|  so_mandelbrot.rb  | 1.93 ± 0.01 s | 2.38 ± 0.15 s  | x 1.23 |
| app_mandelbrot.rb  | 1.61 ± 0.28 s | 1.18 ± 0.05 s  | x 0.73 |
|    app_fibo.rb     | 0.54 ± 0.02 s | 1.13 ± 0.01 s  | x 2.07 |
|   app_aobench.rb   | 9.98 ± 0.15 s | 17.04 ± 0.14 s | x 1.71 |
|    so_nbody.rb     | 1.15 ± 0.00 s | 1.91 ± 0.04 s  | x 1.67 |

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

## Optcarrot benchmark results

Optcarrot is a NES emulator, and a semi-official benchmark program for Ruby, on <https://github.com/mame/optcarrot>.  
You can see the results of optcarrot benchmark for ruruby and other Ruby implementations [here](https://github.com/mame/optcarrot/blob/master/doc/benchmark.md).

|    benchmark    |   CRuby(3.0.0)    |      ruruby      |  rate  |
| :-------------: | :---------------: | :--------------: | :----: |
|    optcarrot    | 40.24 ± 1.49 fps  | 14.88 ± 0.22 fps | x 2.70 |
| optcarrot --opt | 124.51 ± 6.94 fps | 60.38 ± 4.28 fps | x 2.06 |

\* With --opt option, optcarrot rewrites its own code for optimization.  
Frames per seconds are shown.  
The higher, the better.

## Memory consumption

To investigate memory consumption, maximum resident set size was measured using gnu-time.
Memory consumption of ruruby is around 20%-25% as compared with CRuby, but extremely high in some benchmarks (probably due to undetermined bugs).

|     benchmark      | CRuby  | ruruby |  rate  |
| :----------------: | :----: | :----: | :----: |
|   loop_times.rb    | 22.0M  |  4.8M  | x 0.22 |
|    loop_for.rb     | 22.0M  |  4.8M  | x 0.22 |
| loop_whileloop.rb  | 22.0M  |  4.8M  | x 0.22 |
| so_concatenate.rb  | 162.6M | 239.3M | x 1.47 |
| string_scan_str.rb | 22.9M  |  6.3M  | x 0.27 |
| string_scan_re.rb  | 22.9M  |  6.3M  | x 0.28 |
|  so_mandelbrot.rb  | 22.0M  |  5.6M  | x 0.26 |
| app_mandelbrot.rb  | 22.0M  |  5.6M  | x 0.25 |
|    app_fibo.rb     | 22.0M  |  4.8M  | x 0.22 |
|   app_aobench.rb   | 22.8M  |  7.9M  | x 0.35 |
|    so_nbody.rb     | 22.0M  |  5.2M  | x 0.24 |
|     optcarrot      | 81.5M  | 64.1M  | x 0.79 |
|  optcarrot --opt   | 83.7M  | 807.9M | x 9.65 |
