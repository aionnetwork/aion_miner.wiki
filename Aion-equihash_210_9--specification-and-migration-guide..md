# Introduction

The AION PoW protocol is based on the Equihash algorithm; a memory hard PoW algorithm solving the Generalized Birthday Problem. The original Equihash algorithm developed by Alex Biryukov and Dmitry Khovratovich may be found [here](https://github.com/khovratovich/equihash). 

Memory hard problems feature several properties which make the ASIC resistant: 

* Large memory usage (relative to CPU on-chip memory). This forces the algorithm to access system memory resulting in memory bandwidth acting as the upper bound on algorithm run time. 

* Ineffective CPU - memory trade off. Traditionally CPU cycles and memory usage may be traded to offset one resource by another; Equihash is resistant to this type of trading by exponentially increasing CPU cycles when attempting to trade CPU cycles for memory usage. 

AION uses a modified version of the Equihash solver developed by John Tromp; the original version may be found [here](https://github.com/tromp/equihash). 

The core challenge of Equihash is to find a complete binary tree of 2<sup>k</sup> indices (X values) such that the XOR of the hashes of indices (along with block header and nonce) is equal to 0. Additionally the following conditions must be met: 

For each height subtree, the XOR of its 2i leaf hashes must start with i*n 0 bits. 

The leftmost leaf if any left subtree is less than the leftmost leaf of the corresponding subtree. 

This document serves as a migration and development guide detailing changes required to convert the Tromp solver to generate solutions to the AION PoW protocol. This document assumes a working knowledge of the Equihash algorithm as well as the Tromp Equihash solver. 