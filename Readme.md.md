# GAS - Generative Auxiliary Strategy to Accelerate Unconditional GAN training

[![Packagist](https://img.shields.io/badge/Tensorflow-1.3.0-yellow.svg)]()
[![Packagist](https://img.shields.io/badge/Tensorlayer-1.7.3-yellow.svg)]()
[![Packagist](https://img.shields.io/badge/Python-2.7+-blue.svg)]()

Motivation
---
How to train generative adversarial network is a very popular issue in recent year. However, you should create the two network to train GAN. The major part of the GAN is generator network that it will learn the join probability of the prior distribution and the observation. On the contrary, the goal of discriminator is just need to give the right guide of JS divergence and lead the generator to revise the parameter toward the right orientation.     
    
However, in order to enlarge the capacity of the discriminator, the size of discriminator is usually big. In some further works (stackGAN), the size of whole network is very large. However, the size of GPU RAM is limited. As the result, how to shrink the size of discriminator and raise the utilization of GPU RAM is an important issue.     

Abstraction
---
This work discusses the strategy to reduce the utilization of discriminator, but remain the performance of unconditional training. We discuss for 6 cases and show the result at below. The problem we do the experiment is MNIST LSGAN[1] training. In this work, we consider depthwise separable convolutions[2], inception[3] and dense block[4] idea to revise the discriminator.      

Case explain
---
1. Original LSGAN discriminator
2. fuse the idea of depthwise separable convolutions and inception
3. Only adopt inception idea with the number of base filter is 32
4. fuse the idea of depthwise separable convolutions, inception and 4 dense block
5. Only adopt inception idea with the number of base filter is 16
6. Only adopt inception idea with the number of base filter is 8

Environment
---
* CPU: Intel(R) Core(TM) i7-4790
* GPU: GeForce® GTX 1070
* RAM: 32GB
* OS : Ubuntu 16.04 

Result
---
pass

