# Disaster Area Network
A disaster area network (DAN) is a hetreogenous wireless mesh network that utilizes the LoRa modulation scheme for point-to-point or point-to-multipoint connections between nodes. The following document describes the Layer 2 protocol developed for use on DANs.

## Physical properties 
LoRa refers to a proprietary modulation scheme developed by Semtech. For more info, the physical modulation was reverse engineered by Matt Knight, https://www.link-labs.com/blog/what-is-lora. The modulation scheme should not be confused with LoRaWAN, the protocol stack for the Things Network, https://www.link-labs.com/blog/what-is-lorawan.

## Layer 2 protocol
There are a few network stacks already being devleoped for LoRa-based networks,
* [Things Network](https://github.com/thethingsnetwork) - star topology, mostly for sensor networks
* [Reticulum](https://github.com/markqvist/Reticulum) - pre-alpha, may be capabale of ad-hoc style meshing, physical layer agnostic
* 6LoWPAN (needs reference, link to doc) - IPv6 network stack for low power wireless personal area networks

# Desired capabilities 
Implement a network stack for DANs that is capable of,
* Communication between any two nodes on DAN via LoRa, without the need for a server or gateway.
* Intelligent routing of packets on DAN, with loop-avoidance  
* Minimal design that could be easily reimplenmented on many devices (e.g. Arduino microcontrollers, OpenWrt routers, Linux computers)

# Limitations
* LoRa packets can only be 256 bytes (according to the official documentation https://www.semtech.com/products/wireless-rf/lora-transceivers/SX1276). 
* LoRa devices operate at 915 MHz, in North America. This is in the 33cm ISM band (902-928MHz), it does not require license to use and allows retransmission of packets and encryption of messages, https://www.itu.int/net/ITU-R/terrestrial/faq/index.html#g013.

# Addressing
There are two possible was of looking at addressing on a DAN.

1. single node addressing
2. multicast addressing

Single node addressing implies that messages are sent with a single destination address, to begin we will use the disaster radio nodes MAC address. 
This should be uniquie across the network. We plan to implement encryption eventually, so nodes (or users) may be identified by a public key.

Multicast addressing implies that messages are sent with multiple destinations, these destinations will have a shared multicast address,
that will look like a MAC address. Essentially, nodes could subscribe to a channel by accepting messages for a specific address. This may assume prior knowledge of a multicast feed, though we may choose to implement some form of discovery eventually.

# Routing 
Currently, devices on a disaster radio network only have a single radio tranciever (though we plan on adding another). This means that every routing decision comes down to a single question,
Should the node retransmit a message or not? This decision is based on a few of conditions.

# Routing Table
Each nodes routing table consists of the addresses that can be reached through that node, the number of hops to each address, and the quality of the link.


**below are old notes regarding early ideas of a disaster radio protocol**

This page describes the way disaster radio publish messages.

# Definitions 

1. disaster feeds are a tuple of (id, public key).
2. disaster node is publicly identified by id, public key


# Header
7 bits protocol version | 33 bits CRC32 | 64 bytes signature | 128 bits disaster relay node id | 128 bits feed id | 2 bytes hop count | 1 bytes data encoder

total header size 104 bytes 

Leaves 256 - 104 = 152 bytes to play with. 140 bytes + 12 bytes data header. 

# Data Header
1 byte data header version | 1 byte message type | 10 empty

12 bytes

# Sequence 

## Announce
1. node start and announces (message type, in data header) public key (<= 140 bytes) signature  
2. other node receives the announce message, puts the feed (id, public key) into a lookup table

## Subscribe
1. at some point, node A learns about feed X (e.g. from connecting client)
2. node A sends subscribe message (message type), id of feed X, id of source node A 
3. all nodes that relay the subscribe message, save triple (node A id, feed X id, minimum hop count), increment hop count, broadcast message

## Unsubscribe
1. node A send unsubscribe message
2. all nodes that relay the unsubscribe message, delete triple with (node A id, feed X id, hop count)
 
## Publish to feed
1. node A published message "hi" to feed X by creating a message and broadcasting it
2. all nodes that relay the message, update hop count in triple (node A id, feed X id) 
3. (todo add description) 
