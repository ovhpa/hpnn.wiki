This page contains the API of libhpnn as of version 0.2 (2020).

### Structures:

#### nn\_cap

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
        /*(1<<4) is reserved for OCL*/
        NN_CAP_PBLAS=(1<<5),
        NN_CAP_SBLAS=(1<<6),
} nn_cap;
```

#### nn\_runtime

type: structure

description: gives the parameters of the current runtime of the library.

|struct member   | meaning                        |
|:---------------|:-------------------------------|
|`capability`    | see [nn\_cap](#nn\_cap)        |
|`nn_verbose`    | verbosity scale                |
|`nn_dry`        | dry run toggle                 |
|`nn_num_threads`| number of OMP threads          |
|`nn_num_blas`   | number of BLAS threads         |
|`nn_num_tasks`  | number of MPI tasks            |
|`cudas`         | CUDA structure see cudastreams |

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




