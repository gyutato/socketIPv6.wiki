## 2021 fall semester, Term Project
SKKU SWE3022, IPv6 and IPv4 socket programming in C<br/><br/>
💡**Goals:**
* IPv4 client
* Concurrent IPv6 server


## Major Issues
### 1. IPv4 client socket in C

* Basic socket programming 101
* Considering the feature of TCP stream - no message boundary
* Connecting the additional server while preserving the previously connected socket
<br/><br/>

### 2. IPv6 server socket in C

* The difference compared to IPv4 socket
* Tunneling technologies for IPv6
* Building a process-based concurrent server by `fork()`
  * managing the zombie process
<br/><br/>

### 3. Concerns for operating the server behind VM or NAT (optional)

* IP allocation for VM host OS
* Port-forwarding for behind-NAT clients
* DMZ and Twin IP
