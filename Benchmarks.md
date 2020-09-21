Currently, performance of ruruby in speed is not satisfactory.  
Here is a preliminary report:

## Execution time

(Run on Ubuntu 20.04.1 LTS on WSL2 on Windows10 with Intel(R) Core(TM) i7-8700K CPU @ 3.70GHz.)

|     benchmark     |  CRuby(3.0.0)  |     ruruby     |  rate  |
| :---------------: | :------------: | :------------: | :----: |
|   loop_times.rb   | 0.79 ± 0.01 s  | 1.16 ± 0.01 s  | x 1.47 |
|    loop_for.rb    | 0.88 ± 0.03 s  | 1.39 ± 0.02 s  | x 1.58 |
| loop_whileloop.rb | 0.35 ± 0.00 s  | 0.63 ± 0.01 s  | x 1.78 |
| so_mandelbrot.rb  | 1.96 ± 0.05 s  | 2.77 ± 0.08 s  | x 1.41 |
| app_mandelbrot.rb | 1.39 ± 0.01 s  | 1.20 ± 0.02 s  | x 0.87 |
|    app_fibo.rb    | 0.53 ± 0.02 s  | 1.59 ± 0.01 s  | x 3.00 |
|  app_aobench.rb   | 10.23 ± 0.33 s | 19.45 ± 0.33 s | x 1.90 |
|    so_nbody.rb    | 1.14 ± 0.05 s  | 2.38 ± 0.08 s  | x 2.10 |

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

|    benchmark    |   CRuby(3.0.0)    |      ruruby      |  rate  |
| :-------------: | :---------------: | :--------------: | :----: |
|    optcarrot    | 44.38 ± 3.22 fps  | 15.41 ± 0.48 fps | x 2.88 |
| optcarrot --opt | 135.92 ± 2.61 fps | 53.34 ± 2.02 fps | x 2.55 |

\* With --opt option, optcarrot rewrites its own code for optimization in speed.  
Frames per seconds are shown.  
The higher, the better.

## Memory consumption

To investigate memory consumption, maximum resident set size was measured using gnu-time.
Memory consumption of ruruby is around 20%-25% as compared with CRuby, but extremely high in some benchmarks (probably due to undetermined bugs).

|     benchmark     | CRuby | ruruby  |  rate   |
| :---------------: | :---: | :-----: | :-----: |
|   loop_times.rb   | 21.9M |  4.6M   | x 0.21  |
|    loop_for.rb    | 21.9M |  4.6M   | x 0.21  |
| loop_whileloop.rb | 21.9M |  4.6M   | x 0.21  |
| so_mandelbrot.rb  | 21.9M |  5.6M   | x 0.25  |
| app_mandelbrot.rb | 21.9M |  5.5M   | x 0.25  |
|    app_fibo.rb    | 21.9M |  4.7M   | x 0.21  |
|  app_aobench.rb   | 22.4M |  7.9M   | x 0.35  |
|    so_nbody.rb    | 21.9M |  5.1M   | x 0.23  |
|     optcarrot     | 80.4M |  64.2M  | x 0.80  |
|  optcarrot --opt  | 96.1M | 1027.8M | x 10.70 |

