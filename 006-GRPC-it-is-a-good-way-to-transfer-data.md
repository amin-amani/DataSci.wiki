### Setup on ubuntu 18.04

Choose a directory to hold locally installed packages. This page assumes that the environment variable MY_INSTALL_DIR holds this directory path. For example:

```
$ export MY_INSTALL_DIR=$HOME/.local
```
Ensure that the directory exists:

```
$ mkdir -p $MY_INSTALL_DIR
```

Add the local bin folder to your path variable, for example:

```
$ export PATH="$PATH:$MY_INSTALL_DIR/bin"
```

Prerequisites
cmake

Version 3.13 or later of cmake is required to install gRPC locally.

    Linux

```
    $ sudo apt install -y cmake
```
    macOS:
```
    $ brew install cmake
```
    For general cmake installation instructions, see Installing CMake.

Check the version of cmake:
```
$ cmake --version
```
Under Linux, the version of the system-wide cmake can be too low. You can install a more recent version into your local installation directory as follows:
```
$ wget -q -O cmake-linux.sh https://github.com/Kitware/CMake/releases/download/v3.17.0/cmake-3.17.0-Linux-x86_64.sh
$ sh cmake-linux.sh -- --skip-license --prefix=$MY_INSTALL_DIR
$ rm cmake-linux.sh
```
gRPC and Protocol Buffers

While not mandatory, gRPC applications usually leverage Protocol Buffers for service definitions and data serialization, and the example code uses proto3.

The following instructions will locally install gRPC and Protocol Buffers.

    Install the basic tools required to build gRPC:

        Linux
```
        $ sudo apt install -y build-essential autoconf libtool pkg-config
```
        macOS:
```
        $ brew install autoconf automake libtool pkg-config
```
    Clone the grpc repo and its submodules:
```
    $ git clone --recurse-submodules -b v1.32.0 https://github.com/grpc/grpc
    $ cd grpc
```
    Build and locally install gRPC and all requisite tools:
```
    $ mkdir -p cmake/build
    $ pushd cmake/build
    $ cmake -DgRPC_INSTALL=ON \
          -DgRPC_BUILD_TESTS=OFF \
          -DCMAKE_INSTALL_PREFIX=$MY_INSTALL_DIR \
          ../..
    $ make -j
    $ make install
    $ popd
```
More information:

    You can find a complete set of instructions for building gRPC C++ in Building from source.
    For general instructions on how to add gRPC as a dependency to your C++ project, see Start using gRPC C++.

Build the example

The example code is part of the grpc repo source, which you cloned as part of the steps of the previous section.

    Change to the example’s directory:
```
    $ cd examples/cpp/helloworld
```
    Build the example using cmake:
```
    $ mkdir -p cmake/build
    $ pushd cmake/build
    $ cmake -DCMAKE_PREFIX_PATH=$MY_INSTALL_DIR ../..
    $ make -j
```
    Run the server:
```
    $ ./greeter_server
```
    From a different terminal, run the client and see the client output:
```
    $ ./greeter_client
```
    Greeter received: Hello world



ref 
https://grpc.io/docs/languages/cpp/quickstart/