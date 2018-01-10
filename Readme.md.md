# GAS - Generative Auxiliary Strategy to Accelerate GAN training

Motivation
---
How to train generative adversarial network is a very popular issue in recent year. However, you should create the two network to train GAN. The major part of the GAN is generator network that it will learn the join probability of the prior distribution and the observation. On the contrary, the goal of discriminator is just need to give the right guide of JS divergence and lead the generator to revise the parameter toward the right orientation. However, in order to enlarge the capacity of the discriminator, the size of discriminator is usually big.     

Abstraction
---
In some further works (stackGAN), the size of whole network is very large. However, the size of GPU RAM is limited. As the result, how to shrink the size of discriminator and raise the utilization of GPU RAM is an important issue. This work discusses the strategy to reduce the utilization of discriminator, but remain the performance of unconditional training.    