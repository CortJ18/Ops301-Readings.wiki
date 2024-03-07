This topic is crucial in regard to what we are learning because understanding the OSI model and how to use Wireshark will give us the fundamental tools and understanding we need to continue our journey in the cyber industry.

1. What does “OSI” stand for?
    * Open Systems Interconnection

1. List the 7 layers of the OSI model and what each one is responsible for.
    * Application- Allows applications to access the network and displays the received 
                   information to the end user

    * Presentation- Responsible for formatting, encrypting, decrypting, and translating data

    * Session-  "responsible for the establishment of connection, maintenance of sessions, and 
                authentication, and also ensures security"
    
    * Transport- Responsible for end-to-end delivery of the complete message and provides 
                 acknowledgment of the transmission and verifies the data is correct

    * Network- Works to transmit data from one host to another on a different network and 
               takes care of the routing of packets

    * Data link- Responsible for node-to-node delivery of the message. It also divides bits 
                 into frames

    * Physical- Transmits individual bits from one node to the other and converts electrical 
                signals into bits and sends them to the data link layer

1. Distinguish which layers are the “hardware layers”, and which layers are the “software 
   layers”. What does that even mean?

    * The first three layers are considered hardware layers because they include some type of 
      physical hardware.

    * The last four layers are considered software because they no longer require physical 
      hardware to run. It is based on software and protocols to run

1. How can the OSI model be used in troubleshooting?
    * It is helpful when troubleshooting because it is easier to recognize at what layer 
     things went wrong since they all have fixed functions.

1. What is Wireshark?
    * "A network protocol analyzer or application that captures packets from a network 
      connection."

1. What is a packet?
    * A unit of data being transmitted over a network.

1. What 3 high-level things does Wireshark accomplish? How could these be used for nefarious 
   purposes? For benevolent purposes?
    * It does Packet Capture, Packet Analysis, Network Troubleshooting
    * It could be used by attackers for Packet sniffing, Network Reconnaissance, Traffic 
      Manipulation
    * It can be used properly for network monitoring, troubleshooting, security analysis
## Things I would like to know more about
   VPN tunneling