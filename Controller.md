### Description
The controller script lets you set up the architecture of the network, train it and use it.

### Editor Fields
_inputs_ - The number of inputs that are required. The initial example uses just one.

_hiddenLayers_ This integer array controls the structure of the hidden layers. {3, 3} will give two hidden layers, each containing 3 neurons. {2, 3} will give two hidden layers, the first with 2 neurons, the second with 3 neurons. Equally you could just define {6} for one hidden layer of 6 neurons.

_addBias_ Allows the addition of a bias neuron for that layer and is presented as an array of booleans. Example { false, true, true, false } adds bias neurons to the two hidden layers, but not to the input or output layers.

_afFunctions_ These are the type of activation function to be used in each layer. To support the generic solution code, the input and output layers require this to be set, so just use AFType.Base for them. The AFs and their derivatives are defined in [Neuron](https://github.com/AlTheSlacker/NeuralNet_Basic/wiki/Neuron), you can add your own relatively easily if you wish.
