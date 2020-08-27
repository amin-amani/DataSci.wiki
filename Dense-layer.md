
output = activation(dot(input, kernel) + bias)

dot represent numpy dot product of all input and its corresponding weights

Here, the input layer would expect a one-dimensional array with 10 elements for input. It would produce 4 outputs in return.

I think it's Dense(output_count, input_shape=(shape,dim)
```
model=Sequential()
model.add(Dense(4, input_shape=(10,))
```
Sometimes, though, you just have one dimension – which is the case with one-dimensional / flattened arrays, for example. In this 

case, you can also simply use input_dim: specifying the number of elements within that first dimension only. For example:

```
model = Sequential()
model.add(Dense(32, input_dim=784))
```