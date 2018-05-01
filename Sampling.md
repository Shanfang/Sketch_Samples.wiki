F’ and G’ are samples from relations F and G, respectively.
 f'<sub>i</sub> and g’<sub>i</sub> be the frequency of the value i in F’ and G’, respectively.
Size of join of the sample relations is:<br/>
<p align="center">
<img src="https://github.com/Shanfang/Sketch_Samples/blob/master/charts/gen_sampling.png" width="200" height="50"></p>

Note:  f ’<sub>i</sub> and g’<sub>i</sub> are random variables depending on the type of 
sampling and the sampling process parameters. Most characterization of sampling can be carried out without specifying the type of sampling.
## Generic Sampling
The above mentioned estimator can be biased, but a constant corrections that scales for the difference in size between the samples and the original relations can be made to obtain unbiased estimator.
The estimator is:
<p align="center">
<img src="https://github.com/Shanfang/Sketch_Samples/blob/master/charts/gen_estimator.png" width="150" height="30"></p>
where C is the scaling factor.
<br/>There are two cases:
1) F and G are different and samples are obtained independently.
2) F and G are identical, compute size of self-join.

### Proposition of size of join
<br/>Estimator:
<p align="center">
<img src="https://github.com/Shanfang/Sketch_Samples/blob/master/charts/gen_estimator.png" width="150" height="30"></p>
<br/>Expectation:
<p align="center">
<img src="https://github.com/Shanfang/Sketch_Samples/blob/master/charts/gen_expectation.png" width="220" height="50"></p>
<br/>Variance:
<p align="center">
<img src="https://github.com/Shanfang/Sketch_Samples/blob/master/charts/gen_var.png" width="400" height="100"></p>