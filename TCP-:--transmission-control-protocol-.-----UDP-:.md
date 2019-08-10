TCP: open -> and <- "done"

http : stateless  r-> r-> \\

TCP - Transmission Control Protocol


Abbreviation of Transmission Control Protocol, and pronounced as separate letters. TCP is one of the main protocols in TCP/IP networks. Whereas the IP protocol deals only with packets, TCP enables two hosts to establish a connection and exchange streams of data. TCP guarantees delivery of data and also guarantees that packets will be delivered in the same order in which they were sent

What TCP Does
The function of TCP is to control the transfer of data such that it is reliable. On networks like the Internet, data is transmitted in packets, which are units of data that are sent independently on the network, and are reassembled once they reach the destination to give back the original data. 


Transmission of data on a network is done in layers, each protocol on one layer doing something complementary with what the others are doing. This set of layers is called a protocol stack. TCP and IP work hand in hand in the stack, one above the other. For example, in one stack, you can have HTTP - TCP - IP - WiFi. This means that when, for example, a computer is accessing a web page, it uses the HTTP protocol to get the web page in HTML, TCP controls the transmission, IP the channeling on the network (e.g the Internet), and WiFi the transmission on the local area network. 

TCP is, therefore, responsible for ensuring reliability during transmission. A reliable data transmission is one in which the following requirements are met. Scenarios are given to better understand the concept. 

All the packets reach the destination, that is no packet is lost. You don't want letters or sentences missing when you send your email or instant messages.
There is no such delay that would affect data quality. You want your conversation during your VoIP call or streaming audio to be consistent, failing which the spoken words would be unrecognizable. 
All data packets are reassembled in order. You want your words in a sentence of your email to be in the order you wrote them. Else, the deer may eat the lion instead of the more natural converse.
How TCP Works 
TCP labels its packets such that they are numbered. It also makes sure they have a deadline to reach the destination (which is a duration of several hundred milliseconds called time-out) and some other technical provisions. For each packet received, the sending device is notified through a packet called acknowledgment. The name says it all. If after the time-out, no acknowledgment is received, the source sends another copy of the probably missing or delayed packet. Out-of-order packets are also not acknowledged. This way, all packets are always assembled in order, without holes and within a predetermined and acceptable delay. 