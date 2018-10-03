# Disaster Area Network
A disaster area network (DAN) is a hetreogenous wireless mesh network that utilizes the LoRa modulation scheme for point-to-point or point-to-multipoint connections between nodes. The following document describes the Layer 2 protocol developed for use on DANs.

## Physical properties 
LoRa refers to a proprietary modulation scheme developed by Semtech. For more info, the physical modulation was reverse engineered by Matt Knight, https://www.link-labs.com/blog/what-is-lora. The modulation scheme should not be confused with LoRaWAN, the protocol stack for the Things Network, https://www.link-labs.com/blog/what-is-lorawan.

## Layer 2 protocol
There are a few network stacks already being devleoped for LoRa-based networks,
* [Things Network](https://github.com/thethingsnetwork) - star topology, mostly for sensor networks
* [Reticulum](https://github.com/markqvist/Reticulum) - pre-alpha, may be capabale of ad-hoc style meshing, physical layer agnostic
* [6LoWPAN](https://github.com/sudomesh/disaster-radio/blob/master/research/swry013.pdf) - IPv6 network stack for low power wireless personal area networks
* [IEEE 802.15.4e](http://ieee802.org/15/pub/TG4e.html) - MAC amendement to IEEE standard for wireless personal area networks (WPANs)

# DAN stack
## Desired capabilities 
Implement a network stack for DANs that is capable of,
* Communication between any two nodes on a DAN via LoRa, without the need for a server or gateway.
* Intelligent routing of packets on a DAN, with loop-avoidance  
* Minimal design that could be easily reimplemented on many devices (e.g. Arduino microcontrollers, OpenWrt routers, Linux computers)

## Challenges and limitations
* LoRa packets can only be 256 bytes (due to FIFO buffer size, see official documentation https://www.semtech.com/products/wireless-rf/lora-transceivers/SX1276). 
* LoRa devices operate at 915 MHz, in North America. This is in the 33cm ISM band (902-928MHz), it does not require license to use and allows retransmission of packets and encryption of messages, https://www.itu.int/net/ITU-R/terrestrial/faq/index.html#g013.

## Addressing
There are two possible ways of looking at addressing on a DAN.

1. single node addressing
2. multicast addressing

Single node addressing implies that messages are sent with a single destination address, to begin we will use the MAC address of the nodes WiFi interface as its address. 
This should be uniquie across the network. We plan to implement encryption eventually, so nodes (or users) may be identified by a public key.

Multicast addressing implies that messages are sent with multiple destinations, these destinations will have a shared multicast address,
that will look like a MAC address. Essentially, nodes could subscribe to a channel by accepting messages for a specific address. This may assume prior knowledge of a multicast feed, though we may choose to implement some form of discovery eventually.

## Packet Structure
Semetech's specifications for LoRa tranceivers include a header (set explicit or implicit). When set in explicit mode, a header will be sent that contains the payload's length, coding rate, and the presence of a CRC, (link to RFM doc) https://revspace.nl/DecodingLora  
This should mean we do not need to implement these features in our header, though it may be prefereable to handle them on our own eventually.  

Currently, we are using an explicit header, the payload is divided as follows,  

Byte 1 | Byte 2 - 8 | Byte 9 - 13 | Byte 14 - 17 | Byte 18 - 22 | Byte 23 | Byte 24 | Byte 25 - 256
-------|------------|-------------|--------------|--------------|---------|---------|---------------
TTL    | src address | dest address | src client ID | dest client ID | sequence number | type of message | data

TTL - time to live, number of hops allowed before message is discarded by a node  
source address - MAC (or MAC-like) address of node that originated the message  
destination address - MAC (or MAC-like) address of intended destination node   
source client ID - a unique identifier of web socket client or the system (last 4 bytes of MAC?)
destination client ID - a unique identifier of intended recipient (0xFF for any recipient).
sequence number - utility byte reserved for services or applications (e.g. handle larger data, perform error checking, generate metrics)  
type of message - utility byte describes content of payload and intended service or application (e.g. chat, maps, routing, etc)  
data - content of message to be interpreted by application layer  

An optional CRC may be included at the end of the payload (it's unclear how or when this is checked).

# Routing 
Devices on a DAN are assumed to only have a single radio transceiver (though we plan on adding support for two). This means that every routing decision comes down to a single question,
Should the node retransmit a message or not? This decision is based on a few of conditions,

1. Is the destination address in the node's routing table?
2. Is the quality of the link adequate (tunable cutoff)?
3. Has the packet exceed it's time to live?
4. Has the node exceeded it's duty cycle (transmitted too much)?

DAN routing is managed by two tables that will answer two questions,
* the neighbor table - who's around me?
* the routing table - who's around who's around me...etc.

## Neighbor Table
A neighbor table is generated by both regular messages (i.e. chat, map, etc) and hello messages. When a regular message has not been sent after a specified timeout period, a hello packet will be sent to ensure .

neighbor address - MAC (or MAC-like) address of end point of route   
quality of link - a metric based on the latest message from neighbor node    

## Routing Table
A routing table entry on a disaster radio node looks like,  
6 bytes destination address |  6 byte next hop address | 1 byte hops from destination address | 1 byte quality of link  

destination address - MAC (or MAC-like) address of end point of route   
next hop address - MAC (or MAC-like) address through which end point maybe reached   
hops from destination address - number of hops from end point  
quality of link - a metric based recent messages from destination node 

Neighbor table entries are routing entries where the destination and next hop are the same and the number of hops is know to be one (zero hops being the localhost). A separate neighbor table is kept to save memory and to help build the routing table.

The routing table is generated by nodes advertising their routes to their neighbors. The advertising of routes requires larger packets to be transmitted and will therefore be sent less often than hello packets.

## Metric calculation
In order to avoid over using air space (exceeding duty cycle), the routing protocol should be (at least partially) built into normal packet structure. This way every packet can be used to update the routing table and route metrics. If a node reaches a timeout period, based on acceptable duty cycle, without transmitting it should transmit a "hello, I'm alive" packet, so other nodes do not drop it from their routing table.

Routing metrics are calulated from three variables, 
* packet success 
* received signal strength indication (RSSI)
* signal-to-noise ratio (SNR)

These three variables are weighted, summed, and normalized to a value out of 255 which signifies the quality of the link.

Packet success is calculated from the sequence number in the header of packets, if a node misses a packet from neighbor, th packet success value is decreased, implying a less reliable link. RSSI and SNR are collected by the LoRa transceiver as meta-data attached to the packet and may be used to maintain a link even with high packet loss.
