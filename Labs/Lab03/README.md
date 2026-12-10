# Neural information processing

I sent the same two pulses through a simulated spiking network and a network with an artificial activation function. I changed when the pulses arrived and whether the output fed back into the next step.

## What I learned

With overlapping inputs, the artificial feedforward output reached 2. With the inputs separated, it reached 1. Adding feedback produced a tail after the inputs stopped. I expected feedback to change the biological simulation too, but the return signal arrived during the neuron's recovery period. Trying a longer delay would help test that explanation.

## Run it

Open the notebook in Jupyter with Python 3, NumPy and Matplotlib. Run all cells in order. The PDF explains the plots and connects the timing experiment to obstacle sensors on a robot.

[neurons.ipynb](neurons.ipynb) · [analysis.pdf](analysis.pdf)
