## Introduction

The hpnn library is an (academic) essay on trying to develop a simple, yet optimized, library for the "on-the-fly" training of artificial neural networks (ANNs).
The goal is to provide any given program an access to the creation, training, and use of ANN through a very simplistic API, creating ANNs as the program perform its regular calculations.

More information is given in the project [README](../blob/master/README.md).

## WIKI content

### API

The API of libhpnn, with each interface functions and structures is detailed in the [API page](API).\
For concision, functions and structures that are internal to the library are not described.\
Please also see the code itself, which might provide some useful comments.

### ANN

Description of the ANNs used in libhpnn. Each ANN is detail in the [ANN page](ANN) with respect to:
1. its topology: feed-forward, self-organizing, fully-connected, etc;
2. its parameters: layers types and numbers, activation functions, etc;
3. its usage: classification, probability, etc.


### HOWTO

The actual way to link and use libhpnn in another program is described in the [HOWTO page](HOWTO).\
Some short examples are also given to understand the interfacing.\
Unlike Tutorials, however, comprehensive walk-through of working example is not provided. 

### MATHS

The [MATHS page](MATHS) contains a more formal presentation about what libhpnn actually computes.\
A definition is given for each object that is present in a neural network, as well as the operation that are being performed in its i) initialization, ii) training, and iii) use.\
Relevant references are also given here.

### Additional materials

Additional materials (such as benchmarks, applications, etc) will be given as they are available.



## License ![logo](https://www.gnu.org/graphics/gplv3-or-later.png)

* libhpnn is a free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.
* libhpnn is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the GNU General Public [License](../blob/master/LICENSE) for more details.
* libhpnn should include a copy of the GNU General Public License.  If not, see <[https://www.gnu.org/licenses/](https://www.gnu.org/licenses/)>.
