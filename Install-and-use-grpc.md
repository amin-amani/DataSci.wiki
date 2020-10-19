
compile protoc file:

```
python3 -m grpc_tools.protoc -I. --python_out=. --grpc_python_out=. ImageTransfer.proto
```
ref:

https://grpc.io/docs/languages/python/quickstart/