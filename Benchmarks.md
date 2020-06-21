Currently, performance of ruruby in speed is not satisfactory.  
Here is a preliminary report:

## Execution time

(Run on WSL2 on Windows10 with Intel(R) Core(TM) i7-8700K CPU @ 3.70GHz.)

|     benchmark     | CRuby(2.8.0)  |     ruruby     |  rate  |
| :---------------: | :-----------: | :------------: | :----: |
| so_mandelbrot.rb  | 1.92 ± 0.03 s | 2.32 ± 0.02 s  | x 1.21 |
| app_mandelbrot.rb | 2.34 ± 0.02 s | 6.26 ± 0.12 s  | x 2.68 |
|    app_fibo.rb    | 0.50 ± 0.02 s | 1.95 ± 0.01 s  | x 3.87 |
|  app_aobench.rb   | 9.81 ± 0.30 s | 26.44 ± 0.27 s | x 2.70 |

Mean and SD of execution time (executed 5 times) in seconds are shown.  
The lower, the better.  
These programs are available on <https://github.com/ruby/ruby/blob/master/benchmark/>  
The characteristics of the benchmark program are described below.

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

|    benchmark    |   CRuby(2.8.0)    |      ruruby      |  rate  |
| :-------------: | :---------------: | :--------------: | :----: |
|    optcarrot    | 45.49 ± 1.86 fps  | 7.91 ± 0.08 fps  | x 5.75 |
| optcarrot --opt | 136.92 ± 5.80 fps | 35.99 ± 0.87 fps | x 3.80 |

\* With --opt option, optcarrot rewrites its own code for optimization in speed.  
Frames per seconds are shown.  
The higher, the better.

## Memory consumption

To investigate memory consumption, maximum resident set size was measured using gnu-time.

|     benchmark     | CRuby(2.8.0) | ruruby |  rate   |
| :---------------: | :----------: | :----: | :-----: |
| so_mandelbrot.rb  |    14.0M     |  4.8M  | x 0.34  |
| app_mandelbrot.rb |    14.0M     |  6.4M  | x 0.46  |
|    app_fib.rb     |    13.8M     |  4.6M  | x 0.34  |
|  app_aobench.rb   |    14.5M     |  7.2M  | x 0.50  |
|     optcarrot     |    68.5M     | 81.2M  | x 1.19  |
|  optcarrot --opt  |    0.1G      |  1.5G  | x 16.94 |


