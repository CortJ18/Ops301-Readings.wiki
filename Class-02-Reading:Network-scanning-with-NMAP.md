 This reading is crucial in helping us breakdown what is happening at the different layers of the OSI model more specifically the transport layer.

1. What is a port? Describe it with an analogy that would help a family member understand.
    * A port is like the door to your house. It can be left open and unlocked for everyone to 
     come in, it can also be closed because you are busy taking care of someone else at the 
     moment, or it can be closed and locked and not listening for anybody who could be 
     knocking.

1. What does a port scanner send to a port to check the current status?
    * A port scanner sends a packet of network data to the port and awaits a response or no 
     response to determine whether a port is open, closed, or blocked.

1. When a port scanner sends a request to connect, what are the three possible responses? Describe them.
    * Open - The computer port responds and asks what it can do for you.
    * Closed - The computer responds by saying that the port is in use or can not be reached 
               at this time.
    * Blocked - The computer doesn't even respond.
1. What is the difference between TCP and UDP
    * TCP protocol is the transport protocol about securing a connection equipped with error 
      handling and organizing packets and assuring delivery through the 3-way handshake.

    * UDP protocol doesn't have error handling but is a lot faster great for video streaming 
      but it just sends the data and if the packet is missed it is just lost forever.

1. List and describe the ports used for the following:
    * Telnet - Used for gaining console access, uses TCP port 23 but it doesn't use encryption 
               when sending information over the network making it insecure.

    * SSH - Secure shell uses TCP port 22 similar to telnet but information sent over the 
            network is encrypted making it more secure.
 
    * DNS - Domain Name System used to convert the names of the websites you type into your 
            web browser into IP addresses that the computer needs to go find. It mostly uses 
            UDP protocols on port 53 but in some cases, it also uses the same port but uses 
            TCP protocol instead.

    * SMTP - Simple mail transfer protocol a server-to-server service to send emails across 
             the internet. Uses TCP port 25 for plain-text emails but most people use an 
             encrypted form of SMTP with TLS that uses TCP port 587.

    * HTTP - Hypertext Transfer Protocol is used when communicating with web servers. It uses 
             port 80. It also does not encrypt information.

    * HTTPS - Hypertext Transfer Protocol Secure communicates over port 443 and is encrypted 
              with SSL originally but newer servers use TLS.

    * RDP - Remote Desktop Protocol communicates over port 3389 and is used for gaining full 
            control over another computer over the network.

    * Ping - Ping doesn't use specific ports because it lies at a lower level of the OSI model 
             it doesn't use port numbers it is just routed with IP addresses. It is used to 
             test connectivity to the WAN or other devices on the network.