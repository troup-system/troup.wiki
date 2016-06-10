# Installation
You can install troup with pip:

```bash
pip install troup
```

It requires Python 3.5 or later. 

To confirm that you have installed it properly, run:

```bash
python -m troup --help
```
You should see a help message displayed.

# Run a troup node

You can easily run a troupe node. Once installed, you can run it with:

```bash
python -m troup --node node-0
```

You will see output telling you that the node has started and on which port it accepts connections.

# Run mulptile nodes

The base idea behind troup is to be able to run a node on every machine in your home grid. When adding a new machine to the grid, you need only to start troup node on it, and the system will become aware of it.

Currently, autodiscovery is not available, so when running a new node, you must specify at least one alive neighbour, so it can communicate to it and become a part of the system.

Let's assume we want to have 3 nodes: node-A, node-B and node-C. 
We first run node-A:

```bash
python -m troup --node node-A
```