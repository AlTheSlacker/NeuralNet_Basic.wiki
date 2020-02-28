## Introduction
This seems to be a major problem area for some, so I'll try to shed some light on it here. I'm going to do my very best to avoid the theory, the application of the chain rule and any non-basic maths. I do this because it is already well documented all over the net and most coders just want a simple solution.

## Concept
Calculate a correction (lets call it delta) for the outputs and then push that delta backwards through the network. When we have worked out all of the deltas, we can update the weights and try again. One important thing to consider is that we do this for each one of our samples from the training data and use the average values at the end. Only once we have completely parsed a full set of training data and calculated the average deltas do we update the weights - this constitutes 1 epoch of training. 

I'm going to write all that again, slightly differently, in case you need a second take on it:

So for each sample we have, we feed it forward through the current network and calculate a delta for everything in the network for that sample. When all of the sample data has been processed this way, we use the averaged deltas to update the weights. Then we train again and update the weights again. And again and again....

### Start with the outputs
First, look at all of the outputs: For each output, work out the amount we got it wrong by

derivError = -(targetdata[dataset][outNeuronID] - neuron.Output);

derivError = -(desired value - actual value);

Assuming you used AFType.Base for the output neurons like I suggested, derivAF = 1
So we can see that each output neuron gets a BackpropDelta of -(desired value - actual value)

### The hidden layers
Loop from the neurons by the outputs to the input side of the network.

For each neuron, we check all of its outputs, for each output we calculate a delta value which is made up of:

DerivAF(neuron input) * synapse weight * BackpropDelta of the neuron the synapse was connected to.

Sum all of that neuron's deltas together to get that neuron's BackpropDelta.... and repeat for each neuron in the hidden layers. DerivAF is the derivative of the neuron's activation function, lets avoid the maths and suggest they are all out there on the net, nicely worked out for you.

### Calculate the synapse deltas
For each one of our samples, for each of our synapses we take the BackpropDelta of the output neuron and multiply it by input neuron output (the value feeding into the synapse). Add this to a list of synapse delta values for each synapse.

### Update the synapse weights
At last.... the good bit. For each synapse work out the average delta value (AvgDelta)

New weight = Old Weight - AvgDelta * LearningRate

So yes, you can see you can make faster progress with larger LearningRates, unfortunately, you can also miss the solution value you are looking for, so don't get too aggressive with LR.

### Do it again!
So that will give you 1 epoch of training... keep on looping. A better approach would be to calculate an error rate and loop until it is achieved or no meaningful change occurs. I might get to that if there is enough interest.
