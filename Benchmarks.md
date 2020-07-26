Currently, performance of ruruby in speed is not satisfactory.  
Here is a preliminary report:

## Execution time

(Run on WSL2 on Windows10 with Intel(R) Core(TM) i7-8700K CPU @ 3.70GHz.)

|     benchmark     | CRuby(2.8.0)   |     ruruby     |  rate  |
| :---------------: | :------------: | :------------: | :----: |
| so_mandelbrot.rb  | 2.05 ± 0.01 s  | 2.15 ± 0.02 s  | x 1.05 |
| app_mandelbrot.rb | 2.36 ± 0.01 s  | 4.65 ± 0.05 s  | x 1.97 |
|    app_fibo.rb    | 0.53 ± 0.01 s  | 1.62 ± 0.03 s  | x 3.07 |
|  app_aobench.rb   | 10.26 ± 0.32 s | 19.32 ± 0.37 s | x 1.88 |

Mean and SD of execution time (executed 5 times) in seconds are shown.  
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
|    optcarrot    | 45.22 ± 2.00 fps  | 13.86 ± 0.09 fps | x 3.26 |
| optcarrot --opt | 138.37 ± 5.31 fps | 52.20 ± 2.83 fps | x 2.65 |

\* With --opt option, optcarrot rewrites its own code for optimization in speed.  
Frames per seconds are shown.  
The higher, the better.

## Memory consumption

To investigate memory consumption, maximum resident set size was measured using gnu-time.
Memory consumption of ruruby is around 40%-50% as compared with CRuby, but extremely high in some benchmarks (probably due to undetermined bugs).

|     benchmark     | CRuby | ruruby  |  rate   |
| :---------------: | :---: | :-----: | :-----: |
| so_mandelbrot.rb  | 14.1M |  5.9M   | x 0.42  |
| app_mandelbrot.rb | 14.0M |  7.1M   | x 0.51  |
|    app_fibo.rb    | 13.8M |  4.6M   | x 0.33  |
|  app_aobench.rb   | 14.5M |  8.0M   | x 0.55  |
|     optcarrot     | 68.4M |  73.8M  | x 1.08  |
|  optcarrot --opt  | 86.1M | 1038.2M | x 12.05 |


