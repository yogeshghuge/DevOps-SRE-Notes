# Networking Fundamentals

Networking allows computers, servers and services to communicate. These notes cover core concepts used in Linux administration, cloud and SRE work.

## 1. IP addresses

An IP address identifies a network interface.

- **IPv4** uses 32 bits, for example `192.168.1.10`.
- **IPv6** uses 128 bits, for example `2001:db8::10`.
- A **private IP** is used inside private networks.
- A **public IP** is routable on the internet.
- `127.0.0.1` is the IPv4 loopback address (localhost).

Useful commands:

```bash
ip addr
ip route
hostname -I
```

## 2. Subnet and gateway

A subnet divides a network into smaller networks. CIDR notation describes the network prefix, such as `192.168.1.0/24`.

A default gateway is the next-hop router used when a destination is outside the local network.

```bash
ip route
```

## 3. DNS

DNS (Domain Name System) translates domain names into IP addresses.

Examples:

```bash
nslookup example.com
dig example.com
getent hosts example.com
```

If a website cannot be reached by name, check DNS resolution separately from network connectivity.

## 4. Common protocols and ports

| Protocol/service | Common port | Purpose |
|---|---:|---|
| SSH | 22 | Secure remote shell |
| HTTP | 80 | Web traffic |
| HTTPS | 443 | Encrypted web traffic |
| DNS | 53 | Name resolution |
| FTP | 20/21 | File transfer (legacy; not encrypted by default) |
| SMTP | 25 | Mail transfer |
| MySQL | 3306 | MySQL database |
| PostgreSQL | 5432 | PostgreSQL database |
| RDP | 3389 | Remote desktop |

TCP and UDP are transport-layer protocols. TCP provides a connection-oriented, reliable byte stream. UDP is connectionless and has lower protocol overhead.

## 5. Connectivity and HTTP checks

```bash
ping -c 4 8.8.8.8
curl -I https://example.com
curl -v https://example.com
wget https://example.com
```

- `ping` tests reachability using ICMP; some networks block ICMP, so failure does not always mean the service is down.
- `curl -I` requests response headers.
- `curl -v` shows detailed connection and TLS information.
- `wget` downloads content.

## 6. Check listening ports and connections

```bash
ss -tulnp
ss -ltn
sudo lsof -i :8080
```

- `ss` displays sockets.
- `-t` TCP, `-u` UDP, `-l` listening, `-n` numeric output, `-p` process information.
- `lsof -i :8080` helps identify a process using port 8080.

## 7. Trace a network path

```bash
traceroute example.com
tracepath example.com
```

These tools show hops along a route. Some routers do not respond to trace probes, so asterisks do not always indicate a fault.

## 8. Firewall basics

A firewall controls allowed and denied network traffic. On Ubuntu, UFW is a convenient frontend:

```bash
sudo ufw status
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw enable
```

Before enabling a firewall on a remote server, ensure SSH is allowed so you do not lock yourself out. Cloud security groups and network ACLs can also control traffic.

## 9. Troubleshooting a service that is unreachable

Use a layered approach:

1. **Application:** Is the application running? Check its service status and logs.
2. **Listening port:** Run `ss -ltnp` and confirm the expected port.
3. **Local test:** Try `curl -v http://127.0.0.1:PORT`.
4. **Host firewall:** Check UFW or the host firewall rules.
5. **Cloud firewall:** Check security group or network ACL rules.
6. **DNS:** Use `dig` or `nslookup` to verify the hostname.
7. **Route:** Check `ip route` and test the destination.

A successful ping does not prove that an application port is open. Test the actual service port.

## Interview revision

**Q: What is DNS?**  
A: DNS translates human-readable domain names into IP addresses.

**Q: Difference between TCP and UDP?**  
A: TCP provides reliable, ordered delivery. UDP is connectionless and does not guarantee delivery or order.

**Q: What is a default gateway?**  
A: It is the router used to reach destinations outside the local network.

**Q: How do you check whether port 8080 is listening?**  
A: Use `ss -ltnp` or `sudo lsof -i :8080`.

**Q: Ping works but the website is unavailable. Why?**  
A: ICMP reachability does not confirm that DNS, the web server, TCP port 80/443 or the application is working.

---
