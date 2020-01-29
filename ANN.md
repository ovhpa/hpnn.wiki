### feed-forward networks

A basic feed-forward ANN can be viewed as shown in the following scheme:

![[ann]](https://github.com/ovhpa/hpnn/blob/master/res/ann.png)

In which an array (ie a vector containing values i) is given as an input and pass to a layer. Such layer is composed of a vector (possibly of a different dimension than input) of neurons. A neurons is actually a matrix of weights to which the input vector will be multiplied, and an activation function which will be applied to the result of the multiplication. Such activation can be a simple logical operation (such as if result is positive function is 1 and 0 otherwise), or a more complex function - for ex. a sigmoid will offer more flexibility than a simple logical activation. That function result is the result of a layer and is an array of values (r in the figure). The operation can then be repeated several times by adding several layers. The last layer is called the output layer by convention because it contains the final output array (o values). Layers between input array and output layer are called hidden layers. Sometimes the input array is improperly called "input layer" even though it does not contain any relevant layer elements (roughly it would be as if it is multiplied by the identity matrix followed by a f(x)=x function). Layers are also sometimes modeled with an array of bias b values that are added to the result function, but its use is limited and it has been proven to be equivalent to adding an appropriate neuron, and therefore is not implemented in libhpnn.

This simple topology in which each layer output is the input of the next layer is called a feed-forward layer.\
To summarize, the following operation are done during the execution of a ANN:
1. an input array is set;
2. for each neuron of the next layer, an activation function f() is applied to the sum s of all inputs multiplied by a weight factor;
3. each output of the neuron gives a value y = f(s) which forms an output array;
4. such array then becomes the input of the next layer, going back to step 2 until no layer but the output layer is left;
5. for each neuron of the output layer, an activation function g() is applied to the sum s of all inputs multiplied by a weight factor;
6. each output of the neuron gives a value o = g(s) which is the final value of the ANN.

This methodology is detailed for each type of ANN in the following section.

#### Basic ANN (NN\_TYPE\_ANN)

The NN\_TYPE\_ANN (in which A stands for 'activated') is a simple feed-forward topology (see above) with:
```
f(s) = g(s) = [ 2.0 / (1.0 + exp(-s)) ] - 1.0
```
which is simply a 0-centered sigmoid, giving values in the `[-1,1]` interval.\
Additionnaly, there must be at least:
* n `> 1` input values;
* n `> 1` hidden layer;
* `> 1` neuron / layer;
* `1` neuron in output.

Of course larger number will provide better optimizations.\
The input (and output during training) values must be consistent in the sample and test files.\
Usually this 'classic' type of ANN performs well at classification tasks.

Training methods allowed for NN\_TYPE\_ANN are:
- [x] simple back-propagation;
- [x] back-propagation with momentum;
- [ ] conjugate gradient method;
- [ ] simplex.

The NN\_TYPE\_ANN is optimized for:
- [x] Serial processing, using BLAS (lvl. 2);
- [x] openMP (multicore) processing, using parallel BLAS (openblas, intel mkl);
- [x] CUDA (multi-GPU) processing, using CUBLAS;
- [x] MPI multi-nodes (and multi CPUs), using OPENMPI (v. 4)
- [x] MPI/OpenMP combination (for multi-nodes/multi-CPUs/multi-cores configurations).
- [ ] MPI/CUDA for GPGPU capable multi-nodes (work in progress).

### Softmax ANN (NN\_TYPE\_SNN)

The NN\_TYPE\_SNN (in which S stands for 'softmax') is also simple feed-forward topology (see above) which only differ from the NN\_TYPE\_ANN by the output layer:
```
f(s) = [ 2.0 / (1.0 + exp(-s)) ] - 1.0
g(s) = [ exp(s - 1.0) ] / sum_i ( exp(s_i - 1.0) )
```
The activation function for hidden layers is the same 0-centered sigmoid, while the output uses the so called 'softmax' function.

This ANN performs identically to the previous NN\_TYPE\_ANN but the output values sums to 1, and are within the `[0,1]` interval. For this reason, softmax is often associated to the probability of a given output to hold within a class, which such association is often an approximation (at best) or even erroneous.

Training methods allowed for NN\_TYPE\_SNN are:
- [x] simple back-propagation;
- [x] back-propagation with momentum;
- [ ] conjugate gradient method;
- [ ] simplex.

The NN\_TYPE\_ANN is optimized for:
- [x] Serial processing, using BLAS (lvl. 2);
- [x] openMP (multicore) processing, using parallel BLAS (openblas, intel mkl);
- [x] CUDA (multi-GPU) processing, using CUBLAS (work in progress);
- [x] MPI multi-nodes (and multi CPUs), using OPENMPI (v. 4)
- [x] MPI/OpenMP combination (for multi-nodes/multi-CPUs/multi-cores configurations).
- [ ] MPI/CUDA for GPGPU capable multi-nodes (work in progress).

