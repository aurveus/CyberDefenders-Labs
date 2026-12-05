# Red Stealer Lab – CyberDefenders

## Introduction

**Category:** Threat Intelligence

This lab involved profiling an information-stealing malware sample using its file hash. As with other threat intelligence labs, no sample or capture was provided; the investigation relied on VirusTotal for detection, metadata and behavioural data, MalwareBazaar for YARA signatures, and Malpedia for malware family information.

The hash provided with the lab was:

```text
248FCC901AFF4E4B4C48C91E4D78A939BF681C9A1BC24ADDC3551B32768F907B
```

The investigation identified the sample as **RedLine Stealer**, a commodity infostealer sold on underground forums that harvests saved browser credentials, autofill data, card information and cryptocurrency wallets from infected hosts.

## Question 1 – Identifying the Malware Category

![totaldash](totaldash.png)

I searched the hash on VirusTotal. The sample was flagged as malicious by **60 of 71** vendors, with the popular threat label `trojan.crifi/redline` and the family labels `crifi`, `redline` and `stealer`. Many detections, such as `TrojanPSW:Win32/Redline` and `Spy.Win32.Redline`, referenced RedLine directly.

Microsoft's detection classified the sample in the category:

```text
Trojan
```

## Question 2 – Identifying the File Name

![name](name.png)

The **Names** section of the **Details** tab lists the file names the sample has been submitted under. Alongside hash-based and generic names such as `malicious.exe`, the sample consistently appeared as `WEXTRACT.EXE .MUI` and:

```text
Wextract
```

Wextract is the legitimate Windows utility used to unpack self-extracting cabinet (IExpress) archives. Packaging malware inside an IExpress archive, and reusing the name of a trusted system binary, helps the dropper appear legitimate to users and to less thorough security checks.

## Question 3 – Determining the First Submission Time

![submissiondate](submissiondate.png)

The **History** section of the **Details** tab records when the sample was first seen. The first submission to VirusTotal was:

```text
2023-10-06 04:41
```

This differs from the **Creation Time** (2022-05-24), which is taken from the PE header and can be easily forged, and from **First Seen In The Wild**, which reflects when the sample was observed in real-world telemetry. For response prioritisation, the first submission date gives a reliable indication of how long the sample has been publicly known.

## Question 4 – Identifying the Data Collection Technique

![datacollection](datacollection.png)

The **Behavior** tab maps observed sandbox activity to MITRE ATT&CK. Under the **Collection** tactic (TA0009), three techniques were listed: Data from Local System, Input Capture and Automated Collection. The technique describing the collection of data from the infected host before exfiltration was:

```text
T1005
```

T1005 (Data from Local System) covers searching local file systems and databases for information of interest. For a stealer, this primarily means browser profile databases, wallet files and application configuration files.

## Question 5 – Identifying the Connectivity Check Domain

![facebook](facebook.png)

The **DNS Resolutions** section of the **Behavior** tab lists the domains the sample resolved during execution. Among them were several Microsoft and Facebook domains. The well-known social media domain resolved as a connectivity check was:

```text
facebook.com
```

Resolving a reliable, high-traffic domain before contacting the C2 lets the malware confirm it has internet access. If the lookup fails, the sample may suppress its malicious behaviour, which also helps it avoid exposing its C2 address inside isolated analysis environments.

## Question 6 – Identifying the C2 IP Address and Port

![ip](ip.png)

The **IP Traffic** section listed the sample's network connections. Most were HTTPS connections on port 443 to Facebook, Bing and Skype infrastructure, which are consistent with the connectivity check above. One connection stood out, as it had no associated hostname and used a non-standard port:

```text
77.91.124.55:19071
```

This was the C2 address. RedLine commonly communicates with its C2 over a custom high port, and blocking this IP and port at the firewall would disrupt exfiltration from infected hosts.

## Question 7 – Identifying the YARA Rule

![yara](yara.png)

I searched the sample on MalwareBazaar and reviewed the **YARA Signatures** section, which lists public rules that match the sample. The rule authored by Varp0s was:

```text
detect_Redline_Stealer
```

YARA rules match malware based on byte patterns, strings and structural features, which allows defenders to detect new variants of a family even when their hashes differ.

## Question 8 – Identifying the Malware Alias

![alias](alias.png)

To find other names for the family, I looked up RedLine on Malpedia, which maintains reference entries for malware families along with their aliases. The entry `win.redline_stealer` listed the alias:

```text
RECORDSTEALER
```

The Malpedia entry also summarises the family's capabilities: it is sold either as a one-off purchase or by subscription, harvests browser credentials, autofill data and card details, takes a system inventory, and in more recent versions targets cryptocurrency wallets as well as FTP and IM clients.

## Question 9 – Identifying the DLL Used for Privilege Escalation

![dll](dll.png)

Finally, I reviewed the **Imports** section on VirusTotal, which lists the DLLs the executable depends on. The imports included `KERNEL32.dll`, `GDI32.dll`, `USER32.dll`, `Cabinet.dll` and others. The DLL relevant to privilege escalation was:

```text
ADVAPI32.dll
```

ADVAPI32 provides Windows' advanced security APIs, including the functions used to open and adjust access tokens, such as `OpenProcessToken`, `LookupPrivilegeValue` and `AdjustTokenPrivileges`. Malware uses these calls to enable privileges like `SeDebugPrivilege`, which allow it to access other processes' memory. Monitoring for unusual use of these functions can help detect privilege escalation.

## Conclusion

This lab showed how a single hash can be expanded into a full threat profile by combining several intelligence platforms. VirusTotal provided the detection verdict, file names, submission history, ATT&CK mappings and network indicators; MalwareBazaar supplied a detection rule; and Malpedia gave the family background and aliases.

The findings also translate directly into defensive actions: the C2 address and port can be blocked at the perimeter, the YARA rule can be deployed for detection, and the identified techniques and API usage can guide monitoring for similar stealers.

Key skills developed in this lab:

- Interpreting VirusTotal detections, metadata and submission history
- Mapping sandbox behaviour to MITRE ATT&CK techniques
- Distinguishing connectivity checks from genuine C2 traffic
- Using MalwareBazaar YARA signatures for detection
- Researching malware families and aliases on Malpedia
- Relating imported DLLs to malware capabilities such as privilege escalation
