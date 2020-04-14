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