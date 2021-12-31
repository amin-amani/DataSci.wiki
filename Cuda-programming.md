
## Stream

A stream in CUDA is a sequence of operations that execute on the device in the order in which they are issued by the host code.

### stream types:

_1-default_

To issue a data transfer to a default stream we use the cudaMemcpy() function


_2-non default_

To issue a data transfer to a non-default stream we use the cudaMemcpyAsync() function, which is similar to the cudaMemcpy()















ref:

https://developer.nvidia.com/blog/how-overlap-data-transfers-cuda-cc/