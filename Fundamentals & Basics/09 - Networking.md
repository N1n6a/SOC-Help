# Networking (TCP vs UDP, Important Common Ports, IP, DNS, HTTP/HTTPS)

### Networking  
Every alert you'll ever look at has something to do with network. Someone connected somewhere, something resolved a name, a file was downloaded over a web request. If you don't understand how devices talk to each other, logs are just walls of numbers. Once you do, they turn into a story!    

### The Big Picture 
Before the individual topics, here's what happens when a user opens a website.  
1. The computer asks a DNS "What's the IP of example.com?"  
2. A TCP Handshake occurs, and it connects to that IP on port 443 (You'll understand ports further down.)   
3. Both sides agree on encryption (TLS). (This is the "S" in HTTPS).    
4. The browser sends a request, and the server responds.    

Each of those steps leaves a trace in a different log (DNS logs, firewall logs, proxy logs, web server logs). As an analyst, you'll connect those traces into one timeline. Keep the flow in your head! 

### IP Addresses    
It identifies a device on a network.    
IPv4 is still the most common in logs, with IPv6 growing more & more everyday.  

#### Public vs Private
As IPv4 addresses started to run out, providers started relying on NAT/PAT and private addresses.   
Private addresses are used in internal networks and aren't routable on the internet, meanwhile public addresses area reachable on the internet, and each is unique worldwide.   
Here's a table of most known IPv4 private addresses :
| Range | Type |
| :---  | ---: |
| 10.0.0.0/8 | Private |
| 172.16.0.0/12 to 172.31.x.x | Private | 
| 192.168.0.0/16 | Private |
| 127.0.0.0/8 | Loopback |
| 169.254.0.0/16 | Link-Local/APIPA |
| 100.64.0.0/10 | Carrier-grade NAT |  

You've also been seein 192.0.2.x , 198.51.100.x , 203.0.113.x in this repo's examples. These are reserved documentation ranges, which are safe to use in examples because they never belong to anyone real. 

#### Why it matters
**Internal → External** traffic usually means a host reaching out to the internet or the device is part of a botnet.    
**External → Internal** traffic could be someone outside connecting in, such as brute force or exploitation.    
**Internal → Internal** traffic means hosts are talking to each other. This could be normal, or lateral movement.   
Always ask in which direction this was, and if it was normal for this host. 

#### CIDR & Subnets

A CIDR, such as /24, is a subnet mask in short form, and it tells you how many addresses are in the network.    
A subnet is a smaller section of the network. Companies split networks into subnets. You can guess a lot about a device just from its IP range. It also matters for firewall rules and for spotting when something is where it shouldn't be.

#### Static vs Dynamic
**Static** is manually assigned and doesn't change. It is common for servers.   
**Dynamic** is automatically assigned by a DHCP server. It's common for end devices.    


#### NAT
Network Address Translation lets many private devices share one public IP. The router/firewall swaps the internal address for its public one when traffic leaves.   
If you see a malicious external IP in a log, you might only see your firewall's public IP on the other side. To know which internal host was behind it, you need the NAT logs, or the firewall/proxy logs inside the NAT.   

An IP will only tell you where the traffic came from, not who did it. Be careful with conclusions : VPNs, proxies, Tor hide the real source. Shared IPs mean many people share one address. Geolocation is approximate; It often shows the ISP's location, not the person's. A "bad" IP may be innocent; It could be a compromised device, a hosting provider, or a reused address that changed hands.  

#### Ports
Ports tell the machine which service or program the traffic is for. They're numbered 0 to 65535.    
An IP and Port together is callet a socket, written like 203.0.113.231:443.

##### Source vs Destination Ports
Destination : The service you're connecting to (443, if you're connecting to HTTPS).    
Source : A random high port your computer picks for this connection. It's temporary and usually not meaningful. 

##### Common Ports
| Port | Protocol | Use | SOC Notes |
| :--- | --- | --- | ---: |
| 20/21 | FTP | File Transfer | Unencrypted; Credentials travel in plain text | 
| 22 | SSH | Secure Remote Login | Target of brute force | 
| 23 | Telnet | Old Remote Login | Unencrypted | 
| 25 | SMTP | Email between servers | Spam, phishing, mail relay abuse | 
| 53 | DNS | Name Resolution | Abused for tunneling and C2 |
| 67/68 | DHCP | IP Assignment | Rogue DHCP servers can redirect traffic | 
| 80 | HTTP | Unencrypted web | Common for web attacks and malware downloads |
| 88 | Kerberos | Windows authentication | Kerberos attacks |
| 110/143 | POP3/IMAP | Email Retrieval | Unencrypted by default | 
| 123 | NTP | Time Sync | Abused in DDoS amplification |
| 135, 137-139 | RPC/NetBIOS | Windows Networking | Legacy and lateral movement targets |
| 161 | SNMP | Device monitoring | Weak community strings get abused |
| 389/636 | LDAP/LDAPS | Directory services (AD) | Reconnaissance of AD | 
| 443 | HTTPS | Encrypted web | Used by everything, including malware |
| 445 | SMB | Windows file Sharing | Ransomware spread, lateral movement |
| 465/587 | SMTPS/Submission | Secure email sending | Used by mail clients |
| 514 | Syslog | Log forwarding | Often how logs reach your SIEM |
| 993/995 | IMAPS/POP3S | Secure email retrieval | |
| 1433/3306/5432 | MSSQL/MySQL/PostgreSQL | Databases | Should rarely be exposed to the internet |
| 3389 | RDP | Windows remote desktop | Very common brute force and ransomware entry point |
| 5985/5986 | WinRM | Windows Remote Managament | Used for lateral movement |
| 8080/8443 | Alt HTTP/HTTPS | Alternate web ports | Proxies, admin panels, test servers | 

You don't need the whole table on day one. Just know 22, 53, 80, 443, 445, 3389, because these show up in a lot of alerts.  
However, they're just conventions; They don't guarantee what's running on it. Nothing stops anyone from running a web server on port 22 or SSH on 8080. Why does thi matter?    
Attackers use common ports to blend in. Malware calling home over 443 or 53 looks like normal traffic, doesn't it? They also use unusual ports, and some tools have well-known defaults (4444 for Metasploit), so take this as indicators.
Services get moved on purpose to reduce noise. That's not security by itself, but it's common.

So, only take the ports as a clue to what the traffic probably is, not proof. Look at the actual content and behavior when you can! :D

##### Port States
**Open** : Service is listening and responding  
**Closed** : Reachable, but nothing is listening    
**Filtered** : A firewall is blocking or dropping it, so there's no clear answer    
A port scan is classic recon. It's a threshold detection candidate, since lots of connection attempts to different ports in a short time is rarely normal!

##### Checking Port States
On ***Linux***, you can see which ports your machine is listening on with:
> ss -tuln  
And if you want to see which programs own the connections :
> sudo ss -tunap

On ***Windows***, you can see both Process IDs and the ports with:  
> netstat -ano  


### TCP vs UDP

#### TCP
Connection-oriented and reliable. It sets up a connection, makes sure data arrives, in order, and resends anything that gets lost.  
Before any data moves, TCP sets up a connection:
1. SYN : Client sends a SYN flag, sets up a connection. 
2. SYN-ACK : Server agrees to connect.  
3. ACK : Client connects.   
When done, the connection is closed with a FIN flag, or aborted suddenly with RST.  

##### In Investigation
- Many SYNs, no completed handshakes across many ports highly suggest a SYN scan; a stealthy port scanning technique.   
- Huge floods of SYNs to one server are likely a SYN flood; a DDoS attempt. 
- Lots of RSTs in response suggest a target is rejecting connections, which means closed ports. 
- A completed handshake followed by data is a real connection, which matters when deciding if an attack actually connected. 

TCP is used for web, email, SSH, file transfer, databases, and anything else in which accuracy matters. 

#### UDP
Connectionless and best-effort. It just sends data without a handshake and without checking if it arrived. It's faster and has less overhead, which suits things where speed matters more than perfection (A dropped packet in a video call isn't worth waiting for!)   
Used for DNS, DHCP, NTP, SNMP, VoIP, video streaming, online games, syslog, and QUIC/HTTP/3, which runs on UDP port 443.

##### In Investigation  
- No handshake means no connection to track, so logs and detections are trickier. Tools often guess a "session" from timing.    
- Since there's no handshake, it's easier to spoof an IP address.   
- An attacker sends a tiny request to a UDP service (like DNS or NTP) with the victim's spoofed IP, and the service sends a much larger response to the victim. That's how big DDoS attacks work.   
- UDP scans are slower and less reliable, because no response doesn't tell you if a port is closed, filtered, or ignoring you.  


### DNS
The Domain Name System is the internet's phonebook. I'm sure you've heard it maps domains to their IP addresses, but there's more to it, and it's incredibly important for SOC work, because almost everything starts with a DNS lookup.    

#### How DNS lookup works
Search for www[.]example[.]com:
1. DNS looks up in its local cache if it has recently looked it up. If yes, done.
2. Your computer asks its configured DNS server (Likely from your ISP, company, or something like 8.8.8.8).
3. If the resolver (ISP DNS) doesn't know, it asks a root server. Who handles .com?
4. The .com server directs the DNS to a server, to ask for the domain "example.com"
5. This server knows the real answer and returns the IP.    
6. The resolver gives the answer to your computer and caches it for a while.    

#### Common DNS Record Types

| Record | Purpose | Example |
| :--- | --- | ---: |
| A | Domain → IPv4 | example.com → 93.184.216.34 |
| AAAA | Domain → IPv6 | example.com → 2606:2800::1 |
| CNAME | Alias pointing to another domain | www.example.com → example.com |
| MX | Mail servers for the domain | Where email gets delivered | 
| TXT | Free text (SPF,DKIM,Verification) | Email authentication; also abused for data hiding |
| NS | Name servers for the domain | Who's in charge of the domain |
| PTR | IP to Domain | Reverse lookup | Used in investigation to identify an IP |
| SOA | Administrative info about the zone | |

Usually runs on UDP port 53, but switches to TCP port 53 for large responses and zone transfers. There're also encrypted versions; DoT (DNS over TLS, port 853) and DoH (DNS over HTTPS, port 443). 
They're good for privacy, but it can hide DNS traffic from your monitoring.

#### Why it matters
Attackers need DNS too, and that's where you catch them :D

Phishing sites and malware downloads rely on domains. Looking up a domain on VirusTotal is a classic IoC check! They also often use domains that were just created, and brand new domains are suspicious. Fast flux is also used (A domain whose IP keeps changing quickly).    
They use DNS tunneling. And if they don't, then you probably do. It hides data inside DNS queries. Signs are very long or random subdomains, an unusually high volume of queries to one domain, and lots of TXT records.    
DNS Spoofing is also one of their attacks, in which they trick a resolver into returning a fake IP, so users land on a malicious site.

##### Looking it up
On Linux :
> dig example.com

On Windows : 
> nslookup example.com

### HTTP & HTTPS
This is where it gets a bit boring for some people.
HTTP is how browsers and servers exchange web content. It's a response/request model.
Everybody knows the difference between them; HTTP is not encrypted, on port 80. HTTPS is wrapped in TLS, port 443.

#### Request/Response Anatomy
The following is a request :
> GET /login HTTP/1.1
> Host: example.com
> User-Agent: Mozilla/5.0
> Cookie: session=abc123

This is a response : 
> HTTP/1.1 200 OK
> Content-Type: text/html
> Set-Cookie: session=abc123
>
> <html>...</html>

Each request has a method (what to do), a path (what resource), headers (extra info), and optionally a body.    

#### HTTP Methods
| Method | Purpose|
| :--- | ---: |
| GET | Request data |
| POST | Send data |
| PUT | Upload or replace a resource |
| DELETE | Remove a resource |
| HEAD | Like GET, but only the headers |
| OPTIONS | Ask what's allowed | 

If you get an unexpected PUT or POST to a weird path on a web server, it can indicate someone trying to upload a web shell (malicious program that gives remote, browser-based admin controls over the server).


#### Important Headers 

| Header | What it tells | 
| :--- | ---: |
| Host | Which website the request is for |
| User-Agent | The client software (browser, curls, etc) |
| Referer | Where the request came from |
| Cookie | Session or identity information |
| Content-Type | What kind of data is in the body |
| Authorization | Credentials or tokens |
| X-Forwarded-For | The original client IP when the request passed through a proxy or load balancer |

The User-Agent is a favourite, because scripts and attack tools often have a very recognizable one (Such as scanner like sqlmap, for example.)

#### Status codes
The server's response always includes a status code, and the first digit tells you the category :D

| Range | Meaning |
| :--- | ---: |
| 1xx | Informational |
| 2xx | Success |
| 3xx | Redirection |
| 4xx | Client Error |
| 5xx | Server Error |

And here are some codes you'll often find :)    

200 means success. The request worked. (If it was an attack, it may have succeeded. Don't be happy yet, look into it further.)  
301/302 is redirection. It's often normal, but also used in phishing and malicious redirect chains. 
400 : Bad request. A malformed request can be a probing sign.   
401 : Unauthorized. Needs authentication. You can already get it that many of these in a row is a brute force ;)    
403 means forbidden. Authentication or not, access is denied.   
404 (which we know since we were kids) means not found. 
429 is a "too many requests" error. This happens when rate limiting kicks in.   
500 means server error, and 503 is service unavailable. 

#### Reading a web log

> 203.0.113.50 - - [05/Oct/2026:23:20:11 +0000] "GET /admin HTTP/1.1" 404 196 "-" "Mozilla/5.0"

The client IP is **203.0.113.50**, accessed on the **5th of October 2026, at 23:20:11 UTC time**. Data was attempted to extract as admin, but failed (Code **404**). The response size was **196** in bytes. The User-Agent was **Mozilla/5.0**.    

#### HTTPS & TLS

HTTPS = HTTP + TLS. 
TLS does 3 things:
1. Encrypts the traffic, so nobody in the middle can read it.   
2. Authenticates the server, so you know it's really example.com.  
3. Protects integrity, so the data can't be quietly changed on the way. 

##### TLS Handshake
The client says hello and lists the encryption methods it supports. The server replies with its certificate.   
The client checks that the certificate is valid and trusted, and then both sides agree on session keys, and from here on everything is encrypted.   

###### Certificates
A certificate is like a server's ID card. It's issued by a trusted Certificate Authority (CA).  
It contains the domain name, who issued it, and its validity dates.
As an analyst, watch for expired or self-signed certificates, mismatched domain names, very new certificates (especially on a suspicious domain), and unusual issuers. 
Some CA issuers : Let's Encrypt, GlobalSign, Sectigo, GoDaddy Group, DigiCert Group.    

#### HTTPS isn't safe and the visibility problem

This is one of the most important points on this page. The padlock only means the connection is encrypted, not that it's trustworthy.   
Phishing sites use HTTPS all the time, because certificates are free and easy to get. Malware C2 traffic often uses HTTPS on port 443 to blend in with normal browsing. 
Due to HTTPS being encrypted, a SOC can't exactly see the content of the traffic by default. You can still usually see the source & destination IPs and ports, domain names, certificate details, traffic size, timing, patterns, and fingerprints of the TLS client.   
To see the actual content, organizations sometimes use TLS inspection (A proxy decrypts, inspects, and re-encrypts the traffic once again). It's powerfl, but it has privacy and legal implications, and it isn't deployed everywhere. This is also why the Endpoint (EDR) and DNS data matter so much; THEY SEE WHAT THE NETWORK CAN'T!!