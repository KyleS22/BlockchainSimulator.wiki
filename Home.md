### Blockchain Simulator

## Design

Describe the design

The blockchain simulator consists of nodes that represent an individual processing unit across the network. A node consists of (import node components such as id?). On creation of a new node, the node sends out a UDP broadcast so that it can be discovered by other nodes. Newly discovered nodes are added to a node pool, that each node maintains on their own. Nodes occasionally send out another UDP broadcast, called a heartbeat, to inform the node pool that the node still exists. If a node does not receive a heartbeat in enough time that node is removed from the node pool.

Each of these nodes continuously mines, or generates new blocks of data. A block consists of (import block features). In this simulation the data generated is arbitrary. Blocks are mined at a constant rate by (how does the difficulty work?). Once a new block is mined, it is added to a list of blocks, called the block chain, and the new block will need to be transmitted to the other blocks. Each node maintains its own block chain. (also important features of the block chain?)

To transmit a newly mined block TCP multicast is used. It is possible that two nodes may mine a block at the same time. Chain conflicts are handled by (how?).

## Environment

Describe the software environment in which the implementation was carried out

# Language

The project was implemented in python (what version?). Python was used because of its ease of use with network communication and familiarity among group members.

# Docker

Docker is a tool.

Kubernetes?

## Testing Results

Report on any measurements or simulation results you have obtained

Generation of blocks
Discovery of a new node
Sending blocks between nodes
Sending entire chain

## Evaluation

Evaluate the success of your project

Include any learning obstacles or insights that took place

## Group Member Contributions

Describe what each member of the group contributed

amk564: code
dmp452: documentation
kts135: code, commenting?
