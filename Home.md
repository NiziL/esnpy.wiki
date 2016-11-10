Reservoir computing appears a decade ago, with the Echo State Network by Haeger and the Liquid State Machine by Maas, as a new way to train recurrent neural network. Basically, the idea is to generate a *reservoir*, a sparsely connected neuronal network with recurrent connection and random weights, and to only train weights between the reservoir and the readout layer. 

`esnpy` implements the "Echo State" approache, providing a high-level API to experiments around these neural networks.

The esnpy wiki is coming soon !