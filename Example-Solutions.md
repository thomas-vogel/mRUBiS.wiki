# Example Solutions
We provide example solutions of adaptation engines for self-healing and self-optimizing mRUBiS. These solutions can be obtained as Eclipse examples.

In Eclipse: File > New > Example. This opens the following dialog where the examples can be obtained as Eclipse projects.

![Example Solutions](./figs/NewExample.png "New Example")

The _mRUBiS Self-Healing Example_ contains three different adaptation engines:

 1. A monolithic state-based feedback loop that processes the CompArch model in batch mode to realize self-adaptation.
 2. A state-based feedback loop decomposed into the four MAPE activities that analyze the CompArch model in batch mode and that use annotations in the model to exchange knowledge with each other to realize self-adaptation.
 3. An event-based feedback loop that use event-condition-action rules to process the CompArch model and to realize self-adaptation.

The _mRUBiS Self-Optimization Example_ contains one adaptation engine:

 1. An event-based feedback loop that is decomposed into four MAPE activities that analyze the CompArch model based on change events and that use annotations in the model to exchange knowledge with each other to realize self-adaptation.
