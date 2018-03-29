# Blockchain Simulator

## Design

Each of these nodes continuously mines, or generates new blocks of data. A block consists of (import block features). In this simulation the data generated is arbitrary. Blocks are mined at a constant rate by (how does the difficulty work?). Once a new block is mined, it is added to a list of blocks, called the block chain, and the new block will need to be transmitted to the other blocks. Each node maintains its own block chain. (also important features of the block chain?)

To transmit a newly mined block TCP multicast is used. It is possible that two nodes may mine a block at the same time. Chain conflicts are handled by (how?).

**Nodes and Discovery**

The blockchain simulator consists of nodes that represent an individual processing unit across the network. Each node has a unique ID and heartbeat thread that broadcasts a heartbeat every few seconds. This heartbeat signal is used to discover new nodes and add them to the list of nodes called the node pool, and to determine which nodes are still in the network. Each node maintains its own node pool. All nodes in the network have discovery endpoints listening for heartbeats. A soft state timer is used to remove nodes from the node pool that have not sent out a heartbeat recently. When a heartbeat signal is detected, if that ID is not in the node pool it will be added to it, or if the ID is a known node it resets the timer.

**Data Input**

All nodes in the network listen on port 9999 for a TCP connection from a client outside of the network. This allows clients to submit ASCII to the blockchain using new line characters as the delimiter up to a maximum size of 65535 bytes.

When data is received it is sent using UDP on port 10000 to all discovered peers along with an attached timestamp. If the data-timestamp pair is unique then the node adds it to the queue and forwards it; otherwise, it discards it because it has already forwarded it.

**Data Output Requests**

All nodes also listen on port 9998 for a TCP connection from a client outside the network. Clients may provide an index for a block within the chain for an ASCII representation of the data in that block consisting of ASCII-timestamp pairs to be returned on the TCP stream.

**Mined Block Messages**

When a node mines a block it floods the block using UDP on port 10000 to all of its discovered peers. It is wrapped in an envelope with the message type to allow it to be distinguished from data input flooding. Data input flooding also has a distinct message ID. When a node receives a block from a peer it tries to add it to its chain. If it is a new block, it will flood it to all of its peers. If it isn't, it will be discarded. The total cost of the chain is sent along with the block so that the receiving node can determine if its coming from a higher cost chain that it should be mining from instead of its current chain.

**Chain Resolution**

When a node receives a block mined block message it looks at the cost of the chain the block came from. If it is greater than or equal to the cost of its current chain, then the chain resolution protocol begins. It creates a new floating chain which consists of the genesis block and the block it received with all the blocks between missing. It then establishes a TCP connection on port 10000 with the peer that sent the block and sends a ChainResolution message which gets the receiver to send back the block headers for all blocks in its chain. This excludes the block's binary data. The node then takes the resolution chain and consisting of only headers and combines it with the floating chain to create a chain that it can check its cost and validity. If it finds the peer wasn't lying about it chains cost because the chain hashes are valid, then it sends a request for all block indices that are missing their body data on the same TCP connection. The peer then sends length framed blocks back containing the body data for the peer. This body data is added to the chain until the floating chain is complete. Once it is complete, if the cost is still greater, then the current chain is swapped out with the newly built chain.

All TCP messages on port 10000 use length framing where the message is prefixed by its length to allow the receiver to extrapolate message boundaries from the TCP stream.

**The miner, chain, and blocks**



## Environment

Describe the software environment in which the implementation was carried out

### Language

The project was implemented in python (what version?). Python was used for a number of reasons. Firstly the language was familiar among group members. Secondly, there are already numerous libraries available such as the hashing library and . Lastly, this language offered cross-platform support.

Python was used because of its ease of use with network communication and familiarity among group members.

### Docker

Docker is a tool. Docker allows us to do 2 important things:
1. Run it on any Linux, MacOS, or Windows computer without having to worry about differences in installed python versions and packages
2. Run a virtual network and multiple nodes on a single machine to scale up and down the number of peers in the blockchain without having to have access to and use multiple physical machines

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
kts135: code
