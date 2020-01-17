This page contains the API of libhpnn as of version 0.2 (2020).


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

The verbosity scale from 0 to 3+ as followed
 * 0 - only error messages are displayed;
 * 1 - same as above  + warning messages;
 * 2 - same as above  + regular messages;
 * 3 - same as above  + debugs;
 * more that 3 - same as above.

If nn\_dry take a FALSE value, no calculation is performed (but all I/O operations are).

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

|enum value    | neural network type                  |
|:-------------|:-------------------------------------|
|`NN_TYPE_ANN` | feed-forward, sigmoid activation     |
|`NN_TYPE_LNN` | feed-forward, linear activation      |
|`NN_TYPE_PNN` | feed-forward, exponential activation |
|`NN_TYPE_UKN` | unknown neural network type          |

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


