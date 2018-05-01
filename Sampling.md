F’ and G’ are samples from relations F and G, respectively.
 f'<sub>i</sub> and g’<sub>i</sub> be the frequency of the value i in F’ and G’, respectively.
Size of join of the sample relations is:<br/>
<p align="center">
<img src="https://github.com/Shanfang/Sketch_Samples/blob/master/charts/gen_sampling.png" width="200" height="50"></p>

Note:  f ’<sub>i</sub> and g’<sub>i</sub> are random variables depending on the type of 
sampling and the sampling process parameters. Most characterization of sampling can be carried out without specifying the type of sampling.
## 1.Generic Sampling
The above mentioned estimator can be biased, but a constant corrections that scales for the difference in size between the samples and the original relations can be made to obtain unbiased estimator.
The estimator is:
<p align="center">
<img src="https://github.com/Shanfang/Sketch_Samples/blob/master/charts/gen_estimator.png" width="150" height="30"></p>
where C is the scaling factor.
<br/>There are two cases:
1) F and G are different and samples are obtained independently.
2) F and G are identical, compute size of self-join.

### 1.1 Proposition of size of join
<br/>Estimator:
<p align="center">
<img src="https://github.com/Shanfang/Sketch_Samples/blob/master/charts/gen_estimator.png" width="150" height="30"></p>
<br/>Expectation:
<p align="center">
<img src="https://github.com/Shanfang/Sketch_Samples/blob/master/charts/gen_expectation.png" width="220" height="50"></p>
<br/>Variance:
<p align="center">
<img src="https://github.com/Shanfang/Sketch_Samples/blob/master/charts/gen_var.png" width="450" height="100"></p>

### 1.2 Proposition of size of self join
<br/>Estimator:
<p align="center">
<img src="https://github.com/Shanfang/Sketch_Samples/blob/master/charts/gen_self_join_est.png" width="150" height="30"></p>
<br/>Expectation:
<p align="center">
<img src="https://github.com/Shanfang/Sketch_Samples/blob/master/charts/gen_self_join_expectation.png" width="200" height="55"></p>
<br/>Variance:
<p align="center">
<img src="https://github.com/Shanfang/Sketch_Samples/blob/master/charts/gen_self_join_var.png" width="450" height="80"></p>

## 2.Bernoulli Sampling
Each tuple in F and G is selected independently in the sample F’ and G’ with probability p or q, 0 <= p <= 1, 
0 <= q <= 1.

Expectation:
<p align="center">
<img src="https://github.com/Shanfang/Sketch_Samples/blob/master/charts/gen_self_join_expectation.png" width="200" height="55"></p>

Where f ’<sub>i</sub> and g’<sub>i</sub> are independent binomial random variables,  f ’<sub>i</sub> =Binomial(f ’<sub>i</sub>, p) and g’<sub>i</sub>  = Binomial(g’<sub>i</sub>, q) .
In this case, the scaling factor is 1/pq 


### 2.1 Proposition of size of join
<br/>Estimator:
<p align="center">
<img src="https://github.com/Shanfang/Sketch_Samples/blob/master/charts/bernoulli_est.png" width="150" height="30"></p>
<br/>Expectation:
<p align="center">
<img src="https://github.com/Shanfang/Sketch_Samples/blob/master/charts/gen_expectation.png" width="220" height="50"></p>
<br/>Variance:
<p align="center">
<img src="https://github.com/Shanfang/Sketch_Samples/blob/master/charts/bernoulli_var.png" width="450" height="80"></p>

### 2.2 Proposition of size of self join
<br/>Estimator:
<p align="center">
<img src="https://github.com/Shanfang/Sketch_Samples/blob/master/charts/bernoulli_self_join_est.png" width="250" height="50"></p>
<br/>Expectation:
<p align="center">
<img src="https://github.com/Shanfang/Sketch_Samples/blob/master/charts/bernoulli_self_join_exp.png" width="180" height="55"></p>
<br/>Variance:
<p align="center">
<img src="https://github.com/Shanfang/Sketch_Samples/blob/master/charts/bernoulli_self_join_var.png" width="450" height="90"></p>

