![gecostacklogo](https://media.licdn.com/media/AAEAAQAAAAAAAALQAAAAJDI3NjViNjAxLTA5NDItNGJkMi05ZThlLThmM2VlODkyMmQwZA.png)

# Aimed for Online Games

**GecoNet** is an Open Source/Free Software cross-platform complete transport protocol stack 
similar to TCP and Reliable-UDP. It is implemented in the user space with raw sockets and/or udp sockets(setup by users).
However, it is generic and may supersede TCP and Reliable-UDP in other applications as well.
building upon RFC-4960 standards and currently supports Windows, Linux and Mac.  

**GecoNet** is not a simple rebranding of RFC4960-SCTP-PROTOCOL, but rather incorporates already
in its initial version several bug- and security fixes as well as new features to make it 
more suitable for games developments:
  - Packetization Layer Path MTU Discovery, 
  - Reliable-Sequenced, Reliable-unordered, Unreliable-Sequenced and Unreliable-Unordered
  - Load sharing between multi-connections from a single client host
  - Non-renegable selective ack
  - Build-in secured transmission
  - Better congestion control windows for overgrowth during changeover 
  - Quick Failover Algorithm


## Core Features
- **Secured connection pharse and encryption of messages**   
fast encrrption and compression of application messages.  
Secured connection based on key-exchange.  
key exchange methods (RAS & DH).  
encrption methods (DES_CBC, 3DES_CBC, ASE128,AES192).  
Hash methods (MD5, SHA-1).

- **(De)compression for game messages**  
since game packets often have small repeated blocks of data (IP packets, game messages hdr etc...),  
LZF3.6 (http://oldhome.schmorp.de/marc/liblzf.html) will be used in client-server model(config by users)  
as (de)compression method(formular:Time=1/Ratio+ActualBandwidth*(1/DecompressVelocity+1/CompressVelocity).    
Therefore, LZF3.6 is best option to achieve highest network throughput when bandwidth < 133 Mbps  
(the bandwidth most game clients have).

- **Multiple levels of message reliability**    
reliable and order, reliable and out-of-order, 
unreliable and order, unliable and out-of-order

- **Congestion avoidance**   
simlar but enhanced functionality as in TCP to avoid congestion with quicker slow-start-pharse

- **Multiple Transfer Channels**    
Support for more than one logical transfer channels of application messages.

- **Message-oriented**   
Preservation of apllication message boundaries.

- **Multihoming for network redundancy**  
use of multiple IP addresses per connection to allow transmission  
of data chunks through different network paths with highest pmtu

- **Fragmentation and PMTU**  
Detection of path MTU impelmented based on RFC 4821 - Packetization  
Layer Path MTU Discovery (https://www.ietf.org/rfc/rfc4821.txt).  
Fragmentation of user data to fit best into the highest pmtu

- **Error correction**  
Error-free, non-duplicated and non-corrupted data transfer