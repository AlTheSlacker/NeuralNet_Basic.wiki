## Description
The controller script lets you set up the architecture of the network, train it and use it.

## Editor Fields
_inputs_ - The number of inputs that are required. The initial example uses just one.

_hiddenLayers_ This integer array controls the structure of the hidden layers. {3, 3} will give two hidden layers, each containing 3 neurons. {2, 3} will give two hidden layers, the first with 2 neurons, the second with 3 neurons. Equally you could just define {6} for one hidden layer of 6 neurons.

_addBias_ Allows the addition of a bias neuron for that layer and is presented as an array of booleans. Example { false, true, true, false } adds bias neurons to the two hidden layers, but not to the input or output layers.

_afFunctions_ These are the type of activation function to be used in each layer. To support the generic solution code, the input and output layers require this to be set, so just use AFType.Base for them. The AFs and their derivatives are defined in [Neuron](https://github.com/AlTheSlacker/NeuralNet_Basic/wiki/Neuron), you can add your own relatively easily if you wish.

_outputs_ The number of outputs that are required.

_learningRate_ The scalar used on the weight change calculated at the end of each epoch during back-propagation.

## Code
### // create the network

`Network net = new Network(inputs, hiddenLayers, afFunctions, outputs, addBias, learningRate);`

This just creates an instance of the network, configured as you have specified.

### // train network

`double[][] sampledata =`

`double[][] targetdata =`

sampledata is the input data and targetdata is the expected output for each set of inputs. The two sets of data combined represent the training data. Make sure sampledata.Length = targetdata.Length or it won't work.

epochs is the number of times the back-propagation code will loop the entire training data set.

net.BackPropagate(sampledata, targetdata, epochs) runs the back-propagation solver.

### // define specific input and run trained network
Once the network has been trained feed-forward one set of input data.

### // get network output
After the feed-forward operation, extract the values from the outputs (be careful of out of bounds requests here).