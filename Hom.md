Here we can collect ideas, documentation etc.

## Architectures

First draft of the policy network consists of a convolutional autoencoder's pretrained decoder, processing visual input. Its latent space is concatenated to input from propioception and somatosensation. The resulting vector is further processed by fully connected layers, and thereafter concatenated to the goal definition. This forms the input to an LSTM cell, which at every time step predicts a multi-variant Gaussian distribution over the continuous action space.

![Architecture Visualization](https://raw.githubusercontent.com/ccnmaastricht/dexterous-robot-hand/master/docs/dext-policy-first-draft.png?token=ACVNUUEQMJBMUPDT2YQI7GC5SYLSG)