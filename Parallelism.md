The unparser can run parallel. While the pure unparser can be easily parallelized, due to the complex behaviour of the formatter and the expression-unparser there is a large sequential part in the unparser that cannot be parallelized (or at least cannot be easily parallelized).

By default the unparser run sequential. If you want to run it parallel you have to set its `EnableParallelProcessing` property to true. You can also set the `DegreeOfParallelism` to adjust the parallelism (by default it equals to `Environment.ProcessorCount`).

Here are the results of unparsing a simple, large test file (30010 lines, 87022 words, 627198 characters, 567180 non-whitespace characters) using MiniPL.GrammarP (the numbers are rounded to one decimal digit):

| DegreeOfParallelism   | Time      | Speedup | Efficiency
| --------------------- | --------- | ------- | ----------
| 1 (sequential)        | 7.6 s     | 1.0     | 1.0
| 2                     | 7.5 s     | 1.0     | 0.5
| 4                     | 4.6 s     | 1.7     | 0.4
| 8                     | 3.2 s     | 2.4     | 0.3

The [speedup](http://en.wikipedia.org/wiki/Speedup) for a given DegreeOfParallelism is the ratio of the execution time of the sequential unparsing and the execution time of the parallel unparsing for the given DegreeOfParallelism. In ideal case when everything can be parallelized, it would be equal to DegreeOfParallelism.

<img src="http://latex.codecogs.com/gif.latex?S_p = \frac{T_1}{T_p}" border="0"/>

Efficiency for a given DegreeOfParallelism is the ratio of the speedup for the given DegreeOfParallelism and DegreeOfParallelism.