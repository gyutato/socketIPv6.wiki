**🌱Welcome to Socket IPv6 wiki!**

This wiki introduces the related `socket programming` and `network` knowledges acquired during the project.
<br/><br/>

## IPv6 and IPv4 socket programming in C
2021 fall semester, Term Project in **SKKU-SWE3022**<br/><br/>
💡**Goals:**
* IPv4 client in C
* Concurrent IPv6 server in C
* IPv4 client - IPv6 server communication
* DNS Query for Finding Address of Server (optional)
<br/>


## Major Issues
### [1. IPv4 client socket in C](https://github.com/gywn-dev/socketIPv6/wiki/1.-IPv4-client-socket-in-C)

* Basic socket programming 101
* Considering the feature of TCP stream - no message boundary
* Connecting the additional server while preserving the previously connected socket
<br/><br/>

### [2. IPv6 server socket in C](https://github.com/gywn-dev/socketIPv6/wiki/2.-IPv6-server-socket-in-C)

* The difference compared to IPv4 socket
* Tunneling technologies for IPv6
* Building a process-based concurrent server by `fork()`
  * managing the zombie process
<br/><br/>

### 3. Concerns for operating the server behind VM or NAT (optional)

* IP allocation for VM host OS
* Port-forwarding for behind-NAT clients
* DMZ and Twin IP
