1. What is the main purpose for implementing NAT on a network?
* The main purpose of implementing NAT on a network is to map multiple private addresses inside a local network to a public IP address before transferring the information onto the internet. 
1. At what layer of the OSI model does NAT happen?
* NAT works at layer 3 of the OSI model. It modifies the IP header. However, it can also involve layer 4 (TCP, UDP, etc) and layer 7 (application) in some cases
1. What happens to packets when NAT runs out of addresses in the pool of available IPs?
* If NAT runs out of addresses, i.e., no address is left in the pool configured then the packets will be dropped and an Internet Control Message Protocol (ICMP) host unreachable packet to the destination is sent
1. What disadvantage does using NAT pose for routers?
* One disadvantage of using NAT is that it can cause issues with some applications that rely on IP addresses being unique and unmodified. This is because NAT modifies the IP header


Resources: [What layer of the OSI model does NAT work?](https://networkengineering.stackexchange.com/questions/3145/what-layer-of-the-osi-model-does-nat-work) [Verify and Troubleshoot Basic NAT Operations](https://www.cisco.com/c/en/us/support/docs/ip/network-address-translation-nat/8605-13.html)