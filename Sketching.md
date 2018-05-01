Sketching summarize ALL the tuples as a small number of random variables by projecting the domain of the input relation on a significantly smaller domain using random functions.

For existing sketching techniques, the sketch estimators have same variance. So, basic AGMS sketch is used. Sketch of relation F consists of a single random variable S that summarizes all the tuples t from F.
S is defined as: 

<p align="center">
<img src="https://github.com/Shanfang/Sketch_Samples/blob/master/charts/sketch_def.png" width="200" height="50"></p>

## 1.1 Proposition of size of join
<br/>Sketch S:
<p align="center">
<img src="https://github.com/Shanfang/Sketch_Samples/blob/master/charts/sketch_s.png" width="200" height="45"></p>
<br/>Sketch T:
<p align="center">
<img src="https://github.com/Shanfang/Sketch_Samples/blob/master/charts/sketch_t.png" width="200" height="45"></p>
<br/>Estimator:
<p align="center">
<img src="https://github.com/Shanfang/Sketch_Samples/blob/master/charts/sketch_est.png" width="250" height="60"></p>
<br/>Expectation:
<p align="center">
<img src="https://github.com/Shanfang/Sketch_Samples/blob/master/charts/gen_expectation.png" width="220" height="50"></p>
<br/>Variance:
<p align="center">
<img src="https://github.com/Shanfang/Sketch_Samples/blob/master/charts/sketch_var.png" width="400" height="80"></p>

## 1.2 Proposition of size of self join
<br/>Sketch S:
<p align="center">
<img src="https://github.com/Shanfang/Sketch_Samples/blob/master/charts/sketch_s.png" width="230" height="50"></p>
<br/>Estimator:
<p align="center">
<img src="https://github.com/Shanfang/Sketch_Samples/blob/master/charts/sketch_self_join_est.png" width="230" height="50"></p>
<br/>Variance:
<p align="center">
<img src="https://github.com/Shanfang/Sketch_Samples/blob/master/charts/sketch_self_join_var.png" width="350" height="80"></p>

