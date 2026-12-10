# Packet Tracer IPv4 ACL Lab

Configure named extended IPv4 access control lists (ACLs) on a three-router Cisco Packet Tracer network. Router R2 allows each branch LAN to reach its assigned server over HTTP and HTTPS. It blocks other IPv4 traffic to the server subnet that arrives from either branch.

[Download the Packet Tracer lab file](./ACL.pkt?raw=true)

[Open the step-by-step PDF guide](./Packet%20Tracer%20ACL%20Lab%20Guide.pdf)

## Traffic policy

| Client LAN | Allowed web destination | Inbound ACL on R2 | R2 interface |
| --- | --- | --- | --- |
| R1 LAN (`192.168.1.0/24`) | Server 2 (`192.168.0.2`) | `FROM-R1` | `FastEthernet0/1` |
| R3 LAN (`192.168.2.0/24`) | Server 1 (`192.168.0.1`) | `FROM-R3` | `Serial0/0/0` |

Both ACLs permit TCP ports 80 and 443 for their assigned server, deny other IPv4 traffic destined for `192.168.0.0/24`, and permit remaining IPv4 traffic. The saved lab also defines `server01` and `server02` without applying them to an interface.

## Run the lab

1. Download `ACL.pkt` using the link above and open it in Cisco Packet Tracer. The saved lab already has the ACLs applied.
2. To build the lab from scratch, follow the PDF for cabling, addressing, RIPv2, DHCP, and web services. Verify routing and web access before applying both inbound ACLs on R2.
3. From each branch PC, browse directly to both server IPs using HTTP and HTTPS. The assigned server should load, and the other server should be blocked. Pings to both servers from either branch should also be blocked because the exceptions permit only web traffic.
4. On R2, use `show access-lists` to check rule order and match counts where supported. Use `show ip interface FastEthernet0/1` and `show ip interface Serial0/0/0` to confirm the inbound bindings.

## Repository contents

The repository contains the original `ACL.pkt` simulation and the PDF guide. The expected outcomes come from the saved configuration. Live traffic testing is pending.
