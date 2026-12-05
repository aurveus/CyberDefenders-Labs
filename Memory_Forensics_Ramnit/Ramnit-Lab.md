# Ramnit Memory Forensics Lab – CyberDefenders

## Introduction

This lab involved the analysis of a memory image captured from a Windows workstation suspected of malware infection. Unlike the network and sandbox labs I had completed previously, no packet capture or behavioural report was provided; the RAM snapshot was the only source of evidence, so every finding had to be recovered from memory.

The analysis was carried out with **Volatility 3** on Kali Linux and followed a standard memory forensics workflow:

**process → path → network → file extraction → hashing → threat intelligence**

Each stage built on the previous one. Once the malicious process was identified, its PID served as the pivot for locating the executable, its network connections, and finally the file itself.

## Image Information

I began by running `windows.info` against the image to confirm that Volatility could parse it and to see what system it came from:

```bash
vol -f memory.dmp windows.info
```

![systemtime](systemtime.png)

## Question 1 – Identifying the Malicious Process

![process-list](process-list.png)

I enumerated the running processes with:

```bash
vol -f memory.dmp windows.pslist > pslist.txt
```

The majority of the output consisted of standard Windows processes such as `svchost.exe`, `RuntimeBroker.exe` and `SearchIndexer.exe`. Rather than review every entry, I focused on parent-child relationships. Applications launched interactively by the user are spawned by `explorer.exe`, the Windows shell, so its children are the most likely place for user-executed malware to appear.

Explorer was running as PID:

```text
4568
```

Filtering for processes with a PPID of `4568` returned a short list. Most entries were expected (`SecurityHealthSystray`, `vmtoolsd`, `OneDrive`), but one was not:

```text
4628   4568   ChromeSetup.exe   2024-02-01 19:48:50
```

An installer would not normally remain active after setup, and this one had been launched by the user approximately five minutes before acquisition. Both factors made it the primary suspect.

The malicious process was:

```text
ChromeSetup.exe
```

## Question 2 – Locating the Executable Path

![path](path.png)

To determine where the executable resided on disk, I recovered its command line:

```bash
vol -f memory.dmp windows.cmdline > cmdline.txt
grep 4628 cmdline.txt
```

The `cmdline` plugin reads the command line stored in each process's Process Environment Block (PEB). Because Windows must specify which image to execute, the first element of the command line is the full path to the executable.

The path was:

```text
C:\Users\alex\Downloads\ChromeSetup.exe
```

Legitimately installed software typically executes from `C:\Program Files` or `C:\Windows`. Execution directly from a user's Downloads folder indicates that the user **alex** downloaded a counterfeit Chrome installer and ran it manually, which is consistent with the parent process identified above.

## Question 3 – Identifying the C2 IP Address

![ip-city](ip-city.png)

With the malicious process confirmed, I examined its network activity:

```bash
vol -f memory.dmp windows.netscan > netscan.txt
grep 4628 netscan.txt
```

`netscan` scans memory for TCP and UDP endpoint structures, including connections that have already closed but have not yet been overwritten.

The output showed ChromeSetup.exe connecting from the victim host `192.168.19.133` to:

```text
58.64.204.181:5202
```

with the states `SYN_SENT` and `CLOSED`, indicating repeated connection attempts. A genuine Chrome installer would communicate with Google infrastructure over port 443; an outbound connection to an unfamiliar address on a non-standard port is characteristic of command and control (C2) traffic.

The IP address was:

```text
58.64.204.181
```

## Question 4 – Geolocating the IP Address

The same screenshot shows the geolocation lookup, performed from the terminal:

```bash
curl ipinfo.io/58.64.204.181
```

The address is registered to `AS17444 HKBN Enterprise Solutions Limited` and is located in:

```text
Hong Kong
```

## Question 5 – Extracting the Malware and Calculating its SHA1 Hash

Calculating the hash required the executable itself. Since only the memory image was available, the file had to be reconstructed from memory. When Windows executes a program it maps the image into RAM, so a copy of ChromeSetup.exe remained within the dump.

![file-address](file-address.png)

I first located the file object:

```bash
vol -f memory.dmp windows.filescan > files.txt
grep -i chromesetup files.txt
```

`filescan` enumerates the file objects held in memory along with their virtual addresses. ChromeSetup.exe appeared three times, as Windows had opened the file on multiple occasions:

```text
0xca82b85307f0  \Users\alex\Downloads\ChromeSetup.exe
0xca82b85325a0  \Users\alex\Downloads\ChromeSetup.exe
0xca82b85341c0  \Users\alex\Downloads\ChromeSetup.exe
```

I then extracted the file using the first address:

```bash
mkdir -p ~/ramnit/out
vol -f memory.dmp -o ~/ramnit/out windows.dumpfiles --virtaddr 0xca82b85307f0
```

The output directory was deliberately placed inside the Kali filesystem rather than the shared folder. The shared folder resides on the Windows host, where Microsoft Defender would quarantine the extracted sample on write.

![hash](hash.png)

`dumpfiles` produced two artefacts:

- `.img` (ImageSectionObject): the executable as mapped into memory for execution
- `.dat` (DataSectionObject): the file's cached data section

I hashed both:

```bash
sha1sum ~/ramnit/out/*
```

The two hashes differ because the Windows loader realigns PE sections when mapping an image, so the in-memory representation is not byte-identical to the cached file. The ImageSectionObject produced the expected hash:

```text
280c9d36039f9432433893dee6126d72b9112ad2
```

## Question 6 – Determining the Compilation Timestamp

![virustotal](virustotal.png)

The extracted sample was submitted to VirusTotal, where **66 of 71** vendors flagged it as malicious. The family labels `nimnul`, `vjadtre` and `wapomi` were returned; Nimnul is an alias used by several vendors for **Ramnit**, which confirmed that the correct file had been recovered.

![creation-time](creation-time.png)

The History section of the **Details** tab lists the creation time, which VirusTotal derives from the `TimeDateStamp` field of the PE header. This value is written by the linker at build time.

The same field can be read locally from the extracted sample with `pefile`:

```bash
python3 -c "import pefile,sys,datetime;p=pefile.PE(sys.argv[1]);print(datetime.datetime.utcfromtimestamp(p.FILE_HEADER.TimeDateStamp))" ~/ramnit/out/*.img
```

The compilation timestamp was:

```text
2019-12-01 08:36:04 UTC
```

## Question 7 – Identifying the Associated Domain

![domain](domain.png)

A memory image captures only a single point in time, so it cannot show every host the malware would contact over its lifetime. To fill this gap, I turned to the **Relations** tab in VirusTotal, which records network activity observed when the sample was detonated in sandbox environments.

Of the four contacted domains, two were legitimate Microsoft domains and two were flagged as malicious:

```text
ddos.dnsnb8.net
dnsnb8.net
```

The domain associated with the malware was:

```text
dnsnb8.net
```

## Conclusion

This lab served as a practical introduction to memory forensics and demonstrated how much evidence can be recovered from volatile memory alone. Without access to the disk or any network capture, it was still possible to identify the malicious process, determine the initial infection vector, recover the C2 address, and extract the executable for further analysis.

The investigation progressed from broad to specific. Filtering more than a hundred processes by parent quickly isolated a single suspect, and its PID then anchored every subsequent step. Pairing the memory findings with VirusTotal data was also necessary, as the sandbox history supplied context, such as the malware family and its domains, that a single snapshot could not provide.

Key skills developed in this lab:

- Configuring Volatility 3 on Kali Linux and validating a Windows memory image
- Identifying suspicious processes through parent-child relationships and creation times
- Recovering command lines and executable paths from the PEB
- Enumerating active and closed network connections with `netscan`
- Extracting executables from memory with `filescan` and `dumpfiles`
- Distinguishing between ImageSectionObject and DataSectionObject artefacts
- Correlating memory forensics findings with threat intelligence
