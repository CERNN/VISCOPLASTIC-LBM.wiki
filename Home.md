Welcome to the VISCOPLASTIC-LBM wiki!

# Getting Started

## Compilation

The requirements are:
* Nvidia GPU
* Nvidia drivers must be installed
* CUDA API must be installed

Both can be obtained in "CUDA Toolkit", provided by Nvidia.

The code supports Nvidia's GPUs with compute capability 3.5 or higher. The program runs in only one GPU, multi-GPU support is in development.

For compilation, a [bash file](../../blob/master/src/CUDA/compile.sh) is provided. It contains the commands used to compile and the instructions for altering it according to the GPU compute capability and the arguments to pass to it.