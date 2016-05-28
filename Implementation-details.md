To implement an ANN, we need a network of neurons connected to our sensors and motors:

![neuronal_network](https://github.com/RomualdRousseau/TinyANN/blob/master/Instructable/images/neuronal_network.png)

The down triangles are input neurons. The up triangles are output neurons. The parallelograms are hidden neurons.

We need a transfer function. I used a PID function. I like this function because it gives neurons the possibility to integrate and differentiate information as well as a linear behavior (typical neuron behavior). If you don’t know what is a PID function please refer to this link:

[https://en.wikipedia.org/wiki/PID_controller](https://en.wikipedia.org/wiki/PID_controller)

The PID function has been implemented as a library. This function is very useful in robotic when you want balance a machine given sensor inputs (Copter, self-balancing machine …) I implemented this library with few goodies to correct PID raw implementation; bound the integration, minimize integration errors, and a mechanism to stabilize the PID when the input is discontinuous. I also implemented a very basic auto tuner to calibrate the PID functions. This auto tuner suppose the input to be “clean” by using some low pass filter. If you have a look to the input neurons, you can see a low pass filter around all the “analogRead”:

    m_val = (m_val * 3 + analogRead(m_pin)) / 4; // low pass filter

Our neurons will force the motors to move in order to balance the sensors; a perfect behavior for a moving machine.

Finally, we need to define our weights. Normally the weights are unknown and should be calculated through learning processes. ATTINY doesn’t have that power. An external computer can be used to feed the network with the weights. It is my next project.

For now, let build the weights manually. In this case it is not too hard. First we need to define several behaviors:

* Behavior 1: Go forward and stop when encountered an obstacle in front of
* Behavior 2: Turn left or right to avoid an obstacle on the side
* Behavior 3: Escape if the robot is stuck (stop)

You will find in the sketch several configuration to test each of these behaviors; just comment/uncomment the behavior you want to experiment in config.h

Behavior 1: Go forward and stop when encountered an obstacle in front of

    #if defined(DEBUG_FRONT_SENSOR) // Front network
    int w1 = 1;
    int w2 = 0;
    int w3 = 0;
    int w4 = 1;
    int w5 = 0;
    int w6 = 0;
    int w7 = 1;
    int w8 = 0;
    int w9 = 0;

When the front sensor detect nothing (output is 1), let have the 2 motors run forward (output is 1).

Behavior 2: Turn left or right to avoid an obstacle on the side

    #elif defined(DEBUG_SIDE_SENSOR) // Side network
    int w1 = 0;
    int w2 = 1;
    int w3 = 0;
    int w4 = 0;
    int w5 = 1;
    int w6 = 0;
    int w7 = 0;
    int w8 = -1;
    int w9 = 0;
When the side sensors detect something (output is 1), let have the 2 motors run in inverse directions (output is 1 and -1).

Behavior 3: Escape if the robot is stuck (stop)

    #elif defined(DEBUG_RANDOM_SENSOR) // Random network
    int w1 = 0;
    int w2 = 0;
    int w3 = -1;
    int w4 = 0;
    int w5 = 0;
    int w6 = -2;
    int w7 = 0;
    int w8 = 0;
    int w9 = 2;

When the robot is stopped (i.e. contrary of the front behavior so -1), let have the 2 motors run in inverse directions (output is 2 and -2) but overriding any other weights (2 > 1).

Let sum up:

    #else // Sum all networks (Front + Side + Random)
    int w1 = 1;
    int w2 = 1;
    int w3 = -1;
    int w4 = 1;
    int w5 = 1;
    int w6 = -2;
    int w7 = 1;
    int w8 = -1;
    int w9 = 2;

And then build our network:

    int x1 = frontSensor.fire();
    int x2 = sideSensor.fire();
    int x3 = frontController.fire(w1 * x1);
    int x4 = sideController.fire(w2 * x2);
    int x5 = escapeController.fire(w3 * x3);
    motor_R.fire(w4 * x3 + w5 * x4 + w6 * x5);
    motor_L.fire(w7 * x3 + w8 * x4 + w9 * x5);
 
You should recognize the weighted sum forwarded from one neuron to other neurons.