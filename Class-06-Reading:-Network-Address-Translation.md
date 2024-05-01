NAT is an integral piece of the puzzle when it comes to routing. Without we would have run out of IP addresses already. It also provides a layer of security in the sense of separating my internal network and devices within it from external networks.

1. What is the main purpose for implementing NAT on a network?
    * The main purpose of implementing NAT is to conserve public IP addresses. It also provides a layer of security by not directly exposing 
      internal devices to external networks.

1. At what layer of the OSI model does NAT happen?
    * NAT happens in the Network Layer (Layer 3).

1. What happens to packets when NAT runs out of addresses in the pool of available IPs?
    * They are dropped and an ICMP packet saying the host is unreachable is sent to the destination.

1. What disadvantage does using NAT pose for routers?
    * Compicates tunneling with IPsec.
    * The router because of NAT is forced to tamper with port numbers.
    * Translation causes path-switching delays. 