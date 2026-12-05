# PoisonedCredentials Lab – CyberDefenders

## Introduction

This lab involved investigating a name resolution poisoning attack involving NBNS and SMB traffic in a Windows environment. The objective was to trace how the attacker abused name resolution to capture authentication attempts from victim machines. Using Wireshark, I followed the attack from the initial mistyped query through to the compromised account and the host the attacker interacted with.

Rather than searching directly for answers, the analysis focused on understanding how the poisoned responses worked and where the relevant evidence is stored within each protocol.

## Background

When a Windows host cannot resolve a name through DNS, it falls back to broadcast-based protocols such as LLMNR and NBNS, asking every host on the local network whether it owns the requested name. Neither protocol authenticates responses, so an attacker on the same segment can reply to the query, impersonate the requested host, and receive the victim's subsequent NTLM authentication attempt.

## Question 1 – Identifying the Mistyped Query and Rogue Machine

![misquery](misquery.png)

I began by filtering traffic involving the victim machine:

```text
ip.addr == 192.168.232.162
```

This revealed an NBNS query being broadcast across the network. The queried name contained a typo:

```text
FILESHAARE<20>
```

The extra "A" indicated that the user had mistyped the name of a file share. Because the name did not exist, DNS resolution failed and the request was broadcast over NBNS, which gave an attacker the opportunity to respond.

The same capture showed the host that responded to the query:

```text
192.168.232.215
```

A response to a non-existent name was the first indication that this machine was the rogue host carrying out the poisoning attack. Identifying both the victim's request and the attacker's reply at this stage established the overall flow of the attack early in the investigation.

## Question 2 – Identifying the Second Victim Machine

![second-victim](second-victim.png)

With the rogue host identified, I filtered for NBNS traffic involving it:

```text
nbns.addr == 192.168.232.215
```

This isolated the machines exchanging NBNS traffic with the attacker. A second host was receiving poisoned responses:

```text
192.168.232.176
```

This step extended the investigation from identifying the attacker to establishing the scope of the attack, and showed that more than one system had been targeted.

## Question 3 – Identifying the Compromised Account

![compromised-account](compromised-account.png)

I narrowed the traffic to packets destined for the rogue machine:

```text
ip.dst == 192.168.232.215
```

and selected an SMB2 packet containing:

```text
Session Setup Response, Error: STATUS_MORE_PROCESSING_REQUIRED
```

This status is returned during the NTLM challenge-response exchange, so the packet forms part of the authentication handshake that poisoning attacks aim to capture.

Expanding the packet details:

```text
SMB2
└── Session ID
```

revealed the account associated with the session. The username was:

```text
janesmith
```

and the domain was:

```text
cybercactus.local
```

With this exchange captured, an attacker could attempt to crack the NetNTLMv2 hash offline or relay the authentication to another service.

## Question 4 – Identifying the Hostname Accessed via SMB

![computer-name](computer-name.png)

To identify the host involved in the SMB session, I applied:

```text
ip.dst == 192.168.232.215 && smb2
```

and selected the same authentication packet. This time I expanded the NTLM challenge information:

```text
SMB2
└── Session Setup Response
    └── Security Blob
        └── GSS-API Generic Security Service
            └── Simple Protected Negotiation
                └── negTokenTarg
                    └── NTLM Secure Service Provider (NTLMSSP)
                        └── Target Info
```

Within `Target Info`, the `DNS Computer Name` attribute contained the hostname:

```text
AccountingPC.cybercactus.local
```

This identified the specific machine involved in the SMB exchange and showed that NTLM challenge messages expose both user and host information to anyone in a position to observe them.

## Conclusion

This lab provided a clear view of how NBNS poisoning and SMB credential interception appear in real packet captures. Following the traffic step by step clarified how attackers exploit unauthenticated broadcast protocols to obtain NTLM authentication material.

Key skills developed in this lab:

- Investigating NBNS poisoning attacks in Wireshark
- Tracing rogue hosts through broadcast traffic
- Analysing SMB2 and NTLM authentication exchanges
- Navigating nested protocol layers within packet details
- Extracting usernames and hostnames from NTLM challenge data

The lab also improved my packet analysis workflow, as most of the findings came from understanding where information resides within each protocol rather than from filters alone.
