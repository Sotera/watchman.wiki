# NVIdia and Docker
Unlike most Docker containers, NVidia GPU containers are tightly coupled to the specific version of the NVidia GPU drivers on the underlying operating system.  Trying to keep these versions matched while building the container can be a frustrating exercise.  NVidia's own installer conspires against you.

# What Currently Works
A Ubuntu 14.04 AMI built with NVidia driver version 367.57.  (Filename: NVIDIA-Linux-x86_64-367.57.run)

## Details

### configure_gpu.sh
The file watchman/services/configure_gpu.sh contains the detailed steps for configuring an Ubuntu 14.04 AMI with the above driver.  Note that the driver file is also run INSIDE the Docker container with the --no-kernel-module to get shared libraries required by the CUDA version of Caffe.

### Dockerfile-ubuntu-cudnn5
This creates the new Docker layer holding the necessary NVidia, Cuda, and NN5 parts that the GPU enabled Caffe container depends on.

| Without GPU | With GPU | NVidia's Containers|
| --- | --- | --- |
| FROM ubuntu:14.04 | FROM ubuntu:14.04 | FROM ubuntu:14.04 |
| N/A | Dockerfile-ubuntu-cudnn5 | cuda:8.0-runtime |
| N/A | (__continued__) |  cuda:8.0-devel |
| N/A | (__continued__) |  cuda:8.0-cudnn |
| Dockerfile-caffe | Dockerfile-caffe-cudnn5 |  |

### Dockerfile-caffe-cudnn5
This file is very similar to the non-GPU file Dockerfile-caffe.  The differences are:

|  Dockerfile-caffe | Dockerfile-caffe-cudnn5 |
| --- | --- |

