# Exploring spiking neurons

## Question

What changes the point at which a neuron starts firing, and what changes how often it fires once it starts?

## Approach

I modeled a leaky integrate-and-fire neuron in Wolfram Language. I swept the injected current, threshold and time constant, then replaced the steady pulse with a sine wave. Open the notebook in Mathematica and evaluate its input cells from top to bottom to use the sliders. The PDF includes plots and numerical checks.

## Results

On my 1 nA grid, a 15 nA pulse approached the threshold and a 16 nA pulse crossed it. At 35 nA, the 10 ms model produced 50 spikes while the 40 ms model produced 12. Both began firing at the same current on this grid. Changing the time constant affected how fast the voltage rose after each reset. The sweep made that distinction easier to see than a single trace.

[spiking-neurons.nb](spiking-neurons.nb) · [spiking-neurons.pdf](spiking-neurons.pdf)
