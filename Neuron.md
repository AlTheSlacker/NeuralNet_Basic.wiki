## Description
Each neuron consists of a list of input synapses, a list of output synapses and a single activation function.

The synapse lists allow us to cascade forwards and backwards through the network for many hours of mind numbing fun when we are trying to sort out feed-forward and back-propagation later.

The activation function selection is a critical choice for the network and how we want it to work, I've coded two of the most common ones in and hopefully you can see how you can easily add more. Just be sure to hook up the correct derivative function with the feed-forward function. 