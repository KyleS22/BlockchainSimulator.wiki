# Blockchain Simulator

## Design

**Nodes and Discovery**

The block chain simulator consists of nodes that represent an individual processing unit across the network. Each node has a unique ID and heartbeat thread that broadcasts a heartbeat every few seconds. This heartbeat signal is used to discover new nodes and add them to the list of nodes called the node pool, and to determine which nodes are still in the network. Each node is responsible for maintaining its own node pool. 

All nodes in the network have discovery endpoints listening for heartbeats. A soft state timer is used to remove nodes from the node pool that have not sent out a heartbeat recently. When a heartbeat signal is detected, if that ID is not in the node pool it will be added to it, or if the ID is a known node it resets the timer.

**The miner, chain, and blocks**

Each node continuously mines, or generates new blocks of data. A block consists of (import block features). Blocks are mined at a constant rate by adjusting the difficulty to calculate the hash of the next block. 

Once a new block is mined, it is added to a list of blocks, called the block chain, and the new block will need to be transmitted to the other nodes. While each node maintains its own block chain, every node should have the same block chain because of the communication of blocks.

To transmit a newly mined block TCP multicast is used. It is possible that two nodes may mine a block at the same time. Chain conflicts are handled by (how?).

**Data Input**

All nodes listen on port 9999 for a TCP connection for a client connection from outside of the network. This connection allows clients to send data to be stored in the block chain. Data is delimited with a new line character and has a maximum size of 65535 bytes.

After data is received from a client, it is forwarded on port 10000 using UDP to all discovered nodes. A timestamp is added to the data to prevent this message from being passed along infinitely. When a message is received the node checks to see if the data-timestamp pair is unique to the node. If the message is unique, it is forwarded otherwise it is discarded.

**Data Output Requests**

All nodes also listen on port 9998 for a TCP connection for a client connection from outside of the network. This allows for clients to request for data from the block chain. Clients provide an index for which block they would like receive the data and timestamp from.

**Mined Block Messages**

When a node successfully mines a block, it sends the block using UDP on port 10000 to all discovered nodes. The block data is wrapped in an envelope, which will allow it to be distinguished from client input data which is forwarded on the same port. When a node receives a block it attempts to add it to the block chain. 

When a node mines a block it floods the block using UDP on port 10000 to all of its discovered peers. It is wrapped in an envelope with the message type to allow it to be distinguished from data input flooding. Data input flooding also has a distinct message ID. When a node receives a block from a peer it tries to add it to its chain. If it is a new block, it will flood it to all of its peers. If it isn't, it will be discarded. The total cost of the chain is sent along with the block so that the receiving node can determine if its coming from a higher cost chain that it should be mining from instead of its current chain.

**Chain Resolution**

When a node receives a block, 

When a node receives a block mined block message it looks at the cost of the chain the block came from. If it is greater than or equal to the cost of its current chain, then the chain resolution protocol begins. It creates a new floating chain which consists of the genesis block and the block it received with all the blocks between missing. It then establishes a TCP connection on port 10000 with the peer that sent the block and sends a ChainResolution message which gets the receiver to send back the block headers for all blocks in its chain. This excludes the block's binary data. The node then takes the resolution chain and consisting of only headers and combines it with the floating chain to create a chain that it can check its cost and validity. If it finds the peer wasn't lying about it chains cost because the chain hashes are valid, then it sends a request for all block indices that are missing their body data on the same TCP connection. The peer then sends length framed blocks back containing the body data for the peer. This body data is added to the chain until the floating chain is complete. Once it is complete, if the cost is still greater, then the current chain is swapped out with the newly built chain.

All TCP messages on port 10000 use length framing where the message is prefixed by its length to allow the receiver to extrapolate message boundaries from the TCP stream.

## Environment

### Language

The project was implemented in Python 3.7. Python was used for a number of reasons. The language was familiar among group members which would help the project progress quickly. Python has numerous libraries available, such as the library used for hashing, which would help save development time. Lastly, this language offered cross-platform support for the group members.

### Docker

Docker is a tool that operates on the idea of containers or running multiple applications on a single host. This allows the project to be ran on a single machine with the ability to scale the number of nodes in the block chain without needing multiple physical machines. Docker also allows the project to be ran on different operating systems without having to worry about consistency with python versions and packages. 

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

amk564: code
dmp452: documentation
kts135: code
