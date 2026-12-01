# Common Network Security Threats: DoS/DDoS, MITM, IP Spoofing and DNS Spoofing

**Oasis Infobyte SIP: Security Analyst Track, Task 4**

---

## 1. Introduction

Almost every service we depend on today, such as banking, email, hospitals, schools, and government portals, runs over networks that were designed decades ago, when trust between machines was assumed and security was not a priority. Attackers take advantage of this: a network attack can take a service offline, silently read or change private communications, or send users to a fake website without the victim noticing anything wrong. Because these attacks target the "plumbing" of the internet (traffic, addresses, and name lookups) rather than a single application, one successful attack can affect thousands or even millions of people at once. This report explains four common network threats (DoS/DDoS, Man-in-the-Middle, IP Spoofing, and DNS Spoofing), shows a real incident for each, and lists practical ways to reduce the risk.

---

## 2. Denial-of-Service (DoS) and Distributed Denial-of-Service (DDoS) Attacks

### How it works
A **DoS** attack tries to make a service unavailable by exhausting its resources: bandwidth, CPU, memory, or the number of connections it can handle. In a **DDoS** attack the traffic comes from many machines at once, usually a *botnet* (a network of infected devices controlled by the attacker), which makes it hard to block by filtering a single source. Common types include:

- **Volumetric floods**: overwhelm the target's bandwidth.
- **Protocol attacks**: such as SYN floods, which fill a server's table of half-open connections.
- **Application-layer attacks**: such as floods of HTTP requests that look like normal users.
- **Reflection/amplification**: the attacker sends small requests to third-party servers that send much larger replies to the victim (see Section 4).

### Real-world example: the Dyn attack (21 October 2016)
On 21 October 2016, Dyn, a company that provides DNS services for many large websites, was hit by a series of DDoS attacks in several waves. Many popular services that relied on Dyn, including Twitter, Netflix, Spotify, Reddit and GitHub, became unreachable for many users, mostly in the US. Dyn confirmed that the *Mirai* botnet was the primary source of the traffic; Mirai infected internet-connected cameras, DVRs and other IoT devices that still used default passwords, and an estimated 100,000 infected devices took part.

### Impact
- Websites and services became unavailable for hours, causing lost revenue, lost customer trust, and recovery costs.
- The attack showed that **one shared dependency (a DNS provider)** can become a single point of failure for many unrelated companies.
- Insecure consumer devices can be turned into weapons against third parties.

### Three mitigation strategies
1. **Use DDoS protection upstream:** a CDN or traffic-scrubbing service that absorbs and filters attack traffic before it reaches your network, in coordination with your ISP.
2. **Rate limiting and protocol hardening:** apply connection and request rate limits, enable SYN cookies, and use firewalls or a web application firewall (WAF) to drop obviously abusive traffic.
3. **Remove single points of failure and prepare:** use redundant providers (for example, more than one DNS provider), plan spare capacity, keep a written incident response plan, and secure your own devices (change default passwords, update firmware) so they cannot be recruited into a botnet.

---

## 3. Man-in-the-Middle (MITM) Attacks

### How it works
In a MITM attack the attacker secretly places themselves between two parties who think they are talking directly to each other. The attacker can **eavesdrop**, **steal credentials**, or **modify** the data in transit. Typical ways to get in the middle include:

- Rogue or "evil twin" Wi-Fi hotspots.
- ARP spoofing on a local network.
- DNS spoofing or redirecting traffic (see Section 5).
- Presenting a **fraudulent TLS certificate** so the browser believes it is talking to the real website.

### Real-world example: the DigiNotar breach (2011)
DigiNotar was a Dutch certificate authority (CA), a company trusted by browsers to issue certificates that prove a website's identity. In 2011 attackers broke into DigiNotar's systems and issued hundreds of fraudulent certificates, including one for `*.google.com` issued on 10 July 2011. According to the Fox-IT investigation report, close to 300,000 unique IP addresses requested Google services using the rogue certificate, and over 99% of them were in Iran. This indicates a large-scale MITM attack aimed at intercepting private communications such as Gmail. The fraudulent certificate was revoked on 29 August 2011, and Google, Microsoft and Mozilla then blocked all DigiNotar certificates.

### Impact
- Passwords and private emails of large numbers of users could be read without any visible warning.
- Trust in the certificate system was damaged, and DigiNotar lost its status as a trusted CA.
- It showed that encryption (HTTPS) is only as strong as the trust in the certificate that supports it.

### Three mitigation strategies
1. **Enforce HTTPS and strong certificate checking:** use TLS everywhere, enable HSTS so browsers refuse plain HTTP, and monitor Certificate Transparency logs for certificates issued for your domains without your knowledge.
2. **Protect users on untrusted networks:** avoid open public Wi-Fi for sensitive work, use a trusted VPN, and use WPA2/WPA3 on wireless networks.
3. **Harden the local network:** enable Dynamic ARP Inspection and DHCP snooping on switches, use 802.1X for port authentication, and segment the network so an attacker on one segment cannot easily reach others.

---

## 4. IP Spoofing

### How it works
IP spoofing means forging the **source address** in an IP packet so it appears to come from another machine. The IP protocol does not verify that the source address is genuine, so an attacker can send packets pretending to be someone else. It is used to:

- Hide the attacker's real location.
- Bypass simple filters that trust certain IP addresses.
- Direct unwanted replies to a victim, which is the basis of **reflection and amplification DDoS attacks**.

Spoofing works best with connectionless protocols like UDP, because there is no handshake that would reveal the forged address.

### Real-world example: the GitHub memcached attack (28 February 2018)
On 28 February 2018, GitHub was hit by what was then the largest publicly disclosed DDoS attack, peaking at about 1.35 Tbps. The attackers sent small requests to thousands of misconfigured, publicly exposed **memcached** servers on UDP port 11211, with the **source IP address forged to be GitHub's address**. Each server then sent a much larger reply (amplification of tens of thousands of times was reported) to GitHub. GitHub's site was unavailable or unstable for roughly nine minutes before traffic was redirected to Akamai's scrubbing service. No botnet was needed, only spoofing and open servers.

### Impact
- Large attacks become cheap for the attacker and hard to trace, since the traffic comes from innocent third-party servers.
- The victim cannot easily block the sources, because they are legitimate servers around the world.
- Network operators who do not filter spoofed traffic indirectly help make such attacks possible.

### Three mitigation strategies
1. **Ingress/egress filtering (BCP 38 / RFC 2827):** ISPs and network operators should drop packets leaving or entering their network with source addresses that do not belong there.
2. **Unicast Reverse Path Forwarding (uRPF) and ACLs on routers:** check that a packet's source address is reachable through the interface it arrived on, and block private or bogon address ranges from the internet.
3. **Do not trust IP addresses alone:** use cryptographic authentication (TLS, IPsec, SSH keys), use randomised TCP sequence numbers, and disable unnecessary UDP services, or never expose them to the internet (for example, memcached on UDP).

---

## 5. DNS Spoofing / Poisoning (bonus threat)

### How it works
The Domain Name System (DNS) translates names such as `example.com` into IP addresses. In **DNS spoofing or cache poisoning**, an attacker feeds a resolver a forged answer so that it stores a wrong IP address; every user of that resolver is then sent to the attacker's server, often a copy of the real site used to steal passwords or distribute malware. A related attack is **DNS hijacking**, where the attacker does not poison a cache but instead changes the DNS records themselves, for example by stealing the login of a domain registrar or DNS provider account.

A famous technical example is the 2008 cache-poisoning flaw found by researcher Dan Kaminsky, which led vendors to release patches that randomise the source port of DNS queries.

### Real-world example: the global DNS infrastructure hijacking campaign (2018-2019)
In January 2019, CISA warned of a global DNS infrastructure hijacking campaign. Using compromised credentials, the attackers changed the DNS records of organizations so that their domain names pointed to servers controlled by the attacker, which let them redirect and intercept web and mail traffic. CISA's Emergency Directive 19-01 required US federal agencies to take immediate actions, including auditing DNS records, changing DNS account passwords, and adding multi-factor authentication to DNS accounts. *(Note: this is a record-tampering/hijacking case rather than a cache-poisoning case, but the result for the victim is the same: users are silently sent to the wrong server.)*

### Impact
- Users end up at fake websites that look genuine, even when they typed the correct address.
- Email and web traffic can be intercepted, and attackers can obtain valid certificates for the hijacked domain, so the damage can continue after the DNS is fixed.
- A single poisoned resolver or compromised account can affect a whole organization or an ISP's customers.

### Three mitigation strategies
1. **Deploy DNSSEC:** digitally sign DNS records so resolvers can verify that answers are authentic and unmodified.
2. **Harden DNS servers and resolvers:** keep software patched, use random source ports and transaction IDs, restrict recursive resolution to trusted clients, and consider encrypted DNS (DoT/DoH) between clients and resolvers.
3. **Protect DNS accounts and monitor records:** enable multi-factor authentication and registry/registrar locks, use strong unique passwords, review DNS records regularly, and watch Certificate Transparency logs for unexpected certificates (as recommended by CISA).

---

## 6. Comparison Table

*(The ratings for difficulty and ease of mitigation are general judgements and vary with the specific attack and the organization.)*

| Threat | Main attack vector | Who is at risk | Difficulty to execute | Ease of mitigation |
|---|---|---|---|---|
| **DoS/DDoS** | Floods of traffic or requests from one or many sources (often botnets) | Websites, online services, DNS and cloud providers, any internet-facing system | Low to Medium (DDoS-for-hire services and leaked botnet code make it easy) | Medium (needs upstream protection and planning; hard to stop completely) |
| **MITM** | Rogue Wi-Fi, ARP spoofing, DNS redirection, fraudulent certificates | Users on public or poorly secured networks, organizations with weak internal network controls | Medium (attacker must get between the parties) | Medium to Easy (HTTPS/HSTS, VPN and switch security work well) |
| **IP Spoofing** | Forged source addresses in IP packets, especially UDP | Reflection victims, systems that trust IP addresses, ISPs and servers that can be used as reflectors | Low for sending spoofed packets; High for full two-way sessions | Medium (needs ISP cooperation: ingress/egress filtering) |
| **DNS Spoofing/Poisoning** | Forged DNS replies, compromised resolvers or compromised DNS/registrar accounts | Any user of an affected resolver; organizations with weak DNS account security | Medium to High (depends on method) | Medium (DNSSEC, patching, MFA on DNS accounts) |

---

## 7. Conclusion: Three Key Takeaways for a Network Administrator

1. **Assume the network is not trustworthy.** IP addresses, DNS answers and even Wi-Fi networks can be forged, so rely on encryption and authentication (TLS, DNSSEC, VPN, MFA) instead of trusting where a packet seems to come from.
2. **Prepare for availability attacks before they happen.** Use upstream DDoS protection, avoid single points of failure such as one DNS provider, and rehearse an incident response plan. Also secure your own devices and servers so they are not used against others.
3. **Reduce your attack surface and protect the basics.** Close or restrict unneeded services (such as exposed UDP services), keep DNS and network devices patched, change default credentials, protect DNS and certificate-related accounts with MFA, and monitor logs and certificate records so that tampering is detected early.

---

## 8. References

1. Fox-IT, *Interim Report: DigiNotar Certificate Authority Breach "Operation Black Tulip"*, 5 September 2011. https://www.sec.gov/Archives/edgar/data/1044777/000119312511241796/dex992.htm
2. ENISA, *Operation Black Tulip: Certificate authorities lose authority.* https://www.enisa.europa.eu/media/news-items/operation-black-tulip
3. GitHub Engineering, *February 28th DDoS Incident Report*, 1 March 2018. https://github.blog/2018-03-01-ddos-incident-report/
4. CISA, *DNS Infrastructure Hijacking Campaign* (Alert AA19-024A), January 2019. https://www.cisa.gov/news-events/cybersecurity-advisories/aa19-024a
5. CISA, *Emergency Directive 19-01: Mitigate DNS Infrastructure Tampering*, 22 January 2019, and *CISA Insights: Mitigate DNS Infrastructure Tampering*. https://cisa.gov/news-events/alerts/2019/01/22/cisa-emergency-directive-dns-infrastructure-tampering
6. Dark Reading, *DDoS On Dyn Used Malicious TCP, UDP Traffic*, October 2016. https://www.darkreading.com/attacks-breaches/ddos-on-dyn-used-malicious-tcp-udp-traffic-/d/d-id/1327309
7. P. Ferguson and D. Senie, *RFC 2827 / BCP 38: Network Ingress Filtering: Defeating Denial of Service Attacks which employ IP Source Address Spoofing*, IETF, 2000. https://www.rfc-editor.org/rfc/rfc2827
8. NIST, *SP 800-189: Resilient Interdomain Traffic Exchange: BGP Security and DDoS Mitigation*, 2019. https://csrc.nist.gov/publications/detail/sp/800-189/final
9. MITRE ATT&CK: *Network Denial of Service (T1498)* and *Adversary-in-the-Middle (T1557)*. https://attack.mitre.org
