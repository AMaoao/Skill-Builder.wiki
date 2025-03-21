# IP
### Definition
An Internet Protocol (IP) address is a unique identifier number assigned to devices on a network to enable communication and data routing.

It identifies a device on a network and provides its location.

----
*IPv4* Vs *IPv6*
IPv4: 
> Most common format. 4 octets (8 bits each), written as xxx.xxx.xxx.xxx, e.g., 192.186.1.1 (32-bit, 4 numbers separated by dots).

> Network Part (192.168.1) + Host Part (.10)  |  Identifies the network - Identifies the device within the network.

> Subnet Mask: Determines network vs. host parts (e.g., 255.255.255.0 means the first 3 octets are the network).

> Each octet must be between 0-255

> Private IPs: Used in local networks (e.g., 10.0.0.0-10.255.255.255, 172.16.0.0-172.31.255.255, 192.168.0.0-192.168.255.255)

> Loopback address: 127.0.0.1

> Broadcast: 255.255.255.255 (sends to all devices on the network)

IPv6: 
> Newer format. 8 groups of 4 hexadecimal digits, separated by colons, e.g., 2001:0db8:85a3:0000:0000:8a2e:0370:7334 (128-bit, hexadecimal).

> Valid characters:0-9, a-f

> Loopback: ::1

> Link-local: fe80::/10 (local network communication).


----
*Public vs. Private IPs*
- Public: Assigned by ISPs, globally unique (e.g., websites use public IPs).
- Private: Used internally (e.g., home/office networks).

*Dynamic vs. Static IPs*
- Dynamic: Temporarily assigned (e.g., by DHCP).
- Static: Manually set and fixed.

*DNS*
Translate domain names to IP address. (e.g., google.com to xxx.xxx.xxx.xxx)

*NAT* (Network Address Translation)
Allows multiple devices to share a single public IP (common in home routers).

----
### Additional Information
*Public IP Address*
* *Globally Unique* on the internet (no two devices can have the same public IP at the same time).
* ISPs (Internet Service Providers) often *reuse or reassign* public IPs over time.
> Dynamic IPs: Most home users get a temporary public IP from their ISP (via DHCP). This IP can change when you restart your router or after a lease period (e.g., days/weeks).

> Static IPs: Servers (e.g., websites) use fixed public IPs that don’t change.

*Private IP Address*
* *Not globally unique.*

*So...*
* Public IPs: Unique at any given time but can be reassigned to different users/regions later.
* Private IPs: Non-unique (reused across local networks).
* Dynamic vs. Static: Most users have dynamic IPs that change, while servers use static IPs.
* Geolocation: IP-based location tracking is approximate and can lag behind reassignments.