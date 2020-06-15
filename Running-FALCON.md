We provide a driver/run-through script “DriverFalcon” which integrate all the functionalities of FALCON as listed above into a single pipeline. We also provide a series of drivers to complete a number of specific analyses related to regularized optimization.

Unfortunately, we do not provide a GUI anymore. The reason is that the complexity of FALCON has increased and that the interface capabilities of Matlab are limited, resulting in a choice to not support the graphical option and prioritize other developments.

## 1. Model definition

For this example we will run an analysis of the PDGF dataset included in the examples. This dataset is described in Trairatphisan et al., xxx

`InputFile = 'PDGF_model.xlsx'
MeasFile = 'PDGF_meas.xlsx'`

Here we define the optimization problem by providing FALCON with the model topology and the measurements for some of the nodes of the network, in a series of conditions where the values of the input nodes change.

`estim = FalconMakeModel(InputFile, MeasFile);`

_...reading network file..._

_...checking network consistency..._

_...reading datafile..._

_... ... ..._

_Network loaded: 30 nodes and 38 interactions (1 Boolean gates)_

_Data loaded: 9 inputs, 6 outputs and 6 experimental conditions_

_The model has 19 parameters for 36 datapoints_

This step automatically defines a number of hyperparameters which the users might want to change:
* the number of rounds for each optimization is set by default to **4**. There is no proof that our objective function is convex for all possible topologies. As our gradient descent algorithm is not stochastic, it is good practice to start several optimizations from different random initial conditions. The more the better, however as this number is usually below the number of cores of CPUs it is a good starting point for estimating the convergence of the optimization. It can be changed to an arbitrary integer N with `estim.optRound = N`.

* the maximum number of evaluations of the objective function is set by default to **1000 times the number of parameters**, but fmincon will usually stop when a minimum is reached earlier. It can be changed to an arbitrary integer N with `estim.MaxFunEvals = N`.

* the distribution of initial conditions is set by default to **'normal'**, meaning that the initial conditions will be drawn from a bounded normal distribution with mean 0.5 and standard deviation 0.167. This has been shown to accelerate optimizations, but can be changed to an uniform distribution with `estim.IC_Dist = 'uniform'` or to a near-zero distribution where parameters are random but smaller than 1E-6 with `estim.IC_Dist = 'scratch'`. A user-defined seed can be set with `estim.Seed = N`.

* the type of optimization is set by default to **'MSE'**, meaning that the estimated targets are the measurements means, without consideration of their error term. This error term is displayed in the fitting plots to estimate the adequacy of the optimization results but not taken into account during optimization. This can be changed to a maximum-likelihood estimation, in which the error for each datapoint is weighted by a term proportional to the inverse of its variance. Datapoints with a a smaller measurement error will tend to be estimated more closely. This can be set with `estim.ObjFunction = 'likelihood'`.

* the weights of the different datapoints is set by default to be **uniform**, meaning that all datapoints are equally weighted in the objective function. For exploratory purposes it can be useful to change the weights of some of the datapoints and observe the change in steady-state behavior. This can be changed by providing an array X with the same size as `estim.Output` with `estim.Weights = X`.

* the steady-state threshold is set by default to be equal to **2.2204E-14 times the number of nodes**, which correspond to the limit of the sum of differences between the node values of two successive network updates to stop the simulation. This can be increased to an arbitrary float F, as it sometimes helps accelerating computations, at the expense of a small decrease in accuracy, with `estim.SSthresh = F`.

## 2. Optimization

During this step the network is initialized to random node values, initial conditions are chosen for the parameters, then the network is repeatedly updated until it reaches a steady-state. The node values are then compared to the measured outputs and the cost is calculated. Parameter values are explored one by one in order to create a matrix of pseudo-gradients and these partial derivatives are used to determine the next parameter estimate. The process is repeated until the objective function converges.
  
`estim = FalconOptimize(estim)`

Four lists of numbers roll down the screen indicating respectively the MSE, the regularization cost, the sum of the last two, and the BIC (Bayesian Information Criterion). 

`[estim, StateValues, MSE] = FalconSimul(estim)`

`estim = FalconFitEvol(estim)`

`FalconShowNetwork(estim)`

`estim = FalconResample(estim)`

`estim = FalconLPSA(estim)`

`estim = FalconKO(estim)`

`estim = FalconKONodes(estim)`

`estim = FalconKONodes_fast(estim)`


`X = estim.Results.KnockOutNodes.BIC_values;
Y = estim.Results.KnockOutNodesFast.BIC_values;
M1 = min(X,Y); M2 = min(X,Y);
figure, plot(X,Y,'.k', 'MarkerSize', 15), hold on
plot([M1, M2], [M1, M2], '-k');`





