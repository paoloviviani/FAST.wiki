FAST is a C++ header-only library that gets compiled with your code.
FAST provides built-in topologies to run distributed training (ring, grid) with gradient exchange between nearest neighbors, in the form of `.cpp` files in the `source/` folder.

User training code should be provided as a class on the model of [mnist_logic.hpp](https://github.com/paoloviviani/FAST/blob/master/examples/mnist/mnist_logic.hpp).

The executable can be compiled in the same way as done in [mnist Makefile](https://github.com/paoloviviani/FAST/blob/master/examples/mnist/Makefile).