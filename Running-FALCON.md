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
* the number of rounds for each optimization is set by default to **4**. There is no proof that our objective function is convex for all possible topologies. As our gradient descent algorithm is not stochastic, it is good practice to start several optimizations from different random initial conditions. The more the better, however as this number is usually below the number of cores of CPUs it is a good starting point for estimating the convergence of the optimization.
* the maximum number of evaluations of the objective function is set by default to **1000 times the number of nodes**

`estim = FalconOptimize(estim)`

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





