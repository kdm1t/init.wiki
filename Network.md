### 01. Get the list of the network interfaces of the machine without displaying any detail for these interfaces. Only the list of names.
`ifconfig -l`
> `ifconfig`  is  used to configure the kernel-resident network interfaces.
> It is used at boot time to set up interfaces as necessary.  After that,
> it  is  usually  only  needed  when  debugging or when system tuning is
> needed.

>The `-l` flag may be used to list all available interfaces on the system, with no other additional information.

### 02. Identify and display the Ethernet interface characteristics:
#### a. Identify broadcast address
`ifconfig en0 | grep 'broadcast ' | awk -F "broadcast " '{print $2}'`
> [What is `grep`?](https://www.geeksforgeeks.org/grep-command-in-unixlinux/)
> [What is `awk`?](https://www.geeksforgeeks.org/awk-command-unixlinux-examples/)
#### b. Identify all IP adresses which are part of the same subnet
`arp -a`
> ARP, or Address Resolution Protocol, is a communication protocol that’s used for exploring the link layer address associated with a network layer address.
> [More information about the command](https://www.geeksforgeeks.org/arp-command-in-linux-with-examples/)

### 03.Identify the MAC address of the Wi-Fi card
`networksetup -getmacaddress Wi-Fi | awk '{print $3}'`
> `networksetup` is a tool for viewing or changing network settings from the command line. We use the `-getmacaddress` to get the MAC-address (:D) flag and previously learned `awk` tool.

### 04. Identifiy the default gateway in the routing table
`netstat -rn | grep 'en0' | grep 'default' | awk '{print $2}'`
> `netstat`  is a network utility that displays network connections for Transmission Control Protocol (both incoming and outgoing), routing tables, a number of network interface and network protocol statistics. It is available on Unix-like operating systems including macOS.  
> In other words, `netstat` print network connections, routing tables, interface statistics, masquerade connections, and multicast memberships.  
> `-r` displays the contents of the IP routing table  
> `-n` displays routing tables

### 05. Identify the IP address of the DNS that responds to the following url: slash16.org
`nslookup slash16.org | grep 'Server' | awk '{print $2}'`
> `nslookup` - query Internet name servers interactively

### 06. Get the complete path of the file that contains the IP address of the DNS server you’re using
`/etc/resolv.conf`
> resolv.conf - resolver configuration file  
> The  _resolver_  is a set of routines in the C library that provide access to the DNS.

### 07. Query an external DNS server on the slash16.org domain name (ie. : google 8.8.8.8)
`nslookup slash16.org 8.8.8.8`
> Interactive command `host [server]` look up information for host using the current default server or using server, if specified.

### 08. Find the provider of slash16.org
`Amazon`
> We can use the `whois <address>` command. I use the `nslookup slash16.org` to find out an address of slash16.org and `whois 13.33.243.186` thereafter.

### 09. Find the external IP of 42.fr
`163.172.250.12`  
`163.172.250.13`
> Addresses retrieved using the `nslookup 42.fr` command.

### 10. Identify the network devices between your computer and the slash16.org domain
`traceroute slash16.org`
> traceroute - Trace the route to a host.  
Print the route packets trace to network host.

### 11.Use the output of the previous command to find the name and IP address of the device that makes the link between you (local network) and the outside world
`192.168.2.9`
> `traceroute slash16.org`:  
> traceroute to slash16.org (13.33.243.106), 64 hops max, 52 byte packets  
1  192.168.20.1 (192.168.20.1)  1.444 ms  1.173 ms  1.264 ms  
2  192.168.2.9 (192.168.2.9)  0.655 ms  0.407 ms  0.615 ms  
3  217-67-187-49.in-addr.mastertelecom.ru (217.67.187.49)  9.232 ms  5.157 ms  4.729 ms  
4  mail.neoresurs.ru (217.67.176.130)  0.801 ms  0.652 ms  0.682 ms  
5  217-67-176-205.in-addr.mastertelecom.ru (217.67.176.205)  1.740 ms  1.650 ms  1.648 ms  
6  ae11-227.rt.mr.msk.ru.retn.net (87.245.253.69)  1.331 ms  5.445 ms  6.289 ms  
7  ae5-8.rt.rad.hki.fi.retn.net (87.245.233.174)  18.008 ms  17.855 ms  17.880 ms  
8  52.46.167.62 (52.46.167.62)  18.052 ms  17.935 ms  17.921 ms  

### 12. Find the IP that was assigned to you by dhcp server
`ifconfig en0 | grep 'inet ' | awk '{print $2}'`

### 13. Thanks to the previous question and the reverse DNS find the name of your host
`il-c3.21-school.ru`
> `host <ip>`, i'm using `ifconfig` to find out ip-address of my machine. 

### 14. What file contains the local DNS entries?
`/etc/hosts`
> hosts - static table lookup for hostnames

### 15.Make the intra.42.fr address reroute to 46.19.122.85
> We can edit `/etc/hosts` or use something like `echo "46.19.122.85		intra.42.fr" >> /etc/hosts`, but we haven't access to `sudo` on school's iMac. It's just a solution, but we can't modify /etc/hosts, 'cause we don't have permissions.