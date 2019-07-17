# Install StarPU
## Install dependence library:
1. Install CUDA and set CUDA environment 
2. Install ATLAS for using ATLAS BLAS library (--need it when we test Cholesky)

> 
sudo add-apt-repository universe 
sudo add-apt-repository main
sudo apt-get update 
sudo apt-get install libatlas-base-dev liblapack-dev libblas-dev
> 