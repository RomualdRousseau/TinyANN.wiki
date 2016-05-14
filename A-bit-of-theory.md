From Wikipedia, an Artificial Neuronal Network (ANN) is:

> “In machine learning and cognitive science, artificial neural networks (ANNs) are a family of models inspired by biological neural networks (the central nervous systems of animals, in particular the brain) which are used to estimate or approximate functions that can depend on a large number of inputs and are generally unknown. Artificial neural networks are generally presented as systems of interconnected "neurons" which exchange messages between each other. The connections have numeric weights that can be tuned based on experience, making neural nets adaptive to inputs and capable of learning.”

Please refer to this articles that give a good overview of what is Artificial Neural Network:

* [http://www.willamette.edu/~gorr/classes/cs449/intro.html](http://www.willamette.edu/~gorr/classes/cs449/intro.html)
* [http://www.doc.ic.ac.uk/~nd/surprise_96/journal/vol4/cs11/report.html](http://www.doc.ic.ac.uk/~nd/surprise_96/journal/vol4/cs11/report.html)

There is numerous models to build an ANN. Basically artificial neurons are little devices that function like a pump. When their input reach a certain level or potential threshold, they fire a message from their output to the neurons connected to them. The neurons are connected through axons/connections with a given weight. The value of the weight of each axon is computed through a training process. It is this weight that makes ANN able to self-learning.

One model is to define a neuron as following:

![neuronal_network_ex1](https://github.com/RomualdRousseau/TinyANN/blob/master/Instructable/images/neuronal_network_ex1.png)

If a neuron receives inputs (y1, y2 … yn) from n input neurons, the neurons will first sum up the inputs multiplied by the weight of each axons:

                                        Y1W1 + Y2W2 + Y3W3 + ... > T

If this sum is greater than a potential threshold T, the neuron is activated and will pass this sum to a transfer function f. This function will then calculate a new output than will become the input of other neurons.

![neuronal_network_ex2](https://github.com/RomualdRousseau/TinyANN/blob/master/Instructable/images/neuronal_network_ex2.png)

This propagation will continue until to reach neurons without output connections.

Usually we distinguish 3 types of neurons:

·         Input neuron: A neuron that receive their input directly from a sensor, a typical “analogRead” on Arduino.
·         Hidden neuron: A neuron that transfer information
·         Output neuron: A neuron that send their output directly to an actuor, a typical “analogWrite” on Arduino.

For a given number of neurons (input, hidden and output), we can connect them through all possible connections, creating an ANN:

![neuronal_network_ex3](https://github.com/RomualdRousseau/TinyANN/blob/master/Instructable/images/neuronal_network_ex3.png)

Ok, but why such thing can learn and produce a result?

Without going to deep in the math, the connection, the transfer function and potential threshold can be fixed. Then only weights between neurons need to be determined to solve a problem.

When we train an ANN, we provide the output for a given known input. By using some algorithms (Back Propagation is the most usual), we can calculate the variation of the weight based on the delta (mean square error) between the actual output and the provided output. These variations can be used to adjust the weights of each axon. More you give known output for given known input, more the neural network adjust the weights to give the correct output. The great result is an unknown input but similar to the one trained will trigger an output that is predicted and correct.

For example, if you train your ANN to recognize the letter scripted “t”, then an input of any “t” shaped drawing will be recognized as a “t”.

The other great result of ANN, if you have one ANN to recognize red objects and one to recognized the letter “t” then by adding the 2 ANN together, you have a new ANN that will recognize red ”t”. This property is used in deep learning. The process of recognition is sliced in different layers of specialized ANNs. By adding all this layer, you get an ANN who recognize very complex information.