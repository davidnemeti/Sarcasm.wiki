The unparser can run parallel. While the pure unparser can be easily parallelized, due to the complex behaviour of the formatter and the expression-unparser there is a large sequential part in the unparser that cannot be parallelized (or at least cannot be easily parallelized).

By default the unparser run sequential. If you want to run it parallel you have to set its `EnableParallelProcessing` property to true. You can also set the `DegreeOfParallelism` to adjust the parallelism (by default it equals to `Environment.ProcessorCount`).

Here are the results of unparsing a simple, large test file (30010 lines, 87022 words, 627198 characters, 567180 non-whitespace characters) using MiniPL.GrammarP (the numbers are rounded to one decimal digit):

| DegreeOfParallelism   | Time      | Speedup | Efficiency
| --------------------- | --------- | ------- | ----------
| 1 (sequential)        | 7.6 s     | 1.0     | 1.0
| 2                     | 7.5 s     | 1.0     | 0.5
| 4                     | 4.6 s     | 1.7     | 0.4
| 8                     | 3.2 s     | 2.4     | 0.3

**[Speedup](http://en.wikipedia.org/wiki/Speedup)** is defined with the following formula:

<img src="http://latex.codecogs.com/gif.latex?S_n = \frac{T_1}{T_n}" border="0"/>

where:
- *n* is the `DegreeOfParallelism`
- *T<sub>1</sub>* is the execution time of the *sequential* part
- *T<sub>n</sub>* is the execution time of *parallel* part with *n* as `DegreeOfParallelism`

**Efficiency** is defined with the following formula:

<img src="http://latex.codecogs.com/gif.latex?E_n = \frac{S_n}{n} = \frac{T_1}{n T_n}" border="0"/>

**Ideal speedup** would be *S<sub>n</sub> = n*, this is when we reach the **ideal efficiency** which is *E<sub>n</sub> = 1*. Due to the sequential part we do not reach the ideal values.

If we consider [Amdahl's law](http://en.wikipedia.org/wiki/Amdahl%27s_law#Parallelization):

<img src="http://latex.codecogs.com/gif.latex?S_n = \frac{1}{(1-P) + \frac{P}{n}}" border="0"/>

where *P* is the proportion of the unparser that can be parallelized (thus *1-P* is the sequential proportion), then it can be estimated that *P = 2 / 3* (calculating with *n = 8* and *S<sub>n</sub> = 2.4*).

Using that estimated *P* we can estimate the speedup:

<img src="http://latex.codecogs.com/gif.latex?S_n = \frac{1}{(1-\frac{2}{3}) + \frac{\frac{2}{3}}{n}} = \frac{3}{1 + \frac{2}{n}}" border="0"/>

The best expected speedup is:

<img src="http://latex.codecogs.com/gif.latex?\lim_{n \to \infty} S_n = \lim_{n \to \infty} \frac{1}{(1-P) + \frac{P}{n}} = \frac{1}{1 - P} = \frac{1}{1 - \frac{2}{3}} = 3" border="0"/>

We can also estimate the efficiency if we calculate the efficiency by Amdahl's law:

<img src="http://latex.codecogs.com/gif.latex?E_n = \frac{\frac{1}{(1-P) + \frac{P}{n}}}{n} = \frac{1}{(1-P)n + P} = \frac{3}{n + 2}" border="0"/>

Of course, due to the sequential part, the efficiency approaches zero as *n* increases.

If you are interested in a demo application that has been created to demonstrate what Irony and Sarcasm are together capable of, continue with [[Mystique]].
