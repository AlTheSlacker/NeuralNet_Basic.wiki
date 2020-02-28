## Description
Creates the structure of the network from the information supplied by the [Controller](https://github.com/AlTheSlacker/NeuralNet_Basic/wiki/Controller). The neuron objects are kept in the jagged array netLayers, allowing the easy location of specific neurons and looping of the network structure. A list is also kept of all synapses (neuron connections) is also kept here to support location of synapses by their connectivity.

Network allows the getting and setting of weights (a synapse property). In future iterations this would allow a pre-calculated weight matrix to be loaded into or saved from the network.

In addition to various helper / maintenance methods, Network also contains the feed-forward and back-propagation methods.

For those looking for some guidance on how I dealt with back-propagation, try this page [Back-Propagation](https://github.com/AlTheSlacker/NeuralNet_Basic/wiki/Back-Propagation)