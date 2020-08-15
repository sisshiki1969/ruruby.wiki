Currently, performance of ruruby in speed is not satisfactory.  
Here is a preliminary report:

## Execution time

(Run on WSL2 on Windows10 with Intel(R) Core(TM) i7-8700K CPU @ 3.70GHz.)

|     benchmark     | CRuby(2.8.0)   |     ruruby     |  rate  |
| :---------------: | :------------: | :------------: | :----: |
| so_mandelbrot.rb  | 2.00 ± 0.04 s  | 1.94 ± 0.02 s  | x 0.97 |
| app_mandelbrot.rb | 1.17 ± 0.01 s  | 1.02 ± 0.03 s  | x 0.87 |
|    app_fibo.rb    | 0.52 ± 0.01 s  | 1.65 ± 0.01 s  | x 3.15 |
|  app_aobench.rb   | 10.57 ± 0.06 s | 20.21 ± 0.09 s | x 1.91 |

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

|    benchmark    |   CRuby(2.8.0)    |      ruruby      |  rate  |
| :-------------: | :---------------: | :--------------: | :----: |
|    optcarrot    | 43.57 ± 0.51 fps  | 13.72 ± 0.11 fps | x 3.18 |
| optcarrot --opt | 133.39 ± 2.37 fps | 58.28 ± 3.43 fps | x 2.29 |

\* With --opt option, optcarrot rewrites its own code for optimization in speed.  
Frames per seconds are shown.  
The higher, the better.

## Memory consumption

To investigate memory consumption, maximum resident set size was measured using gnu-time.
Memory consumption of ruruby is around 40%-50% as compared with CRuby, but extremely high in some benchmarks (probably due to undetermined bugs).

|     benchmark     | CRuby | ruruby  |  rate   |
| :---------------: | :---: | :-----: | :-----: |
| so_mandelbrot.rb  | 22.2M |  5.8M   | x 0.26  |
| app_mandelbrot.rb | 22.3M |  5.5M   | x 0.25  |
|    app_fibo.rb    | 21.9M |  4.7M   | x 0.21  |
|  app_aobench.rb   | 22.7M |  7.9M   | x 0.35  |
|     optcarrot     | 76.7M |  64.1M  | x 0.84  |
|  optcarrot --opt  | 94.1M | 1030.3M | x 10.95 |


