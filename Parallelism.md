The unparser can run parallel. While the pure unparser can be easily parallelized, due to the complex behaviour of the formatter and the expression-unparser there is a large sequential part in the unparser that cannot be parallelized (or at least cannot be easily parallelized).

By default the unparser run sequential. If you want to run it parallel you have to set its `EnableParallelProcessing` property to true. You can also set the `DegreeOfParallelism` to adjust the parallelism (by default it equals to `Environment.ProcessorCount`).

Here are the results of unparsing a simple, large test file (30010 lines, 87022 words, 627198 characters, 567180 non-whitespace characters) using MiniPL.GrammarP (the numbers are rounded to one decimal digit):

| DegreeOfParallelism   | Time      | Speedup | Efficiency
| --------------------- | --------- | ------- | ----------
| 1 (sequential)        | 7.6 s     | 1.0     | 1.0
| 2                     | 7.5 s     | 1.0     | 0.5
| 4                     | 4.6 s     | 1.7     | 0.4
| 8                     | 3.2 s     | 2.4     | 0.3

The [speedup](http://en.wikipedia.org/wiki/Speedup) is defined with the following formula:

<img src="http://latex.codecogs.com/gif.latex?S_n = \frac{T_1}{T_n}" border="0"/>

where:
- <img src="http://latex.codecogs.com/gif.latex?n" border="0"/> is the DegreeOfParallelism
- <img src="http://latex.codecogs.com/gif.latex?T_1" border="0"/> is the execution time of the sequential algorithm
- <img src="http://latex.codecogs.com/gif.latex?T_n" border="0"/> is the execution time of parallel algorithm with n as DegreeOfParallelism

Efficiency for a given DegreeOfParallelism is defined with the following formula:

<img src="http://latex.codecogs.com/gif.latex?E_n = \frac{S_n}{n} = \frac{T_1}{n T_n}" border="0"/>

If we consider [Amdahl's law](http://en.wikipedia.org/wiki/Amdahl%27s_law#Parallelization):

<img src="http://latex.codecogs.com/gif.latex?S_n = \frac{1}{(1-P) + \frac{P}{n}}" border="0"/>

where <img src="http://latex.codecogs.com/gif.latex?P" border="0"/> is the proportion of the unparser that can be parallalized,

then it can be estimated that <img src="http://latex.codecogs.com/gif.latex?P = \frac{2}{3}" border="0"/> (calculating with <img src="http://latex.codecogs.com/gif.latex?n = 8" border="0"/> and <img src="http://latex.codecogs.com/gif.latex?S_n = 2.4" border="0"/>).

Thus, the best expected speedup is <img src="http://latex.codecogs.com/gif.latex?\lim_{n \right_arrow \infty} S_n = \lim_{n \right_arrow \infty} \frac{1}{(1-P) + \frac{P}{n}} = \frac{1}{1 - P} = \frac{1}{1 - \frac{2}{3}} = 3" border="0"/>)

We could also estimate the efficiency if we calculate the efficiency by Amdahl's law:

<img src="http://latex.codecogs.com/gif.latex?E_n = \frac{\frac{1}{(1-P) + \frac{P}{n}}}{n} = \frac{1}{(1-P)n + P} = \frac{3}{n + 2}" border="0"/>

Of course, due to the sequential part the efficiency approaches zero as the *n* increases.