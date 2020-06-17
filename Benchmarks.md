Currently, performance of ruruby in speed is not satisfactory.  
Here is a preliminary report:

## Execution time

(Run on WSL2 on Windows10 with Intel(R) Core(TM) i7-8700K CPU @ 3.70GHz.)

|     benchmark     | CRuby(2.8.0)  |     ruruby     |  rate  |
| :---------------: | :-----------: | :------------: | :----: |
| so_mandelbrot.rb  | 1.72 ± 0.02 s | 2.52 ± 0.05 s  | x 1.46 |
| app_mandelbrot.rb | 2.18 ± 0.02 s | 5.97 ± 0.10 s  | x 2.74 |
|    app_fib.rb     | 0.45 ± 0.01 s | 1.92 ± 0.03 s  | x 4.27 |
|  app_aobench.rb   | 8.94 ± 0.05 s | 24.03 ± 0.18 s | x 2.69 |

Mean and SD of execution time (executed 5 times) in seconds are shown.  
The lower, the better.  
These programs are available on <https://github.com/ruby/ruby/blob/master/benchmark/>  
The characteristics of the benchmark program used described below.

#### so_mandelbrot.rb

A lot of arythmetic calculations with local variables in for-loop, producing almost no objects.

#### app_mandelbrot.rb

Produce and consume a lot of objects, and execute numerous method calls.

#### app_fib.rb

A huge number of recursive method calls.

#### app_aobench.rb

Produce and consume a lot of objects, executing a huge number of calculations and  method calls.

## Optcarrot benchmark results

Optcarrot is a NES emulator, and a semi-official benchmark program for Ruby, on <https://github.com/mame/optcarrot>.  
You can see the results of optcarrot benchmark for ruruby and other Ruby implementations [here](https://github.com/mame/optcarrot/blob/master/doc/benchmark.md).

|    benchmark      |       ruby        |      ruruby      |  rate  |
| :---------------: | :---------------: | :--------------: | :----: |
|    optcarrot      | 48.43 ± 0.51 fps  | 8.40 ± 0.14 fps  | x 5.77 |
| optcarrot --opt\* | 144.02 ± 0.44 fps | 33.32 ± 1.59 fps | x 4.32 |

\* With --opt option, optcarrot rewrites itself for optimization in speed.  
Frames per seconds are shown.  
The higher, the better.

## Memory consumption

To investigate memory consumption, maximum resident set size was measured using gnu-time.

|     benchmark     | CRuby(2.8.0) | ruruby |  rate   |
| :---------------: | :----------: | :----: | :-----: |
| so_mandelbrot.rb  |    14.0M     |  4.9M  | x 0.35  |
| app_mandelbrot.rb |    14.0M     | 17.4M  | x 1.24  |
|    app_fib.rb     |    13.7M     |  4.6M  | x 0.34  |
|  app_aobench.rb   |    14.5M     | 21.7M  | x 1.50  |
|     optcarrot     |    68.4K     | 90.6K  | x 1.32  |
|  optcarrot --opt  |     0.1M     |  4.0M  | x 46.30 |

