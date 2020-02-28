NeuralNet_Basic implements a simple neural network model within the Unity environment. I initially wrote this in c# without any consideration for Unity to look busy at work and to get a feel for the back-propagation solution method.

The initial state is set up to provide a solution to a sine function. The most important thing to note is that if you want to change the number of inputs or outputs, then you must edit the [Controller](https://github.com/AlTheSlacker/NeuralNet_Basic/wiki/Controller) script to ensure the sample and target data is appropriate.

There is no error checking - I did not write this with a view to it being anything other than a simple play thing. The most likely problems to occur are out of bounds arrays, which can be avoided with a little bit of care and thinking. If there is some amazing level of interest in this code I will come back to it and try to tidy it up a bit.

There are 4 files, which I'll try to detail here:

[Controller](https://github.com/AlTheSlacker/NeuralNet_Basic/wiki/Controller)

[Network](https://github.com/AlTheSlacker/NeuralNet_Basic/wiki/Network)

[Neuron](https://github.com/AlTheSlacker/NeuralNet_Basic/wiki/Neuron)

[Synapse](https://github.com/AlTheSlacker/NeuralNet_Basic/wiki/Synapse)
