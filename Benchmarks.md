Currently, performance of ruruby in speed is not satisfactory.  
Here is a preliminary report:

## Execution time

(Run on Ubuntu 20.04.1 LTS on WSL2 on Windows10 with Intel(R) Core(TM) i7-8700K CPU @ 3.70GHz.)

|     benchmark      |  CRuby(3.0.0)  |     ruruby     |  rate  |
| :----------------: | :------------: | :------------: | :----: |
|   loop_times.rb    | 0.78 ± 0.01 s  | 1.18 ± 0.03 s  | x 1.52 |
|    loop_for.rb     | 0.85 ± 0.03 s  | 1.54 ± 0.02 s  | x 1.80 |
| loop_whileloop.rb  | 0.38 ± 0.01 s  | 0.64 ± 0.01 s  | x 1.65 |
| so_concatenate.rb  | 2.60 ± 0.07 s  | 3.12 ± 0.07 s  | x 1.20 |
| string_scan_str.rb | 0.14 ± 0.00 s  | 0.29 ± 0.01 s  | x 2.04 |
| string_scan_re.rb  | 0.18 ± 0.00 s  | 0.29 ± 0.00 s  | x 1.60 |
|  so_mandelbrot.rb  | 1.92 ± 0.01 s  | 2.78 ± 0.18 s  | x 1.45 |
| app_mandelbrot.rb  | 1.30 ± 0.01 s  | 1.25 ± 0.02 s  | x 0.96 |
|    app_fibo.rb     | 0.53 ± 0.01 s  | 1.26 ± 0.03 s  | x 2.39 |
|   app_aobench.rb   | 10.01 ± 0.10 s | 17.68 ± 0.34 s | x 1.77 |
|    so_nbody.rb     | 1.08 ± 0.03 s  | 2.22 ± 0.03 s  | x 2.05 |

Mean and SD of execution time (executed 8 times) in seconds are shown.  
The lower, the better.  
These programs are available on <https://github.com/ruby/ruby/blob/master/benchmark/>  
The characteristics of the benchmark program are described below.

#### so_mandelbrot.rb

A lot of arythmetic calculations with local variables in for-loop, producing almost no objects.

#### app_mandelbrot.rb

Produce and consume a lot of objects, and execute numerous method calls.

#### app_fibo.rb

A huge number of recursive method calls.

#### app_aobench.rb

Produce and consume a lot of objects, executing a huge number of calculations and  method calls.

## Optcarrot benchmark results

Optcarrot is a NES emulator, and a semi-official benchmark program for Ruby, on <https://github.com/mame/optcarrot>.  
You can see the results of optcarrot benchmark for ruruby and other Ruby implementations [here](https://github.com/mame/optcarrot/blob/master/doc/benchmark.md).

|    benchmark    |    CRuby(3.0.0)   |      ruruby      |  rate  |
| :-------------: | :---------------: | :--------------: | :----: |
|    optcarrot    | 39.69 ± 2.04 fps  | 14.82 ± 0.27 fps | x 2.68 |
| optcarrot --opt | 129.00 ± 1.02 fps | 57.79 ± 2.88 fps | x 2.23 |

\* With --opt option, optcarrot rewrites its own code for optimization in speed.  
Frames per seconds are shown.  
The higher, the better.

## Memory consumption

To investigate memory consumption, maximum resident set size was measured using gnu-time.
Memory consumption of ruruby is around 20%-25% as compared with CRuby, but extremely high in some benchmarks (probably due to undetermined bugs).

|     benchmark      | CRuby  | ruruby |  rate  |
| :----------------: | :----: | :----: | :----: |
|   loop_times.rb    | 22.0M  | 22.0M  | x 1.00 |
|    loop_for.rb     | 22.0M  | 22.0M  | x 1.00 |
| loop_whileloop.rb  | 22.1M  | 22.1M  | x 1.00 |
| so_concatenate.rb  | 139.5M | 239.3M | x 1.72 |
| string_scan_str.rb | 23.0M  | 22.1M  | x 0.96 |
| string_scan_re.rb  | 23.0M  | 22.0M  | x 0.96 |
|  so_mandelbrot.rb  | 22.4M  | 22.1M  | x 0.98 |
| app_mandelbrot.rb  | 22.4M  | 22.1M  | x 0.98 |
|    app_fibo.rb     | 22.1M  | 22.0M  | x 1.00 |
|   app_aobench.rb   | 22.9M  | 22.1M  | x 0.97 |
|    so_nbody.rb     | 22.1M  | 22.0M  | x 1.00 |
|     optcarrot      | 81.2M  | 64.1M  | x 0.79 |
|  optcarrot --opt   | 93.6M  | 808.0M | x 8.63 |

