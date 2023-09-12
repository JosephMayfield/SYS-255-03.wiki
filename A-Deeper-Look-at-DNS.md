## Introduction
In this lab, we took a deeper look at DNS what it does, and what it holds within the application of Wireshark. We had to work with DNS and see what was within the packets of our web servers or websites. 

## What We Did 
We had to use 3 different cases and ping a non-existent site, an existing local host, and an existing remote site save the capture, and find out what authority it had over those different cases. 

## Screenshots 
![unnamed](https://github.com/JosephMayfield/SYS-255-03/assets/113706426/85bd2583-8bf3-43ae-8886-8c3cd0f68b41)

This is an image of how a display filter works just by searching DNS in the Wireshark search prompt. It also shows at least six DNS packets. 

![unnamed (1)](https://github.com/JosephMayfield/SYS-255-03/assets/113706426/86893e0e-4879-4b40-8180-48d272d3f336)

This is an image that shows the reply code from my edu. lookup within the Wireshark packet. 

![unnamed (2)](https://github.com/JosephMayfield/SYS-255-03/assets/113706426/75083234-c355-4cba-a20e-d6eb0bbd66cf)

This is an image showing the Answers section of the DNS response of my fw01-yourname case query. 

## Different Types of DNS Records. 
CNAME record: A type of information recorded in the Domain Name System that prints out one domain name to the next.
 
TXT record: The Domain Name System's TXT resource record type enables the association of arbitrary text with a host or other name, such as information that can be read by humans about a server, network, data center, or other accounting data.

SOA record: A particular kind of resource record in the Domain Name System known as a start of authority record contains administrative data about the zone, particularly information about zone transfers. RFC 1035 contains the SOA record format specifications.

MX record: A mail exchanger record is a resource record in the Domain Name System that specifies the mail server accepting email messages on behalf of a domain name.

AAAA record: The AAAA record is a domain's IPv6 address record, different from A records which list IPv4 addresses.

NS record: A nameserver record identifies the authoritative DNS server for a domain, typically specifying multiple nameservers for a domain, enabling internet applications to locate the IP address.

 SRV record: SRV records are essential for internet services like email and VoIP, as they store host and port information, and some protocols require valid SRV records for functionality.

 PTR Record: The PTR record directs an IP address to a domain name, unlike A and AAAA records which map hostnames to IP addresses. Reverse DNS also uses PTR records.

CAA record: The Certification Authority Authorization (CAA) record allows DNS domain name holders to issue certificates and set policies for their domains or specific hostnames.

Wildcard DNS Record: The Wildcard DNS record will match requests for non-existing domain names. It is specified with a “*” for example *.cloudns.net





