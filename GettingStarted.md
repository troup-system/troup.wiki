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
We run node-A first:

```bash
python -m troup --node node-A
```
We can see the node output in the terminal:

```
$ python -m troup --node node-A
INFO:Node(node-A):Node node-A started
INFO:AsyncIOWebSocketServer:Server stared on ('0.0.0.0', 7000)
INFO:Node(node-A):stats tracking ON
```


Then we add the second node - node-B:

```bash
python -m troup --node node-B --port 7001 --neighbours node-A:ws://localhost:7000
```
We specify the neighbour using the --neighbours command line argument. The format of the value is:
```
<node-name>:<node-endpoint>
```
After running the node-B, we san see that the node-A will notify that a new node has joined the system:

```
...
INFO:root:Node node-B has joined
```

Then we run the third node (node-C):

```bash
python -m troup --node node-C --port 7002 --neighbours node-B:ws://localhost:7001
```

After a while, all of the nodes will know of each other (node-A will tell that node-B and node-C have joined, node-B will tell that node-C has joined and already knows about A, and node-C will tell that it learned about node-A):
![Nodes Synchonizing](https://raw.githubusercontent.com/wiki/troup-system/troup/images/troup-nodes-sync.png)

