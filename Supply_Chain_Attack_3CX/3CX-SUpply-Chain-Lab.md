# 3CX Supply Chain Lab – CyberDefenders

## Introduction

This lab examined the 3CX supply chain compromise, in which attackers embedded malicious components inside a trusted VoIP desktop application. The objectives were to analyse the compromised MSI installer, identify the malicious payloads it delivered, understand the techniques used throughout the attack chain, and map those findings to MITRE ATT&CK.

The analysis centred on locating the malicious DLLs, characterising their behaviour, understanding the evasion methods used against virtualised environments, and attributing the campaign to a threat actor. I used standard Linux utilities, VirusTotal and the MITRE ATT&CK knowledge base throughout.

## Question 1 – Identifying the Compromised 3CX Versions

As this was a documented real-world incident, public advisories were the most reliable starting point for establishing which releases were affected.

![Threat Intelligence Advisory](huntress.png)

The Huntress advisory identified the following compromised Windows versions:

- 18.12.416
- 18.12.407

Establishing the affected versions first defined the scope of the compromise before moving on to the sample itself.

## Question 2 – Determining the MSI Creation Time

MSI packages carry metadata describing the installer, including when it was created. I used the Linux `file` command to read this metadata from the installer.

![MSI Metadata](time.png)

The MSI creation timestamp was:

`Mon Mar 13 06:33:26 2023 UTC`

This timestamp places the build of the trojanised installer within the campaign timeline and can be correlated with vendor reporting on when the compromise began. It also shows that basic utilities can recover useful forensic metadata without specialised tooling.

## Question 3 – Identifying the Malicious DLLs Delivered by the MSI

The next step was to determine which files the installer actually delivered. MSI packages can contain embedded streams and CAB archives, so the payloads are not visible from the package metadata alone.

I extracted the `product.cab` stream using `msiinfo extract`, created a separate working directory, and unpacked the archive with `7z`.

![CAB Extraction](extract7z.png)

With the contents unpacked, I searched recursively for DLL files and generated a SHA256 hash for each:

```bash
find . -type f -name "*.dll*" -exec sha256sum {} \;
```

![DLL Hash Analysis](find.png)

Submitting these hashes to VirusTotal showed that two of the DLLs were malicious:

- `ffmpeg.dll`
- `d3dcompiler_47.dll`

The report for `ffmpeg.dll` returned numerous detections associated with trojan and supply chain activity.

![VirusTotal ffmpeg.dll](v1.png)

`d3dcompiler_47.dll` was likewise flagged and linked to the same attack chain.

![VirusTotal d3dcompiler](v2.png)

Both files carry names that would be expected in a legitimate Electron-based application, which allowed them to blend in with the genuine components of the installer.

## Question 4 – Identifying the DLL Loading Technique

Having identified the malicious DLLs, I examined how the legitimate application came to execute them. Because the trusted 3CX executable loaded the DLLs itself, the relevant ATT&CK techniques fall under execution flow hijacking.

The technique was:

`T1574.002 – Hijack Execution Flow: DLL Search Order Hijacking`

![MITRE DLL Hijacking](searchorder.png)

In this technique, a malicious DLL is placed where a trusted application will load it automatically in place of the expected library. In this case the signed 3CX application loaded the malicious DLLs at runtime, causing the malicious code to execute within the context of a trusted process.

## Question 5 – Identifying the Malware Category

Reviewing the VirusTotal classifications for both DLLs, the detections consistently categorised them as:

`Trojan`

The classification is consistent with their role. The DLLs did not self-propagate or encrypt data; they were delivered through a trusted software distribution channel and acted as loaders to enable further compromise.

## Question 6 – Identifying the Sandbox Evasion Technique

Malware frequently checks whether it is running inside a sandbox or virtual machine before executing its full payload, in order to avoid automated analysis.

The relevant technique was:

`T1497 – Virtualization/Sandbox Evasion`

![Sandbox Evasion](sandbox.png)

By detecting an analysis environment and altering or suppressing its behaviour, the malware reduces the likelihood of being observed by automated analysis systems and researchers.

## Question 7 – Identifying the Targeted Hypervisor

While reviewing the anti-analysis behaviour associated with `ffmpeg.dll`, I found system checks referencing a specific virtualisation platform.

![VMware Evasion Checks](evasion.png)

The ATT&CK mapping showed that these checks targeted:

`VMware`

The malware inspected the system for artefacts characteristic of VMware virtual machines. If such artefacts are present, malware of this kind may terminate, conceal functionality, or behave benignly to avoid detection.

## Question 8 – Identifying the Encryption Algorithm

Malware commonly uses encryption to conceal payloads, obfuscate strings, or protect command and control traffic. The VirusTotal behavioural data and associated ATT&CK references identified the algorithm as:

`RC4`

![RC4 Encryption](rc4.png)

Although RC4 is considered cryptographically weak and is deprecated for secure communications, it remains common in malware because it is lightweight and simple to implement. Its purpose here is to hinder analysis and signature-based detection rather than to provide strong confidentiality.

## Question 9 – Identifying the Threat Actor

The final question concerned attribution. Taking into account the DLL side-loading, use of RC4, and the anti-analysis behaviour, I reviewed public reporting on the campaign.

![Lazarus Attribution](lazarus.png)

Multiple security vendors attributed the 3CX compromise to:

`Lazarus Group`

Lazarus is a North Korean state-sponsored group with a history of sophisticated malware operations and supply chain attacks. This step linked the technical findings to a known actor and illustrated how observed TTPs support attribution in threat intelligence work.

## Conclusion

This lab provided a practical walkthrough of a supply chain malware investigation. Beyond identifying the malicious files, the analysis covered how the malware was delivered, how it executed, how it attempted to evade analysis, and how the campaign was attributed to a known threat actor.

Key skills developed in this lab:

- Extracting and analysing the contents of MSI packages
- Identifying malicious DLLs through hashing and VirusTotal
- Mapping observed behaviour to MITRE ATT&CK techniques
- Recognising sandbox and virtual machine evasion
- Using threat intelligence reporting for attribution

Overall, the lab showed that supply chain investigations depend on connecting several smaller findings rather than relying on a single indicator, and that trusted software distribution can become an effective delivery mechanism for large-scale compromise.
