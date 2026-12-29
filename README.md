# Network Traffic Analysis Using Wireshark

## Project Overview

This project demonstrates the practical application
of networking and cybersecurity knowledge through
hands-on network traffic capture and analysis using
Wireshark.

The investigation examines ICMP, DNS, TCP, TLS,
and HTTP communication, with an emphasis on protocol
behavior, packet inspection, security interpretation,
and technical documentation relevant to Security
Operations Center (SOC) environments.

## Project Status

**Complete**

## Key Findings

| Protocol | Key Finding | Security Relevance |
|---|---|---|
| ICMP | Four successful echo exchanges with 0% observed packet loss | Connectivity verification and reconnaissance awareness |
| DNS | Successful A and AAAA record resolution over IPv4 | Domain activity monitoring and suspicious DNS identification |
| TCP | Successful three-way handshake and orderly connection termination | Connection tracking and abnormal traffic identification |
| TLS | TLS 1.3 negotiation with AES-256-GCM and hybrid post-quantum key establishment | Cryptographic negotiation and encrypted traffic analysis |
| HTTP | Successful GET request with readable headers and 577 bytes of HTML content | Cleartext communication and potential data exposure |

## Table of Contents

- [Project Objectives](#project-objectives)
- [Tools and Technologies](#tools-and-technologies)
- [Lab Environment](#lab-environment)
- [Network Traffic Analysis](#network-traffic-analysis)
  - [ICMP Investigation](#icmp-traffic-investigation)
  - [DNS Investigation](#dns-traffic-investigation)
  - [TCP Three-Way Handshake](#tcp-three-way-handshake-investigation)
  - [TLS and HTTPS Investigation](#tls-and-https-traffic-investigation)
  - [HTTP Investigation](#http-traffic-investigation)
- [Investigation Findings](#investigation-findings)
- [Project Reflection](#project-reflection-and-practical-application)

## Project Objectives

- Capture network traffic in a controlled environment.
- Identify common network protocols.
- Analyze DNS queries and responses.
- Examine the TCP three-way handshake.
- Analyze encrypted and unencrypted traffic.
- Apply Wireshark display filters.
- Document observations and investigation findings.

## Tools and Technologies

- Wireshark
- Windows 11
- Kali Linux
- VirtualBox
- TCP/IP
- DNS
- HTTP/HTTPS

## Lab Environment

All network traffic captures and protocol investigations
were conducted within a controlled virtualized lab
environment using Kali Linux and Oracle VirtualBox.

### Environment Configuration

| Component | Configuration |
|---|---|
| Host Operating System | Windows 11 |
| Virtualization Platform | Oracle VirtualBox |
| Guest Operating System | Kali Linux |
| Network Adapter Mode | NAT |
| Network Interface | eth0 |
| Virtual Machine IPv4 Address | 10.0.2.16 |
| Packet Analysis Tool | Wireshark 4.4.7 |
| Traffic Generation Tools | ping, nslookup, curl |

### Network Configuration

The Kali Linux virtual machine was configured to use
Network Address Translation (NAT) through VirtualBox.

This configuration allowed the virtual machine to
communicate with external network resources without
being directly exposed to unsolicited inbound
connections under the default NAT configuration.

Wireshark was configured to capture traffic on the
eth0 network interface, allowing inspection of inbound
and outbound communication associated with the
virtual machine.

### Privacy and Security Considerations

Network traffic was generated through intentional
requests to publicly accessible internet resources
for educational and protocol analysis purposes.

MAC addresses and potentially identifying network
information were redacted from supporting screenshots
where appropriate.

Raw packet capture files were excluded from the public
project documentation to reduce the risk of unintended
information disclosure.


## Network Traffic Analysis

### ICMP Traffic Investigation

#### Objective

The objective of this investigation was to capture and
analyze ICMP traffic to establish normal network
communication behavior.

#### Methodology

1. Launched Wireshark on a Kali Linux virtual machine.
2. Selected the eth0 network interface for packet capture.
3. Generated ICMP traffic using the ping command.
4. Stopped the capture after receiving four responses.
5. Applied the `icmp` display filter.
6. Examined packet headers, identifiers, sequence numbers,
   source addresses, destination addresses, and response times.

#### Findings

| Metric | Result |
|--------|--------|
| Total packets captured | 16 |
| ICMP packets identified | 8 |
| Echo requests | 4 |
| Echo replies | 4 |
| Observed packet loss | 0% |
| First response time | 8.249 ms |

All four ICMP Echo Requests received corresponding Echo
Replies. The source and destination addresses were reversed
in each reply, and the identifiers and sequence numbers
allowed each communication exchange to be correlated.


#### Supporting Evidence

##### Figure 1: ICMP Traffic Capture

![ICMP Traffic Capture](Screenshots/icmp-traffic-capture.png)

The capture displays four ICMP Echo Requests and four corresponding Echo Replies using the `icmp` display filter.

<details>

<summary><b>View Detailed ICMP Packet Analysis (Figures 2–3)</b></summary>

##### Figure 2: ICMP Echo Request

![ICMP Echo Request](Screenshots/icmp-echo-request.png)

Frame 5 displays an ICMP Type 8, Code 0 Echo Request originating from the Kali Linux virtual machine.

##### Figure 3: ICMP Echo Reply

![ICMP Echo Reply](Screenshots/icmp-echo-reply.png)

Frame 6 displays the corresponding ICMP Type 0, Code 0 Echo Reply. The matching identifier and sequence number correlate the response with the original request. Wireshark recorded a response time of 8.249 milliseconds.

</details>

*Note: MAC addresses have been redacted from the packet details for privacy.*


#### Security Interpretation

The captured traffic was consistent with normal network
connectivity testing. Establishing a baseline of legitimate
ICMP behavior can assist security analysts in recognizing
unusual communication patterns during network investigations.


### DNS Traffic Investigation

#### Objective

The objective of this investigation was to capture and
analyze DNS traffic, examine the domain name resolution
process, and compare IPv4 and IPv6 DNS resource records.

#### Methodology

1. Started a new Wireshark capture on the eth0 interface.
2. Executed `nslookup google.com` in the Kali Linux terminal.
3. Stopped the capture and applied the `dns` display filter.
4. Identified A and AAAA queries and their corresponding
   responses.
5. Examined IPv4 headers, UDP ports, DNS transaction IDs,
   flags, resource records, and response codes.
6. Compared response times, record sizes, and TTL values.

#### Findings

| Metric | A Record | AAAA Record |
|--------|----------|-------------|
| Query frame | 1 | 3 |
| Response frame | 2 | 4 |
| Transaction ID | 0xc9b1 | 0xd25d |
| Client source port | 52973 | 36585 |
| DNS destination port | 53 | 53 |
| Queried domain | google.com | google.com |
| Transport protocol | UDP | UDP |
| Response code | 0 - No error | 0 - No error |
| Resolved address | 142.250.177.238 | 2607:f8b0:4009:813::200e |
| DNS record TTL | 93 seconds | 88 seconds |
| Record data length | 4 bytes | 16 bytes |
| Response frame size | 86 bytes | 98 bytes |
| Response time | 8.886 ms | 8.572 ms |

Both DNS queries received successful responses. Each query
was correlated with its response using a matching
transaction ID and reversed source and destination ports.

Although the AAAA query requested an IPv6 address, both
DNS exchanges were transported over IPv4.

The AAAA response frame was 12 bytes larger than the A
response frame, consistent with the difference between
a 4-byte IPv4 address and a 16-byte IPv6 address.

#### Supporting Evidence

##### Figure 4: DNS Traffic Capture

![DNS Traffic Capture](Screenshots/dns-traffic-capture.png)

The packet capture shows two complete DNS transactions:
one A record lookup and one AAAA record lookup.

<details>

<summary><b>View Detailed DNS Packet Analysis (Figures 5–8)</b></summary>

##### Figure 5: DNS A Record Query

![DNS A Query](Screenshots/dns-a-query.png)

Frame 1 shows a standard DNS query requesting the IPv4
address associated with google.com. The transaction ID
is 0xc9b1, and recursion is requested.

##### Figure 6: DNS A Record Response

![DNS A Response](Screenshots/dns-a-response.png)

Frame 2 contains the corresponding successful response,
returning the IPv4 address 142.250.177.238 with a
DNS record TTL of 93 seconds.

##### Figure 7: DNS AAAA Record Query

![DNS AAAA Query](Screenshots/dns-aaaa-query.png)

Frame 3 shows a separate DNS query requesting the IPv6
address associated with google.com. The transaction ID
is 0xd25d.

##### Figure 8: DNS AAAA Record Response

![DNS AAAA Response](Screenshots/dns-aaaa-response.png)

Frame 4 returns the IPv6 address
2607:f8b0:4009:813::200e with a DNS record TTL of
88 seconds and a resource record data length of 16 bytes.

</details>

*Note: MAC addresses and the configured DNS resolver's
IP address have been redacted for privacy.*

#### Security Interpretation

The captured DNS traffic was consistent with normal
domain name resolution. Both queries received successful
responses with matching transaction IDs and no DNS errors.

Traditional unencrypted DNS traffic exposes queried
domain names and returned addresses within packet
captures. Security analysts can use this information to
investigate suspicious domain lookups, potential
command-and-control communications, and unusual DNS
activity.

This investigation established a small baseline of
legitimate DNS behavior. Additional traffic collection
and contextual analysis would be necessary to identify
meaningful deviations from normal behavior.

### TCP Three-Way Handshake Investigation

#### Objective

Capture and analyze a TCP three-way handshake to understand how network connections are established, how sequence and acknowledgment numbers are used, and how TCP options are advertised during connection establishment.

#### Methodology

1. Started a Wireshark capture on the Kali Linux eth0 interface.
2. Initiated an HTTPS connection to google.com using curl.
3. Stopped the packet capture.
4. Applied the following Wireshark display filter:

   ```wireshark
   tcp.port == 443
   ```

5. Identified the SYN, SYN-ACK, and ACK packets.
6. Examined IPv4 headers, TCP flags, sequence numbers, acknowledgment numbers, TCP options, and response times.

#### Findings

| Field | Observed Value |
|---|---|
| Client IP Address | 10.0.2.16 |
| Remote IP Address | 142.250.177.238 |
| Client Port | 53646 |
| Destination Port | 443 |
| Transport Protocol | TCP |
| TCP Stream | 0 |
| Handshake Duration | 10.147 ms |
| Connection Establishment | Successful |

The following packets were identified as part of the TCP three-way handshake:

| Frame | Direction | TCP Flags | Sequence | Acknowledgment |
|---|---|---|---|---|
| 3 | Client to remote endpoint | SYN | 0 | 0 (ACK flag not set) |
| 4 | Remote endpoint to client | SYN, ACK | 0 | 1 |
| 5 | Client to remote endpoint | ACK | 1 | 1 |

Sequence and acknowledgment numbers are displayed using Wireshark's relative numbering.

The initial SYN packet established the client's starting sequence number. The SYN-ACK packet acknowledged the client's request and introduced the responding endpoint's sequence number. The final ACK acknowledged the SYN-ACK, successfully completing the TCP handshake.

##### TCP Options Analysis

| TCP Option | Client SYN | Responding SYN-ACK |
|---|---|---|
| Maximum Segment Size (MSS) | 1460 bytes | 1460 bytes |
| SACK Permitted | Yes | No |
| TCP Timestamps | Yes | No |
| Window Scaling | Yes | No |

The client advertised multiple TCP capabilities during connection establishment. However, the responding SYN-ACK packet contained only the Maximum Segment Size option.

Inspection of the final ACK packet confirmed that window scaling was not used in the observed connection.

#### Supporting Evidence

##### Figure 9: TCP Connection Capture

![TCP Connection Capture](Screenshots/tcp-connection-capture.png)

The `tcp.port == 443` display filter reveals the observed
connection establishment, TLS communication, and
connection termination.

In this capture, the `tcp.stream eq 0` display filter
can be used to isolate this specific TCP conversation.

<details>

<summary><b>View Detailed TCP Handshake Analysis (Figures 10–12)</b></summary>

##### Figure 10: TCP SYN Packet

![TCP SYN Packet](Screenshots/tcp-syn.png)

Frame 3 displays the initial TCP SYN packet originating
from the Kali Linux virtual machine. The SYN flag is set,
the destination port is 443, and the client advertises
several TCP options.

##### Figure 11: TCP SYN-ACK Packet

![TCP SYN-ACK Packet](Screenshots/tcp-syn-ack.png)

Frame 4 displays the responding SYN-ACK packet.
Both the SYN and ACK flags are set. Wireshark's
SEQ/ACK analysis identifies frame 3 as the acknowledged
packet, with a response time of approximately 10.109 ms.

##### Figure 12: TCP ACK Packet

![TCP ACK Packet](Screenshots/tcp-ack.png)

Frame 5 displays the final ACK packet. The ACK flag
is set, and both relative sequence and acknowledgment
numbers are 1. Wireshark confirms that frame 4 was
acknowledged, completing the handshake.

</details>

*Note: MAC addresses have been redacted from the packet
detail screenshots to protect lab environment information.*

#### Security Interpretation

Understanding normal TCP connection establishment is important for identifying abnormal network behavior in a Security Operations Center (SOC).

Repeated SYN packets without corresponding completed handshakes may indicate port scanning, SYN flood activity, connectivity issues, or firewall restrictions. Unexpected TCP reset packets may also warrant further investigation depending on the communication context.

In this investigation, all three stages of the TCP handshake were observed in the expected order. No abnormal handshake behavior was identified within the analyzed connection.

Although the successful handshake confirms TCP connectivity, it does not independently establish that the subsequent communication is secure or legitimate.

### TLS and HTTPS Traffic Investigation

#### Objective

Analyze Transport Layer Security (TLS) communication to understand cryptographic negotiation, key establishment, encrypted application data, and the limitations of passive network traffic analysis within a Security Operations Center (SOC).

#### Methodology

1. Reused the previously captured HTTPS connection to google.com.
2. Applied the following Wireshark display filter:

   ```wireshark
   tls
   ```

3. Identified the Client Hello and Server Hello messages.
4. Examined supported TLS versions, cipher suites, and handshake extensions.
5. Compared the cryptographic options offered by the client with those selected by the server.
6. Examined hybrid post-quantum key exchange parameters.
7. Identified TLS fingerprints and encrypted application data.
8. Evaluated which network information remained accessible without decrypting the traffic.

#### Findings

| Field | Observed Value |
|---|---|
| Client IP Address | 10.0.2.16 |
| Remote IP Address | 142.250.177.238 |
| Client Port | 53646 |
| Destination Port | 443 |
| Destination Hostname (SNI) | google.com |
| Negotiated TLS Version | TLS 1.3 |
| Selected Cipher Suite | TLS_AES_256_GCM_SHA384 |
| Cipher Suite Identifier | 0x1302 |
| Selected Key Exchange Group | X25519MLKEM768 |
| ALPN Protocol Offered | HTTP/1.1 |
| TLS Compression Method | Null |
| Client Hello Frame | 6 |
| Server Hello Frame | 9 |

##### Client Hello Analysis

The Client Hello contained the cryptographic capabilities advertised by the client during TLS connection establishment.

| Parameter | Observed Value |
|---|---|
| Supported TLS Versions | TLS 1.3, 1.2, 1.1, and 1.0 |
| Advertised Cipher Suites | 91 |
| Supported Key Exchange Groups | 8 |
| Prepared Key Shares | 2 |
| Session ID Length | 32 bytes |
| Server Name Indication | google.com |

The client advertised the following TLS 1.3 cipher suites:

| Cipher Suite | Identifier |
|---|---|
| TLS_AES_256_GCM_SHA384 | 0x1302 |
| TLS_CHACHA20_POLY1305_SHA256 | 0x1303 |
| TLS_AES_128_GCM_SHA256 | 0x1301 |

The client also advertised legacy cipher suites, including anonymous Diffie-Hellman options. However, the presence of these options does not establish that they were used during the observed connection.

The legacy version fields displayed within the TLS record and handshake headers serve compatibility purposes. The supported_versions extension was examined to determine the versions actually advertised and selected.

##### Server Hello and Cryptographic Negotiation

The Server Hello identified the cryptographic parameters selected for the connection.

| Parameter | Client Hello | Server Hello |
|---|---|---|
| TLS Versions | 4 advertised | TLS 1.3 |
| Cipher Suites | 91 advertised | TLS_AES_256_GCM_SHA384 |
| Supported Key Exchange Groups | 8 advertised | X25519MLKEM768 selected |
| Prepared Key Shares | 2 | 1 corresponding server share |

The selected cipher suite uses AES-256-GCM for authenticated encryption and SHA-384 within the TLS key derivation and handshake verification processes.

A Change Cipher Spec message was also observed. In TLS 1.3, this message serves a legacy compatibility function rather than initiating encryption.

##### Hybrid Post-Quantum Key Exchange

The server selected X25519MLKEM768, a hybrid key establishment mechanism that combines traditional elliptic-curve cryptography with post-quantum cryptography.

| Component | Client Key Share | Server Key Share |
|---|---|---|
| X25519 | 32 bytes | 32 bytes |
| ML-KEM-768 | 1184 bytes | 1088 bytes |
| Total | 1216 bytes | 1120 bytes |

The client and server exchange different cryptographic material while independently deriving matching shared secrets.

This hybrid approach combines established classical cryptography with a mechanism designed to resist attacks from future quantum computers.

##### Encrypted Application Data Analysis

Frame 14 contained an encrypted TLS record transmitted from the client to the remote endpoint.

| Field | Observed Value |
|---|---|
| Frame Number | 14 |
| Total Frame Length | 151 bytes |
| Ethernet Header | 14 bytes |
| IPv4 Header | 20 bytes |
| TCP Header | 20 bytes |
| TCP Payload | 97 bytes |
| TLS Record Header | 5 bytes |
| Encrypted TLS Record Body | 92 bytes |
| TLS Outer Content Type | Application Data (23) |
| TCP Flags | PSH, ACK |
| Identified Application Protocol | HTTP |

Although Wireshark identified HTTP as the associated application protocol, the actual HTTP request contents were not readable without the appropriate TLS decryption secrets.

TLS 1.3 also uses the outer Application Data content type for encrypted handshake messages. Consequently, this label alone does not establish the exact contents of an encrypted record.

#### Supporting Evidence

##### Figure 13: TLS Traffic Capture

![TLS Traffic Capture](Screenshots/tls-traffic-capture.png)

The `tls` display filter identifies the Client Hello,
Server Hello, Change Cipher Spec messages, and
encrypted TLS records within the captured connection.

<details>

<summary><b>View Detailed TLS Negotiation and Packet Analysis (Figures 14–18)</b></summary>

##### Figure 14: TLS Client Hello

![TLS Client Hello](Screenshots/tls-client-hello.png)

Frame 6 displays the initial Client Hello, including
the client's advertised cryptographic capabilities,
session identifier, handshake extensions, and
TLS fingerprints.

##### Figure 15: Client Cipher Suites

![TLS Client Cipher Suites](Screenshots/tls-client-cipher-suites.png)

A subset of the 91 advertised cipher suites
demonstrates the client offering both modern TLS 1.3
cipher suites and legacy cryptographic options.

##### Figure 16: Client Hello Extensions

![TLS Client Extensions](Screenshots/tls-client-extensions.png)

The expanded extensions identify the requested
hostname, supported TLS versions, key exchange groups,
Application-Layer Protocol Negotiation (ALPN) offer,
and prepared key shares.

##### Figure 17: TLS Server Hello

![TLS Server Hello](Screenshots/tls-server-hello.png)

Frame 9 identifies TLS 1.3 as the negotiated version,
TLS_AES_256_GCM_SHA384 as the selected cipher suite,
and X25519MLKEM768 as the selected key exchange group.

##### Figure 18: Encrypted Application Data

![TLS Encrypted Application Data](Screenshots/tls-encrypted-application-data.png)

Frame 14 demonstrates encrypted TLS communication
while retaining visibility into underlying Ethernet,
IPv4, and TCP packet information.

</details>

*Note: MAC addresses have been redacted from the
applicable screenshots to protect lab environment
information.*

#### Security Interpretation

TLS provides confidentiality, integrity, and authentication mechanisms for network communication. The observed connection negotiated TLS 1.3 with authenticated encryption and hybrid post-quantum key establishment.

Although the client advertised older TLS versions and legacy cipher suites, the observed connection negotiated modern cryptographic parameters. Advertised and negotiated capabilities must be distinguished when evaluating network security.

The advertisement of TLS 1.0 and TLS 1.1 represents
a potential configuration hardening opportunity.
Support for deprecated TLS versions should be
reviewed and disabled where appropriate, consistent
with RFC 9325 recommendations.

##### TLS Fingerprinting

Wireshark generated JA3 and JA4 fingerprints from the Client Hello and a JA3S fingerprint from the Server Hello.

These fingerprints represent characteristics of TLS negotiation and can assist security analysts in identifying or correlating applications, unusual network clients, and potentially suspicious communications.

However, fingerprints can be shared across applications or deliberately imitated and should not be considered definitive evidence of malicious activity.

##### Encrypted Traffic Visibility

| Information | Visible Without Decryption |
|---|---|
| Source and Destination IP Addresses | Yes |
| TCP Port Numbers | Yes |
| Packet Sizes and Timing | Yes |
| Server Name Indication in This Capture | Yes |
| Negotiated TLS Version | Yes |
| Selected Cipher Suite | Yes |
| TLS Handshake Fingerprints | Yes |
| HTTP Request and Response Contents | No |
| Encrypted Authentication Credentials | No |

Encrypted traffic presents challenges for security monitoring because malicious applications can also use legitimate encryption protocols to conceal their communications.

SOC analysts may compensate for limited payload visibility by correlating network metadata, DNS activity, TLS fingerprints, endpoint telemetry, and other security logs.

The observed cryptographic negotiation was consistent with modern TLS communication. However, the packet capture alone does not independently prove certificate validation, application legitimacy, or the absence of malicious activity.

#### Technical References

- [RFC 9846 - The Transport Layer Security Protocol Version 1.3](https://www.rfc-editor.org/rfc/rfc9846.html)
- [RFC 9325 - Recommendations for Secure Use of TLS and DTLS](https://www.rfc-editor.org/rfc/rfc9325.html)
- [RFC 10024 - Post-Quantum Traditional Hybrid Key Agreement Mechanisms for TLS 1.3](https://www.rfc-editor.org/rfc/rfc10024.html)

### HTTP Traffic Investigation

#### Objective

Investigate unencrypted HTTP communication, examine
HTTP request and response structures, and demonstrate
the security differences between HTTP and HTTPS traffic.

#### Methodology

Wireshark was used to capture network traffic on the
Kali Linux virtual machine's eth0 interface.

The following command was executed to generate an
HTTP request:

    curl -4 --http1.1 http://example.com

The following Wireshark display filter was applied
to isolate HTTP traffic:

    http

The HTTP GET request and corresponding server response
were examined individually. Wireshark's Follow TCP
Stream functionality was then used to reconstruct
the communication between the client and server.

#### Findings

| Parameter | Observed Value |
|---|---|
| Client IP Address | 10.0.2.16 |
| Destination IP Address | 172.66.147.243 |
| Client Port | 33462 |
| Server Port | 80 |
| Transport Protocol | TCP |
| Application Protocol | HTTP/1.1 |
| Request Method | GET |
| Requested Host | example.com |
| Request URI | / |
| User-Agent | curl/8.15.0 |
| Response Status | 200 OK |
| Content Type | text/html |
| HTML Data Length | 577 bytes |
| Response Time | Approximately 17.24 ms |
| Application-Layer Encryption | None |

#### HTTP Request Analysis

Frame 8 contained an HTTP GET request from the client
to the destination server over TCP port 80.

Inspection of the HTTP request revealed the requested
resource, protocol version, destination hostname,
User-Agent, and accepted content types.

All observed HTTP request headers were readable
directly within Wireshark without requiring decryption.

#### HTTP Response Analysis

Frame 10 contained an HTTP/1.1 200 OK response,
indicating that the requested resource was successfully
returned.

The response headers identified the content type,
transfer encoding, advertised server information,
connection behavior, and caching information.

The response used chunked transfer encoding and
contained 577 bytes of HTML content.

Both the HTTP response headers and HTML content were
readable directly within the packet capture.

#### TCP Stream Analysis

Wireshark's Follow TCP Stream functionality was used
to reconstruct the HTTP conversation.

The reconstructed stream displayed the complete HTTP
request, response headers, and returned HTML content
in a readable format.

This demonstrated that the application-layer
communication was transmitted without encryption.

#### Supporting Evidence

##### Figure 19: HTTP Traffic Capture

![HTTP Traffic Capture](Screenshots/http-traffic-capture.png)

The `http` display filter identifies the GET request
and corresponding 200 OK response within the capture.

<details>

<summary><b>View Detailed HTTP Request and Response Analysis (Figures 20–21)</b></summary>

##### Figure 20: HTTP GET Request

![HTTP GET Request](Screenshots/http-get-request.png)

Frame 8 displays the HTTP request method, requested
resource, hostname, and User-Agent information.

##### Figure 21: HTTP Response

![HTTP Response](Screenshots/http-response.png)

Frame 10 displays the successful server response,
HTTP headers, and unencrypted HTML content.

</details>

##### Figure 22: HTTP TCP Stream

![HTTP TCP Stream](Screenshots/http-tcp-stream.png)

The reconstructed TCP stream demonstrates that both
the HTTP request and response can be inspected
without decryption.

The request headers, response headers, and returned
HTML content are directly readable, demonstrating
the security limitations of unencrypted HTTP
communication.

*Note: MAC addresses have been redacted from the
applicable screenshots to protect lab environment
information.*

#### HTTP vs. HTTPS Comparison (Observed Traffic)

| Security Characteristic | HTTP | HTTPS |
|---|---|---|
| Observed TCP Port | 80 | 443 |
| Application-Layer Encryption | No | Yes |
| IP Address Visibility | Visible | Visible |
| TCP Port Visibility | Visible | Visible |
| Hostname Visibility in Capture | Visible | Visible via SNI |
| HTTP Request Headers | Readable | Encrypted |
| HTTP Response Headers | Readable | Encrypted |
| Application Content | Readable | Encrypted |
| Cryptographic Integrity Protection | No | Yes |
| TLS Server Authentication | No | Supported |

This comparison reflects the captured connections
and is not intended to represent every possible
HTTP or HTTPS configuration.

#### Security Interpretation

The captured HTTP communication demonstrated the
security limitations of transmitting application
data without encryption.

An individual capable of intercepting unencrypted
HTTP traffic could potentially inspect sensitive
information, including credentials, session cookies,
request parameters, and transmitted content.

Unlike the previously analyzed TLS 1.3 connection,
the HTTP conversation exposed its application-layer
headers and content directly within Wireshark.

However, HTTPS does not conceal all network metadata.
IP addresses, transport-layer information, packet
sizes, timing information, and the hostname in the
observed TLS Client Hello remained visible.

From a Security Operations Center (SOC) perspective,
identifying unencrypted application traffic can
assist analysts in detecting insecure communication,
investigating potential data exposure, and identifying
systems that may not comply with organizational
security policies.

No sensitive credentials or personal information
were observed within this HTTP investigation.

## Investigation Findings

The investigation successfully demonstrated expected
ICMP, DNS, TCP, TLS, and HTTP protocol behavior through
controlled network traffic generation, packet capture,
and analysis.

### Expected Network Behavior

All observed ICMP echo requests received corresponding
replies, DNS queries returned successful responses
with matching transaction IDs, and the analyzed TCP
connection was successfully established and terminated.

The TLS investigation demonstrated modern cryptographic
negotiation, while the HTTP investigation demonstrated
the visibility of unencrypted application data.

No obvious indicators of malicious activity were
identified within the limited traffic examined.

These observations provide examples of expected
network behavior that can support future investigations
involving abnormal or suspicious communication.

### Security Observations

The investigation highlighted three primary security
considerations:

- **Protocol behavior:** Understanding expected protocol
  communication provides a foundation for identifying
  potentially abnormal network activity.

- **Data exposure:** Unencrypted protocols can expose
  sensitive application data and communication details
  to individuals capable of intercepting network traffic.

- **Encrypted traffic visibility:** Although TLS protects
  application content, observable network metadata,
  handshake characteristics, destination information,
  and timing remain useful for security analysis.

### SOC Analyst Relevance

The techniques demonstrated throughout this project
are applicable to foundational security monitoring
and investigation activities, including:

- Investigating unexpected network connections.
- Identifying potentially suspicious DNS activity.
- Examining abnormal TCP communication patterns.
- Identifying unencrypted application traffic.
- Evaluating observable TLS negotiation parameters.
- Correlating network evidence with security alerts.
- Documenting and communicating technical findings.

### Investigation Limitations

This investigation was conducted using a single
virtual machine and intentionally generated network
traffic.

The captured traffic represents a limited sample
of expected network activity rather than a
comprehensive enterprise network baseline.

No malicious traffic was intentionally generated,
and no encrypted application content was decrypted.

Packet captures were collected from within a
VirtualBox NAT environment. Observed transport-layer
characteristics, including TCP options and timing
measurements, may be influenced by the virtualization
and NAT implementation rather than exclusively
reflecting the remote endpoint.

## Project Reflection and Practical Application

This project was developed to demonstrate the practical
application of networking and cybersecurity knowledge
acquired through my CompTIA certification studies and
college coursework in network protocol analysis.

Rather than approaching these protocols as unfamiliar
concepts, I used this investigation to reinforce my
existing knowledge through hands-on packet capture,
protocol examination, and security-focused analysis.

The project provided an opportunity to demonstrate
my ability to independently generate network traffic,
apply appropriate Wireshark display filters, interpret
packet structures, and document technical findings
in a clear and organized manner.

Examining multiple protocols also reinforced the
relationship between normal network behavior and
security monitoring, particularly regarding encrypted
communication, information exposure, and observable
network metadata.

An additional focus was developing technical
documentation that communicates not only what was
observed, but why those observations are relevant
from a cybersecurity perspective.

This project represents a practical demonstration
of my foundational networking and cybersecurity
skills as I continue developing toward a career
in defensive security and security operations.
