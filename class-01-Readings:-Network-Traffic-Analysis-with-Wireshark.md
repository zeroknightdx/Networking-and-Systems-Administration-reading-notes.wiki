1. What does “OSI” stand for?
* Open Systems Interconnectio
1. List the 7 layers of the OSI model and what each one is responsible for.
* Application=	Home of the protocols and services that comprise an application
* Presentation=	Makes sure that the information is presented in a format that the device can understand
* Session=	Manages connections and terminations between connected computers
* Transport=	Manages data transfers and checks transmitted data is the same as received data
* Network=	Addresses data and delivers in between networks
* Data link=	Transfers data across network media
* Physical=	Provides the physical connection between devices
1. Distinguish which layers are the “hardware layers”, and which layers are the “software layers”. What does that even mean?
* These layers collectively represent the journey of data through the physical components of a system as it is processed. 
* The Physical layer (layer 1) deals with the transmission of raw data bits across a communications medium. 
* The Data Link layer (layer 2) is responsible for transferring data across network media and ensuring error-free transmission between adjacent network nodes. 
* The Network layer (layer 3) addresses data and delivers it between networks
1. How can the OSI model be used in troubleshooting?
* By identifying the layer at which the problem is occurring, network administrators can narrow down the scope of their investigation and focus on resolving the issue more efficiently
1. What is Wireshark?
* Is a network protocol analyzer that captures packets from a network connection, such as from your computer to your home office or the internet
1. What is a packet?
* In the context of computer networks, a packet refers to a short fixed-length section of data that is transmitted as a unit across an electronic communications network
1. What 3 high-level things does Wireshark accomplish? How could these be used for nefarious purposes? For benevolent purposes?
*  that captures packets from a network connection and provides three high-level functions: packet capture, filtering, and visualization
* Wireshark can be used for both nefarious and benevolent purposes.
* used by cybersecurity professionals to trace connections, view the contents of suspect network transactions, identify bursts of network traffic, troubleshoot networks with connection and performance issues, and identify faulty network appliances that are dropping packets.
* can also be used by attackers for more nefarious purposes such as packet interception, mapping the network and devices present to find potential targets, identifying specific retransmission issues, discovering login details for Telnet, and performing reconnaissance work 

* [What Is Wireshark and How Is It Used?](https://www.comptia.org/content/articles/what-is-wireshark-and-how-to-use-it)
* [Network Problems? Troubleshoot with the OSI Model](https://techgenix.com/network-troubleshooting-osi/)
* [What is Wireshark ?why we use it?](https://medium.com/@Shiri1248/what-is-wireshark-why-we-use-it-25d3f53c5630)