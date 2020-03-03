This page contains the API of libhpnn as of version 0.2 (2020).

## Functions and methods

In libhpnn, all functions are available using the `_NN(verb,object)` macro.\
It is just a short-cut for the function full name, `nn_verb_object` that is provided as a convenience.

Some of the commonly employed `verb` include `set`, `get`, and `return`.\
The first two are used on a void type function taking a variable to set or get, respectively:
```
void _NN(set,object)(TYPE var);
void _NN(get,object)(TYPE *var);
```
are used to set and get an object into a variable `var` of type `TYPE`.\
Note the pointer use in the `get` function.\
They can be used straightforwardly in a used code as:
```
/*beginning of a function*/
TYPE var;
_NN(get,object)(&var);/*get the object into var*/
/*some code*/
_NN(set,object)(var);/*set  the object with var*/
/* ... */
```
Note that for the `get` method, the variable `var` is passed by pointer (`&var`).\
The `get` and `set` method sometimes return a variable of boolean type (`BOOL`).\
This is intended as an indication that the method is supported in the current environment.\
The `return` method is just another way for getting value without passing variable:
```
TYPE _NN(return,object)();
``` 
will return the object in such way that it have to be directly assign to a variable:
```
/*in the previous example*/
var = _NN(return,object)();
```
like the `var` variable from the previous example.\
The other, often used, verbs are `init` and `deinit` for the initiaization and cleanup of an object.\
Such initialization is usually performed without any parameter, unless its object is `all`.


### I. initialization

#### 1. verbosity

The verbosity is defined in libhpnn as `nn_verbose`, a member of the [nn\_runtime](#nn\_runtime) structure.\
It is globally set in the `lib_runtime` global variable, and takes the following values:

| `nn_verbose` | messages |
|:---------:|:---------|
| `0` | only ERROR report |
| `1` | ERROR & WARNING reports |
| `2` | regular output + all the above |
| `3` | debug + all the above |

It is modified by the following functions:

```
void _NN(inc,verbose)();
```
This function increases the verbosity by one unit.
```
void _NN(dec,verbose)();
```
This function decreases the verbosity by one unit.
```
void _NN(set,verbose)(SHORT verbosity);
```
This function sets the verbosity to a specific value given as argument.\
Note that only the '[0,3]' range actually makes sense.
```
void _NN(get,verbose)(SHORT *verbosity);
```
This function sets the argument variable to the current verbosity level.\
Use 
```
SHORT res;
_NN(get,verbose)(&res);
```
to set the `res` variable to the verbosity level.
```
int _NN(return,verbose)();
```
This function returns the current verbosity level.\
Use 
```
SHORT res;
res=_NN(return,verbose)();
```
to set the `res` variable to the verbosity level.

#### 2. dry run

In libhpnn, a dry run can be requested by setting the `nn_dry` switch, which is a member of the [nn\_runtime](#nn\_runtime) structure.\
It is globally set in the `lib_runtime` global variable, and takes the following values:

| `nn_dry` | meaning |
|:---------:|:---------|
| `FALSE` | calculations are performed |
| `TRUE` | calculation are ignored |

In a nn\_dry = TRUE mode, all I/O operations are executed, but the call to ANN calculations (training and running) are ignored.

```
void _NN(toggle,dry)();
```
This function will toggle the nn\_dry switch.

#### 3. capabilities

The capabilities are defined in libhpnn as `capability`, a member of the [nn\_runtime](#nn\_runtime) structure.\
It is globally set in the `lib_runtime` global variable, and takes the value defined in the [nn\_cap](#nn\_cap) enum.

The total capabilities of the runtime is obtained by the sum of each capability, which are binary defined.
```
nn_cap _NN(get,capabilities)();
```
This function returns the runtime capability. TODO: use the regular get/set/return verb structure.
```
void _NN(unset,capability)(nn_cap capability);
```
This function removes a certain capability from the runtime.\
This is useful in case of a bad initialization of a library component.
However only few of such failure are supported.

#### 4. component initialization

Each component (OMP, MPI, CUDA, BLAS) can be initialized independently.\
However, it is **not** recommended to initialize a component that have already been initialized in the program.\
For example, if the program have already initialized MPI, a call to _NN(init,MPI) will most likely crash the program.\
When all initialization is done using libhpnn library, it is better to use the _NN(init,all) function.\
In case of individual initialization, the order should be:

1. MPI
2. OMP
3. CUDA
4. BLAS

```
BOOL _NN(init,MPI)();
```
This function will initialize the MPI environment.\
It is advise to only call it once at the very beginning of the program.
```
BOOL _NN(init,OMP)();
```
This function will initialize the OpenMP (OMP) environment.\
It can be called any-time before actual calculation is performed.\
Note that generally MPI and OMP environment do actually mix: the logic is that MPI is used to spawn tasks across nodes (ie. computers), while OMP is used to divide such tasks among cores or CPUs (in the same node computer).
```
BOOL _NN(init,CUDA)();
```
This function will initialize the CUDA environment.\
[CUDA](https://developer.nvidia.com/cuda-zone)&reg; is a library that allow general-purpose computing on graphics processing units (GPGPU) on Nvidia's graphic cards.\
CUDA needs to be initialized prior to calculation.\
TODO: libhpnn can take advantage of any CUDA-able GPU but not enough control is given to select a specific GPU.\
TODO: at present MPI + CUDA support is experimental and buggy.\
TODO: at present OMP + CUDA is unsupported.\
When available, the cuBLAS optimized library will be used together with CUDA.
```
BOOL _NN(init,BLAS)();
```
This function initialize the BLAS environment.\
BLAS (basic linear algebra software) is a library of optimized vector, vector/vector, and matrix/vector functions.\
At present the use of optimized parallel BLAS library, [MKL](https://software.intel.com/en-us/mkl) or [openBLAS](https://www.openblas.net/), make it necessary to initialize the OMP environement prior to the BLAS one.\
It is also possible to use the [ATLAS](http://math-atlas.sourceforge.net/), which have a different set of parallel optimization.\
In libhpnn, the MKL and openBLAS version have comparable performance, while the ATLAS one is a little behind.\
Arguably, this may be due to a sub-optimal compilation of our ATLAS library.
```
int _NN(init,all)(UINT init_verbose);
```
This function will call all the above initialization function, in order, depending on the capability of libhpnn.

#### 5. component de-initialization

All component can be uninitialized using the libhpnn API.\
However, similarly to initialization, it is **not** recommended to uninitialize components that are already taken care in a program.\
Usually, de-initialize a component twice is a sure way to crash a program.\
Also please note that order is important: each component should be uninitialized in the reverse order that it was initialize.
```
BOOL _NN(deinit,MPI)();
```
This function will call `MPI_Finalize` which will terminate the MPI environement.\
Note that according to the MPI standard, calling `MPI_Finalize` should be the last thing you do before exiting a program, and anything else after that would be an undefined behavior.
```
BOOL _NN(deinit,OMP)();
```
This function will terminate the OpenMP environment.\
Contrary to above MPI, OpenMP can safely be turned of for the libhpnn library, and still be use by the main program.
```
BOOL _NN(deinit,CUDA)();
```
This function will terminate the CUDA environment.\
Depending on whether the main program have its own CUDA definitions, there is a chance CUDA can still be used by the main program after that call. However, since the `cudaDeviceReset` function is called, the main program would have to reconfigure its own CUDA environment after _NN(deinit,CUDA) have been called.
```
BOOL _NN(deinit,BLAS)();
```
This function will terminate the BLAS environment for libhpnn.\
It should be perfectly safe to continue using BLAS function in the main program after that. Please note that if the OMP environment is uninitialized, this can have some consequences on the BLAS library.
```
int  _NN(deinit,all)();
```
This function will terminate all components, in order, depending on the capabilities of libhpnn.\
It have to be called last before exiting the program, due to the above discussion on MPI.

## Enums and Structures:


### nn\_cap

location: include/libhpnn.h
type: enum

description: this enumerate the capability of libhpnn

|enum value     | support       |
|:--------------|:--------------|
|`NN_CAP_NONE`  | nothing       |
|`NN_CAP_OMP`   | OpenMP        |
|`NN_CAP_MPI`   | MPI           |
|`NN_CAP_CUDA`  | CUDA          |
|`NN_CAP_CUBLAS`| CUBLAS        |
|`NN_CAP_PBLAS` | parallel BLAS |
|`NN_CAP_SBLAS` | serial BLAS   |

Note that the enum value 1<<4 (ie. 16) is reserved for future implementation of OpenCL.
Values over 1<<6 (ie. 64) are undefined and may be use in future implementation.

definition:\
```
typedef enum {
        NN_CAP_NONE=0,
        NN_CAP_OMP=(1<<0),
        NN_CAP_MPI=(1<<1),
        NN_CAP_CUDA=(1<<2),
        NN_CAP_CUBLAS=(1<<3),
        NN_CAP_PBLAS=(1<<5),
        NN_CAP_SBLAS=(1<<6),
} nn_cap;
```

### nn\_runtime

location: include/libhpnn.h
type: structure

description: gives the parameters of the current runtime of the library.

|struct member   | meaning                         |
|:---------------|:--------------------------------|
|`capability`    | see [nn\_cap](#nn\_cap)         |
|`nn_verbose`    | verbosity scale                 |
|`nn_dry`        | dry run toggle                  |
|`nn_num_threads`| number of OMP threads           |
|`nn_num_blas`   | number of BLAS threads          |
|`nn_num_tasks`  | number of MPI tasks             |
|`cudas`         | see [cudastreams](#cudastreams) |

The number of BLAS threads are only meaningful (for now) when using a parallel, OpenMP, version of BLAS.

definition:
```
typedef struct {
        nn_cap capability;
        SHORT nn_verbose;
        BOOL  nn_dry;
        UINT  nn_num_threads;
        UINT  nn_num_blas;
        UINT  nn_num_tasks;
        cudastreams cudas;
} nn_runtime;
```

### cudastreams

location: include/libhpnn/common.h
type: structure

description: gives the parameters of the current CUDA/CUBLAS runtime.

|struct member   | meaning                       |
|:---------------|:------------------------------|
|`n_gpu`         | number of CUDA-capable GPU(s) |
|`cuda_handle`   | handle (cublas) or GPU number |
|`cuda_n_streams`| number of CUDA/CUBLAS streams |
|`cuda_streams`  | CUDA/CUBLAS stream info array |

definition:
```
typedef struct {
        UINT n_gpu;
#ifdef _CUBLAS
        cublasHandle_t cuda_handle;
#else
        int cuda_handle;
#endif
        UINT        cuda_n_streams;
#ifdef _CUDA
        cudaStream_t *cuda_streams;
#else
        void *cuda_streams;
#endif
} cudastreams;
```

### nn\_type

location: include/libhpnn.h
type: enum

description: type of neural network

|enum value    | neural network type              |
|:-------------|:---------------------------------|
|`NN_TYPE_ANN` | feed-forward, sigmoid activation |
|`NN_TYPE_LNN` | feed-forward, linear activation  |
|`NN_TYPE_SNN` | NN_TYPE_ANN + softmax            |
|`NN_TYPE_UKN` | unknown neural network type      |

At present, only a few feed forward topologies are available.

definition:
```
typedef enum {
        NN_TYPE_ANN = 0,
        NN_TYPE_LNN = 1,
        NN_TYPE_PNN = 2,
        NN_TYPE_UKN =-1,
} nn_type;
```

### nn\_train

location: include/libhpnn.h
type: enum

description: type of training

|enum value    | training type                  |
|:-------------|:-------------------------------|
|`NN_TRAIN_BP` | back-propagation               |
|`NN_TRAIN_BPM`| back-propagation with momentum |
|`NN_TRAIN_CG` | conjugate gradients            |
|`NN_TRAIN_UKN`| unknown training type          |

At present, only a few training methods are available.

definition:
```
typedef enum {
        NN_TRAIN_BP  = 0,
        NN_TRAIN_BPM = 1,
        NN_TRAIN_CG  = 2,
        NN_TRAIN_UKN =-1,
} nn_train;
```

### nn\_def

location: include/libhpnn.h
type: structure

description: gives the parameters for a neural network run.

|struct member | meaning                                        |
|:-------------|:-----------------------------------------------|
|`rr`          | link to runtime see [nn\_runtime](#nn\_runtime)|
|`name`        | name of the run                                |
|`type`        | type of neural network                         |
|`need_init`   | require initialization                         |
|`seed`        | seed for random init                           |
|`kernel`      | neural network kernel                          |
|`f_kernel`    | file to save neural network kernel             |
|`train`       | type of training see [nn\_train](#nn\_train)   |
|`samples`     | sample directory                               |
|`tests`       | test directory                                 |

Notes:
 * `rr` is a link to the global variable `lib_runtime`.
 * `name` is the name of the run, and not the name of the neural network.
 * if `need_init` is TRUE kernel weights will be filled with random values.
 * `seed` initialize all random values, including samples files sorting.

definition:
```
typedef struct {
        nn_runtime *rr;
        CHAR     *name;
        nn_type   type;
        BOOL need_init;
        UINT      seed;
        void   *kernel;
        CHAR *f_kernel;
        nn_train train;
        CHAR  *samples;
        CHAR    *tests;
} nn_def;
```


