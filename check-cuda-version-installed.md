if you have nvcc installed:
```
nvcc -v
```
another way
```
cat /usr/local/cuda/version.txt
```

using torch

```
import torch
print("Pytorch version：")
print(torch.__version__)
print("CUDA Version: ")
print(torch.version.cuda)
print("cuDNN version is :")
print(torch.backends.cudnn.version())
print("Arch version is :")
print(torch._C._cuda_getArchFlags())
torch.cuda.get_device_name(0)

```