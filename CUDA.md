nvcc is what pytorch uses to check version.
(nvcc and nvidia-smi can differ: https://stackoverflow.com/questions/53422407/different-cuda-versions-shown-by-nvcc-and-nvidia-smi)
certain packages (torch_sparse, torch_scatter demand exact match between pytorch
-compiled cuda and nvcc).

(On workstation I had had 11.6 compiled pytorch but nvcc showing cuda version 11.1)

nvcc shows toolkit version; smi shows driver version.


## Installing cuda toolkit

https://docs.nvidia.com/cuda/cuda-installation-guide-linux/#pre-installation-actions

use deb version