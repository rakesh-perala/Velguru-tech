Module 08 — Linux Networking for DevOps
Project: Linux Enterprise Lab  
Module: 08 — Linux Networking  
Platform: Ubuntu 26.04.1 LTS on WSL2  
Focus: DevOps, Cloud, Docker, Kubernetes, and Production Troubleshooting  
Labs Completed: 50/50
---
Objective
This module builds practical Linux networking skills required by DevOps engineers: interfaces, IP addressing, routing, DNS, TCP/UDP, ports, processes, HTTP/HTTPS, MTU, sockets, firewall inspection, kernel networking, Docker networking, and production-style troubleshooting.
DevOps Troubleshooting Flow
```text
Application
   |
   v
DNS -> IP -> Route -> Interface -> TCP/UDP Port -> Process/Service
   |
   v
TLS/HTTP -> Container/Kubernetes Network -> RCA
```
Environment
```text
OS        : Ubuntu 26.04.1 LTS
Platform  : WSL2
Kernel    : 6.18.33.1-microsoft-standard-WSL2
Interface : eth0
IPv4      : 172.30.53.58/20
Gateway   : 172.30.48.1
DNS       : 10.255.255.254
MTU       : 1280
```
Docker networks observed:
```text
docker0             172.17.0.0/16
shopsphere-network  172.18.0.0/16
minikube             192.168.49.0/24
```
---
LAB 01 — Interfaces, IP, Routing and DNS
Commands
```bash
ip -br addr
ip route
ip link
hostname -I
cat /etc/resolv.conf
```
Actual Output
```text
lo               UNKNOWN        127.0.0.1/8 10.255.255.254/32 ::1/128
eth0             UP             172.30.53.58/20 fe80::215:5dff:febe:e4e8/64
br-0e43b500be29  DOWN           192.168.49.1/24
br-5bd1a988d72e  DOWN           172.18.0.1/16
docker0          DOWN           172.17.0.1/16
```
```text
default via 172.30.48.1 dev eth0 proto kernel
172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1 linkdown
172.18.0.0/16 dev br-5bd1a988d72e proto kernel scope link src 172.18.0.1 linkdown
172.30.48.0/20 dev eth0 proto kernel scope link src 172.30.53.58
192.168.49.0/24 dev br-0e43b500be29 proto kernel scope link src 192.168.49.1 linkdown
```
```text
172.30.53.58 192.168.49.1 172.18.0.1 172.17.0.1
```
```text
# WSL-generated; nameserver 10.255.255.254
```
Observation
`eth0` is the active WSL2 interface, with `172.30.53.58/20`. The default gateway is `172.30.48.1`. Docker-created bridge networks are also present. WSL addresses can change after restart.
---
LAB 02 — Connectivity and DNS
```bash
ping -c 3 127.0.0.1
ping -c 3 8.8.8.8
getent hosts google.com
curl -I --connect-timeout 5 https://google.com
```
Results:
```text
127.0.0.1: 3/3 received, 0% loss, average 0.291 ms
8.8.8.8:   3/3 received, 0% loss, average 15.921 ms
DNS:       2404:6800:4007:833::200e google.com
HTTPS:     HTTP/2 301
```
All basic layers were working: local stack, external IPv4, DNS and HTTPS.
---
LAB 03 — DNS and Port Troubleshooting
```bash
resolvectl status 2>/dev/null || cat /etc/resolv.conf
getent ahosts google.com
nc -vz google.com 443
nc -vz google.com 22
ss -tuln
```
Port 443 succeeded. The port 22 test hung; `Ctrl+Z` suspended the `nc` process. The process was later identified as PID `8384` and observed in `SYN_SENT`.
DevOps Lesson
```text
Connection refused -> destination reachable but connection actively rejected/no listener is a possibility
Timeout/hang        -> filtering, routing, remote host, or policy may be involved
```
Clean up suspended test processes instead of leaving them running.
---
LAB 04 — Listening Ports and Processes
```bash
sudo ss -tulpn
sudo lsof -i -P -n | head -30
sudo ss -ltnp | grep -E ':22|:80|:443|:8080|:8081|:3000|:9090'
```
Observed:
```text
systemd-resolved PID 85 -> 127.0.0.53:53, 127.0.0.54:53
containerd       PID 210 -> 127.0.0.1:43167
chronyd          PID 213 -> UDP 127.0.0.1:323, ::1:323
```
No listeners were found on 22, 80, 443, 8080, 8081, 3000 or 9090.
Useful production pattern:
```bash
sudo ss -ltnp | grep ':8080'
sudo lsof -i :8080
```
---
LAB 05 — Local TCP Port Testing
```bash
nc -vz 127.0.0.1 53
nc -vz 127.0.0.53 53
nc -vz 127.0.0.1 43167
```
Results:
```text
127.0.0.1:53   -> Connection refused
127.0.0.53:53  -> Connection succeeded
127.0.0.1:43167 -> Connection succeeded
```
The endpoint is effectively:
```text
IP + protocol + port
```
---
LAB 06 — HTTP/HTTPS Troubleshooting
```bash
curl -I https://google.com
curl -s -o /dev/null -w '%{http_code}\n' https://google.com
curl -v --connect-timeout 5 https://google.com -o /dev/null
```
Verbose testing showed IPv6 failed with `Network is unreachable`, followed by successful IPv4 connection, TLSv1.3, certificate verification, HTTP/2 and HTTP 301.
Flow:
```text
DNS -> IPv6 attempt fails -> IPv4 -> TCP -> TLS 1.3 -> HTTP/2 -> 301
```
---
LAB 07 — IPv4 vs IPv6
```bash
getent hosts google.com
getent ahostsv4 google.com
getent ahostsv6 google.com
curl -4 -I https://google.com
```
Observed:
```text
IPv4: 142.250.183.174
IPv6: 2404:6800:4007:815::200e
IPv4 HTTPS: HTTP/2 301
```
Both families resolve, but previous tests showed the IPv6 route was unavailable. DNS resolution does not prove end-to-end IPv6 connectivity.
---
LAB 08 — Routing Troubleshooting
```bash
ip route get 8.8.8.8
ip route get 142.250.183.174
ip route get 1.1.1.1
ip route
```
All external destinations used:
```text
Gateway: 172.30.48.1
Interface: eth0
Source: 172.30.53.58
```
Use `ip route get <destination>` during incidents to see the route Linux will actually select.
---
LAB 09 — Traceroute
`traceroute` version installed: `1:2.1.6-1build1`.
```bash
traceroute -n -m 10 8.8.8.8
```
Observed path:
```text
1  172.30.48.1
2  192.168.0.1
3  10.144.0.1
4  * * *
5  183.82.14.78
6  72.14.243.242
7  * * *
8  8.8.8.8
```
Destination was reached. `*` can represent filtered, rate-limited or non-responsive traceroute hops.
---
LAB 10 — Interface Statistics
```bash
ip -s link show eth0
cat /proc/net/dev
```
Snapshot:
```text
RX bytes 1886063  packets 1944  errors 0  dropped 0  missed 0
TX bytes 209032   packets 1380  errors 0  dropped 0  carrier 0  collisions 0
```
No active `eth0` errors or drops were observed in this snapshot. Docker `docker0` was down with zero traffic and a small historical TX drop count.
---
LAB 11 — MTU Testing
```bash
ip link show eth0
ping -c 3 -M do -s 1200 8.8.8.8
ping -c 3 -M do -s 1400 8.8.8.8
```
MTU:
```text
1280
```
Results:
```text
1200-byte payload -> success
1400-byte payload -> Message too long
```
IPv4 ICMP adds 28 bytes:
```text
1200 + 28 = 1228  -> fits
1400 + 28 = 1428  -> exceeds 1280
```
Relevant to VPNs, Kubernetes overlays, CNIs, service meshes and cloud networking.
---
LAB 12 — Socket States
```bash
ss -tan
ss -s
```
Snapshot:
```text
Total: 225
TCP: 5
ESTAB: 0
closed: 1
orphaned: 0
timewait: 0
UDP: 7
```
Common states:
```text
LISTEN ESTABLISHED TIME-WAIT SYN-SENT SYN-RECV CLOSE-WAIT
```
---
LAB 13 — Process Ownership
```bash
sudo ss -lntup
sudo lsof -i -P -n | grep LISTEN
sudo ss -lntp
```
Mapping:
```text
53    -> systemd-resolved PID 85
323   -> chronyd PID 213
43167 -> containerd PID 210
```
Operational pattern:
```text
Port -> Socket -> PID -> Process -> Service
```
---
LAB 14 — DNS Resolution Layers
```bash
getent hosts google.com
getent ahostsv4 google.com
getent ahostsv6 google.com
cat /etc/resolv.conf
```
Configured resolver:
```text
10.255.255.254
```
Both IPv4 and IPv6 addresses resolved. `nslookup` was not initially installed.
`getent` is useful because it follows the system name-service configuration.
---
LAB 15 — DNS with dig
`bind9-dnsutils` was installed.
```bash
dig -v
dig google.com
dig google.com A
dig google.com AAAA
dig @10.255.255.254 google.com
```
Version:
```text
9.20.24-1ubuntu0.3
```
Observed:
```text
A    -> 142.250.183.174
AAAA -> 2404:6800:4007:815::200e
Status -> NOERROR
Server -> 10.255.255.254
Transport -> UDP
```
---
LAB 16 — Safe DNS Failure
```bash
dig @10.255.255.254 nonexistent-domain-12345.example
dig @10.255.255.254 google.com A +short
nc -vz 10.255.255.254 53
ping -c 3 10.255.255.254
```
The nonexistent name returned:
```text
NXDOMAIN
```
The resolver and DNS server were reachable and normal records resolved.
`NXDOMAIN` means the queried name does not exist; it does not mean the DNS server is down.
---
LAB 17 — TCP vs UDP DNS
```bash
dig @10.255.255.254 google.com A
dig @10.255.255.254 google.com A +tcp
nc -vzu 10.255.255.254 53
nc -vz 10.255.255.254 53
```
UDP DNS returned `NOERROR` with an A record. TCP DNS reached the server but returned `REFUSED` with no answer.
Important:
```text
Port reachable != application request accepted
```
---
LAB 18 — Resolver Configuration
```bash
cat /etc/nsswitch.conf | grep '^hosts:'
resolvectl status --no-pager
resolvectl dns
resolvectl domain
```
Result:
```text
hosts: files dns
Global DNS: 10.255.255.254
```
A previous `resolvectl status` invocation was left in a pager and stopped. Using `--no-pager` avoids that confusion.
A terminal control sequence seen while pasting `resolvectl dns` was a terminal input artifact, not a system failure.
---
LAB 19 — /etc/hosts vs DNS
```bash
cat /etc/hosts
getent hosts localhost
getent hosts google.com
getent hosts nonexistent-domain-12345.example
```
WSL-generated entries included:
```text
127.0.0.1 localhost
127.0.1.1 DESKTOP-6FV4JUU.localdomain DESKTOP-6FV4JUU
```
Because:
```text
hosts: files dns
```
local files are checked before DNS. Do not modify `/etc/hosts` casually in managed environments.
---
LAB 20 — DNS Resolution / Cache Behavior
```bash
dig google.com
dig google.com
resolvectl statistics
resolvectl status --no-pager
```
Observed A record:
```text
142.251.222.174
```
TTL decreased between the two queries (approximately 116 to 110). `resolvectl statistics` returned `InteractiveAuthenticationRequired` in this environment.
Important
Do not claim the second `dig` was a local cache hit. `dig` queries the configured DNS server directly.
---
LAB 21 — DNS Record Types
```bash
dig google.com MX
dig google.com NS
dig google.com TXT
dig google.com CNAME
```
Observed:
```text
MX  -> 10 smtp.google.com.
NS  -> ns1.google.com, ns2.google.com, ns3.google.com, ns4.google.com
TXT -> multiple TXT records
CNAME -> NOERROR with ANSWER 0
```
A CNAME query returning `NOERROR` with zero answers means no CNAME RRset exists at that exact name; it is not `NXDOMAIN`.
---
LAB 22 — DNS TTL
```bash
dig google.com A
dig google.com A
dig google.com A +noall +answer
dig google.com MX +noall +answer
```
Observed:
```text
google.com. 292 IN A 142.250.183.174
google.com. 286 IN A 142.250.183.174
google.com. 280 IN A 142.250.183.174
google.com. 221 IN MX 10 smtp.google.com.
```
TTL decreased while the answer remained the same. `+noall +answer` is useful for clean output.
---
LAB 23 — Interface Configuration and Routes
```bash
ip addr show eth0
ip link show eth0
ip route
```
Observed:
```text
eth0 UP / LOWER_UP
MTU 1280
IPv4 172.30.53.58/20
Broadcast 172.30.63.255
Default via 172.30.48.1 dev eth0
```
The interface and routing configuration were consistent.
---
LAB 24 — Gateway Testing
```bash
ip route get 8.8.8.8
ip route get 1.1.1.1
ping -c 3 172.30.48.1
```
Both external routes used `172.30.48.1 dev eth0`. Gateway ping showed 100% loss, but external traffic worked.
Lesson
```text
Gateway does not answer ICMP != gateway cannot forward traffic
```
---
LAB 25 — ARP / Neighbor Discovery
```bash
ip neigh
ip neigh show dev eth0
```
Observed:
```text
172.30.48.1 dev eth0 lladdr 00:15:5d:17:6e:09 STALE
```
`STALE` is a normal neighbor state and is not by itself evidence of failure.
---
LAB 26 — Gateway Neighbor State During Traffic
```bash
ip neigh show 172.30.48.1
ping -c 1 8.8.8.8
ip neigh show 172.30.48.1
```
Before traffic the gateway was `STALE`; after traffic it was `DELAY`. The external ping succeeded 1/1.
Neighbor state changes are normal while Linux validates reachability.
---
LAB 27 — Interface Counters
```bash
ip -s link show eth0
```
Snapshot:
```text
RX bytes 3792742  packets 3503  errors 0  dropped 0  missed 0
TX bytes 268122   packets 2009  errors 0  dropped 0  carrier 0  collisions 0
```
No interface-level packet errors or drops were observed.
---
LAB 28 — TCP Connection States
```bash
ss -tan
ss -s
ss -ant state established
ss -ant state time-wait
```
No established TCP connections were present at the snapshot and no TIME-WAIT entries were present at that exact moment.
Useful state filters:
```bash
ss -ant state established
ss -ant state time-wait
ss -ant state syn-sent
ss -ant state close-wait
```
---
LAB 29 — TIME-WAIT After HTTP
```bash
curl -I https://google.com
ss -tan
```
HTTPS returned `HTTP/2 301`. A TIME-WAIT socket was observed:
```text
172.30.53.58:44496 -> 142.251.222.174:443
```
TIME-WAIT is normal after TCP connection termination. Excessive TIME-WAIT can matter in high-traffic systems, but a few entries are normal.
---
LAB 30 — HTTPS Lifecycle
```bash
curl -v --connect-timeout 5 https://google.com -o /dev/null
```
Observed flow:
```text
DNS
 -> IPv6 attempt: Network is unreachable
 -> IPv4 connection
 -> TCP :443
 -> TLS 1.3
 -> Certificate verification
 -> HTTP/2
 -> HTTP 301
```
TIME-WAIT sockets appeared afterward.
---
LAB 31 — Listening Services and Port Ownership
```bash
sudo ss -lntup
sudo lsof -i -P -n | grep LISTEN
```
Mapping:
```text
53/UDP/TCP -> systemd-resolved PID 85
323/UDP    -> chronyd PID 213
43167/TCP  -> containerd PID 210
```
No listeners were found for 22, 80, 443, 8080, 8081, 3000 or 9090.
---
LAB 32 — Firewall Status
```bash
sudo ufw status verbose
```
Result:
```text
sudo: 'ufw': command not found
```
UFW was not installed and was not installed solely for the lab.
```bash
sudo nft list ruleset
```
Docker-managed iptables-nft rules were visible, including an IPv4 `FORWARD` policy of `drop` and Docker chains such as `DOCKER-USER` and `DOCKER-FORWARD`. IPv6 forwarding showed `accept`.
Lesson
Do not manually modify Docker-managed firewall rules without understanding their ownership and impact.
---
LAB 33 — Kernel Network Parameters
```bash
sysctl net.ipv4.ip_forward
sysctl net.ipv4.tcp_syncookies
sysctl net.ipv4.tcp_max_syn_backlog
sysctl net.ipv4.ip_local_port_range
```
Results:
```text
net.ipv4.ip_forward = 1
net.ipv4.tcp_syncookies = 1
net.ipv4.tcp_max_syn_backlog = 256
net.ipv4.ip_local_port_range = 32768 60999
```
These are relevant to forwarding, SYN protection, backlog behavior and ephemeral ports.
---
LAB 34 — TCP Connection Limits
```bash
sysctl net.core.somaxconn
sysctl net.ipv4.tcp_max_syn_backlog
ulimit -n
cat /proc/sys/fs/file-max
```
Results:
```text
net.core.somaxconn = 4096
net.ipv4.tcp_max_syn_backlog = 256
ulimit -n = 10240
/proc/sys/fs/file-max = 9223372036854775807
```
Relevant when investigating connection exhaustion, backlog saturation and file-descriptor limits.
---
LAB 35 — Kernel Network Statistics
```bash
cat /proc/net/snmp
```
Important IPv4 counters:
```text
InReceives    2250
InHdrErrors   0
InAddrErrors  0
InDiscards    0
InDelivers    2214
OutRequests   2416
OutDiscards   0
OutNoRoutes   0
OutTransmits  2416
```
TCP:
```text
ActiveOpens   57
PassiveOpens  5
AttemptFails  2
CurrEstab     0
InSegs        1661
OutSegs       1761
RetransSegs   11
InErrs        0
OutRsts       22
InCsumErrors  0
```
These counters are cumulative. Non-zero historical values do not automatically prove a current incident.
---
LAB 36 — Network Errors and Drops
```bash
ip -s link show eth0
cat /proc/net/dev
```
Current `eth0` snapshot:
```text
RX errors 0
RX drops  0
TX errors 0
TX drops  0
carrier    0
collisions 0
```
Docker bridges had no active traffic. `docker0` showed a historical TX drop count of 2 while down.
---
LAB 37 — DNS and Application Timing
```bash
getent hosts google.com
curl -s -o /dev/null -w 'HTTP=%{http_code} DNS=%{time_namelookup}s CONNECT=%{time_connect}s TOTAL=%{time_total}s\n' https://google.com
```
Output:
```text
2404:6800:4007:81f::200e google.com
HTTP=301 DNS=0.008385s CONNECT=0.023659s TOTAL=0.118911s
```
Timing:
```text
DNS     = 8.385 ms
CONNECT = 23.659 ms
TOTAL   = 118.911 ms
```
Useful for separating DNS, connection and overall application latency.
---
LAB 38 — Docker Network Inventory
```bash
docker network ls
docker network inspect bridge --format '{{.Name}} {{.Driver}} {{.IPAM.Config}}'
```
Networks:
```text
bridge
host
minikube
none
shopsphere-network
```
Default bridge:
```text
Driver  = bridge
Subnet  = 172.17.0.0/16
Gateway = 172.17.0.1
```
---
LAB 39 — Docker Network Details
```bash
docker network inspect shopsphere-network --format '{{.Name}} {{.Driver}} {{.IPAM.Config}}'
docker network inspect minikube --format '{{.Name}} {{.Driver}} {{.IPAM.Config}}'
```
Results:
```text
shopsphere-network -> bridge, 172.18.0.0/16, gateway 172.18.0.1
minikube            -> bridge, 192.168.49.0/24, gateway 192.168.49.1
```
Network CIDR awareness is important for container connectivity, Kubernetes routing and overlap troubleshooting.
---
LAB 40 — Docker Container Network Connectivity
```bash
docker ps -a --format 'table {{.Names}}\t{{.Status}}\t{{.Networks}}'
docker network inspect shopsphere-network --format '{{range .Containers}}{{.Name}} {{.IPv4Address}}{{"\n"}}{{end}}'
```
Observed containers:
```text
shopsphere-user-service   Exited (143) 29 hours ago
shopsphere-postgres       Exited (0) 29 hours ago
minikube                  Exited (130) 2 days ago
zen_hermann               Exited (0) 2 days ago
```
No active container IP endpoints were printed for `shopsphere-network` because the containers were stopped.
Lesson
```text
Container exists != running != network endpoint != healthy application
```
---
LAB 41 — Docker Network Configuration
```bash
docker network inspect shopsphere-network --format '{{.EnableIPv4}} {{.Internal}} {{.Attachable}}'
docker network inspect bridge --format '{{.EnableIPv4}} {{.Internal}} {{.Attachable}}'
```
Output:
```text
true false false
true false false
```
Both had IPv4 enabled, `Internal=false`, and `Attachable=false`.
---
LAB 42 — Docker Port Publishing
```bash
docker ps -a --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
docker port shopsphere-user-service 2>/dev/null || true
docker port shopsphere-postgres 2>/dev/null || true
```
No published host port mappings were shown.
Lesson
```text
Container port != host published port
```
A container may listen internally without exposing that port on the host.
---
LAB 43 — Docker Gateway and Subnet
```bash
docker network inspect shopsphere-network --format 'Name={{.Name}} Driver={{.Driver}} Gateway={{range .IPAM.Config}}{{.Gateway}}{{end}} Subnet={{range .IPAM.Config}}{{.Subnet}}{{end}}'
docker network inspect bridge --format 'Name={{.Name}} Driver={{.Driver}} Gateway={{range .IPAM.Config}}{{.Gateway}}{{end}} Subnet={{range .IPAM.Config}}{{.Subnet}}{{end}}'
```
Output:
```text
Name=shopsphere-network Driver=bridge Gateway=172.18.0.1 Subnet=172.18.0.0/16
Name=bridge Driver=bridge Gateway=172.17.0.1 Subnet=172.17.0.0/16
```
---
LAB 44 — Docker Network Isolation
```bash
docker network inspect shopsphere-network --format 'Name={{.Name}} Internal={{.Internal}} Containers={{len .Containers}}'
docker network inspect bridge --format 'Name={{.Name}} Internal={{.Internal}} Containers={{len .Containers}}'
```
Output:
```text
Name=shopsphere-network Internal=false Containers=0
Name=bridge Internal=false Containers=0
```
No containers were started solely to manufacture test traffic.
---
LAB 45 — Docker Network Labels and Configuration
```bash
docker network inspect shopsphere-network --format 'Name={{.Name}} ID={{.Id}} Driver={{.Driver}} Scope={{.Scope}} Labels={{json .Labels}}'
docker network inspect bridge --format 'Name={{.Name}} ID={{.Id}} Driver={{.Driver}} Scope={{.Scope}} Labels={{json .Labels}}'
```
ShopSphere:
```text
Name=shopsphere-network
ID=5bd1a988d72e83705e6f231781bf88b3ff2c892c3f2f8cc767a902c8ba14c533
Driver=bridge
Scope=local
Labels={}
```
Default bridge:
```text
Name=bridge
ID=e396c17fdce11c0acc8fa94af2aa10541373db4ed5d3c9eeb77cd3750af0b545
Driver=bridge
Scope=local
Labels={}
```
---
LAB 46 — Docker Network Options
```bash
docker network inspect shopsphere-network --format 'Name={{.Name}} Options={{json .Options}}'
docker network inspect bridge --format 'Name={{.Name}} Options={{json .Options}}'
```
ShopSphere:
```text
Name=shopsphere-network Options={}
```
Default bridge:
```text
Name=bridge Options={"com.docker.network.bridge.default_bridge":"true","com.docker.network.bridge.enable_icc":"true","com.docker.network.bridge.enable_ip_masquerade":"true","com.docker.network.bridge.host_binding_ipv4":"0.0.0.0","com.docker.network.bridge.name":"docker0","com.docker.network.driver.mtu":"1500"}
```
---
LAB 47 — Docker Network Containers
```bash
docker network inspect shopsphere-network --format '{{range .Containers}}{{.Name}} {{.IPv4Address}} {{.IPv6Address}}{{"\n"}}{{end}}'
docker network inspect bridge --format '{{range .Containers}}{{.Name}} {{.IPv4Address}} {{.IPv6Address}}{{"\n"}}{{end}}'
```
Both commands returned blank output because there were no active container endpoints attached to those networks at the time.
---
LAB 48 — Docker Driver and IPAM
```bash
docker network inspect shopsphere-network --format 'Name={{.Name}} Driver={{.Driver}} IPv4={{.EnableIPv4}} IPAM={{json .IPAM}}'
docker network inspect bridge --format 'Name={{.Name}} Driver={{.Driver}} IPv4={{.EnableIPv4}} IPAM={{json .IPAM}}'
```
Output:
```text
Name=shopsphere-network Driver=bridge IPv4=true IPAM={"Driver":"default","Options":{},"Config":[{"Subnet":"172.18.0.0/16","IPRange":"","Gateway":"172.18.0.1"}]}
Name=bridge Driver=bridge IPv4=true IPAM={"Driver":"default","Options":null,"Config":[{"Subnet":"172.17.0.0/16","IPRange":"","Gateway":"172.17.0.1"}]}
```
IPAM is responsible for allocating network addresses to Docker endpoints.
---
LAB 49 — Docker Network DNS Configuration
```bash
docker network inspect shopsphere-network --format 'Name={{.Name}} EnableIPv6={{.EnableIPv6}} DNS={{json .ConfigOnly}}'
docker network inspect bridge --format 'Name={{.Name}} EnableIPv6={{.EnableIPv6}} DNS={{json .ConfigOnly}}'
```
Output:
```text
Name=shopsphere-network EnableIPv6=false DNS=false
Name=bridge EnableIPv6=false DNS=false
```
---
LAB 50 — Docker Network Summary
```bash
docker network ls
echo "-----"
docker network inspect shopsphere-network bridge minikube --format 'Name={{.Name}} Driver={{.Driver}} Scope={{.Scope}} IPv4={{.EnableIPv4}} IPv6={{.EnableIPv6}} Internal={{.Internal}} Subnet={{range .IPAM.Config}}{{.Subnet}}{{end}} Gateway={{range .IPAM.Config}}{{.Gateway}}{{end}}'
```
Actual output:
```text
NETWORK ID     NAME                 DRIVER    SCOPE
e396c17fdce1   bridge               bridge    local
0a3e5f58f113   host                 host      local
0e43b500be29   minikube             bridge    local
2007edcf9bba   none                 null      local
5bd1a988d72e   shopsphere-network   bridge    local
```
```text
Name=shopsphere-network Driver=bridge Scope=local IPv4=true IPv6=false Internal=false Subnet=172.18.0.0/16 Gateway=172.18.0.1
Name=bridge Driver=bridge Scope=local IPv4=true IPv6=false Internal=false Subnet=172.17.0.0/16 Gateway=172.17.0.1
Name=minikube Driver=bridge Scope=local IPv4=true IPv6=false Internal=false Subnet=192.168.49.0/24 Gateway=192.168.49.1
```
---
Production Troubleshooting Scenarios
Application cannot reach database
```bash
getent hosts <db-host>
ip route get <db-ip>
nc -vz <db-host> <db-port>
ss -tan
```
Check DNS, route, TCP port, listener, firewall/security policy and application configuration.
Jenkins cannot start because 8080 is busy
```bash
sudo ss -ltnp | grep ':8080'
sudo lsof -i :8080
```
Identify the PID/process before taking action.
HTTPS works over IPv4 but not IPv6
```bash
getent ahostsv4 <hostname>
getent ahostsv6 <hostname>
ip -6 route
curl -4 -I https://<hostname>
curl -6 -I https://<hostname>
```
DNS failure
```bash
cat /etc/resolv.conf
cat /etc/nsswitch.conf
getent hosts <hostname>
dig <hostname>
dig @<dns-server> <hostname>
```
Connection refused
```bash
nc -vz <host> <port>
sudo ss -ltnp
sudo lsof -i :<port>
```
Possible causes include stopped service, wrong port, localhost-only binding or active rejection.
Connection timeout
```bash
ip route get <destination>
ping <destination>
nc -vz <destination> <port>
traceroute <destination>
```
Investigate routing, firewall, security group/NACL, VPN and remote service behavior.
Container cannot reach service
```bash
docker network ls
docker network inspect <network>
docker ps
docker inspect <container>
docker port <container>
```
Validate container state, network attachment, subnet, service name, port and application listener.
---
RCA Template
```text
Problem:
<what failed>

Impact:
<users/services affected>

Detection:
<alert/log/symptom>

Investigation:
1. DNS
2. Route
3. TCP/UDP
4. Listener/process
5. Firewall/network policy
6. Application/container

Root Cause:
<confirmed cause>

Fix:
<actual fix>

Validation:
DNS PASS
Route PASS
TCP PASS
Application PASS

Prevention:
Monitoring, alerting, health checks, configuration validation and runbook updates.
```
---
Command Cheat Sheet
Interface
```bash
ip -br addr
ip addr
ip link
ip -s link
```
Routing
```bash
ip route
ip route get <ip>
```
DNS
```bash
getent hosts <name>
getent ahostsv4 <name>
getent ahostsv6 <name>
dig <name>
dig <name> A
dig <name> AAAA
```
Connectivity
```bash
ping -c 3 <host>
nc -vz <host> <port>
curl -I <url>
curl -v <url>
```
Ports
```bash
ss -tuln
ss -lntup
sudo lsof -i -P -n
sudo lsof -i :8080
```
Docker
```bash
docker network ls
docker network inspect <network>
docker ps -a
docker port <container>
```
---
Key DevOps Differences
```text
ping -> ICMP reachability
nc   -> TCP/UDP port connectivity
curl -> HTTP/HTTPS application behavior
```
Therefore:
```text
ping works != TCP port works
TCP port works != HTTP application works
```
---
Daily DevOps Networking Checklist
```text
[ ] Interface UP
[ ] Correct IP
[ ] Correct route
[ ] Gateway path verified
[ ] DNS verified
[ ] Destination IP verified
[ ] TCP/UDP port verified
[ ] Listening process verified
[ ] TLS verified
[ ] HTTP/application response verified
[ ] Container/Kubernetes network verified
[ ] Packet errors/drops checked
[ ] Logs checked
[ ] RCA documented
[ ] Validation completed
```
---
Interview Questions
How do you troubleshoot a server that cannot connect to another server?
> I troubleshoot layer by layer. First I verify the local interface and IP, then routing, then DNS if a hostname is involved. I test the target TCP port, identify the listening process, check firewall/container/Kubernetes networking, and document and validate the confirmed root cause.
How do you find the process using port 8080?
```bash
sudo ss -ltnp | grep ':8080'
sudo lsof -i :8080
```
What is the difference between ping and nc?
> Ping primarily tests ICMP reachability. Netcat can test TCP or UDP connectivity to a specific port. Successful ping does not prove application-port connectivity.
What does NXDOMAIN mean?
> The DNS server processed the query but the requested name does not exist.
What does TIME-WAIT mean?
> TIME-WAIT is a normal TCP state after connection termination and helps prevent delayed packets from an old connection interfering with a new one.
What is MTU?
> MTU is the maximum packet size supported by a network link at that layer. Incorrect MTU can cause connectivity and application problems, especially across VPNs and overlays.
How do you troubleshoot Docker networking?
```bash
docker network ls
docker network inspect <network>
docker ps
docker inspect <container>
docker port <container>
```
Does a container port automatically become available on the host?
> No. The application can listen inside the container without a host port being published.
---
Lessons Learned
Troubleshoot from lower layers upward:
```text
Interface -> IP -> Route -> DNS -> TCP/UDP -> TLS -> HTTP -> Application
```
DNS resolution and network connectivity are separate problems.
TCP socket states provide valuable incident evidence.
MTU must be considered in VPN, Kubernetes overlay and cloud environments.
Docker adds additional network layers that must be inspected separately.
Historical kernel counters should be compared over time rather than interpreted as current failures.
A refused connection, timeout and application-level failure are different failure modes.
---
Module Completion
```text
Module 08 — Linux Networking

LAB 01  PASS
LAB 02  PASS
LAB 03  PASS
LAB 04  PASS
LAB 05  PASS
LAB 06  PASS
LAB 07  PASS
LAB 08  PASS
LAB 09  PASS
LAB 10  PASS
LAB 11  PASS
LAB 12  PASS
LAB 13  PASS
LAB 14  PASS
LAB 15  PASS
LAB 16  PASS
LAB 17  PASS
LAB 18  PASS
LAB 19  PASS
LAB 20  PASS
LAB 21  PASS
LAB 22  PASS
LAB 23  PASS
LAB 24  PASS
LAB 25  PASS
LAB 26  PASS
LAB 27  PASS
LAB 28  PASS
LAB 29  PASS
LAB 30  PASS
LAB 31  PASS
LAB 32  PASS
LAB 33  PASS
LAB 34  PASS
LAB 35  PASS
LAB 36  PASS
LAB 37  PASS
LAB 38  PASS
LAB 39  PASS
LAB 40  PASS
LAB 41  PASS
LAB 42  PASS
LAB 43  PASS
LAB 44  PASS
LAB 45  PASS
LAB 46  PASS
LAB 47  PASS
LAB 48  PASS
LAB 49  PASS
LAB 50  PASS
```
Status: COMPLETE — 50/50 labs
The README captures the actual lab evidence, observations, troubleshooting notes, DevOps scenarios, RCA approach, command reference, interview preparation and completion status.
