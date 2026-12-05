# Lespion OSINT Lab – CyberDefenders

## Introduction

**Category:** OSINT / Threat Intelligence

This lab involved investigating an insider threat using open-source intelligence (OSINT). The objective was to identify the insider responsible for compromising the company network and to uncover information about their online presence, exposed credentials, social media activity, cryptocurrency mining and physical locations.

The investigation combined several OSINT techniques, including username enumeration, GitHub repository analysis, reverse image searching, social media profiling and the decoding of exposed credentials.

## Question 1 – Identifying the Exposed API Key

I began by reviewing the insider's GitHub repositories for sensitive information that had been committed publicly.

![Open API Key](apikey.png)

One of the repositories contained an exposed API key:

`aJFRaLHjMXvYZgLPwiJkroYLGRkNBW`

Secrets committed to public repositories remain accessible to anyone, which makes source code hosting platforms a common first stop in OSINT investigations.

## Question 2 – Recovering the Plaintext Password

The same repository contained an encoded value within one of its files.

![Encoded Password](openpassword.png)

The character set and padding indicated Base64 encoding, so I decoded the value.

![Base64 Decoding](base64.png)

The plaintext password was:

`PicassoBaguette99`

Base64 is an encoding scheme rather than encryption, so storing credentials this way offers no meaningful protection.

## Question 3 – Identifying the Cryptocurrency Mining Tool

Further review of the insider's repositories revealed one associated with cryptocurrency mining.

![XMRig Repository](xmrig.png)

Based on the repository name and contents, the mining tool was:

`XMRig`

XMRig is an open-source Monero miner that is frequently abused in cryptojacking activity.

## Question 4 – Identifying the Gaming Platform Account

To identify further accounts linked to the insider, I searched their username using the WhatsMyName enumeration tool.

![WhatsMyName Search](whatsmyname.png)

The results returned several associated accounts, including a gaming profile.

![Steam Profile](steam.png)

The insider held an account on:

`Steam`

Username reuse across platforms is a common OPSEC failure, and enumeration tools make it straightforward to map a single handle to multiple services.

## Question 5 – Identifying the Instagram Profile

I next examined the insider's social media presence.

![Instagram Profile](insta.png)

The insider's Instagram account was:

`https://www.instagram.com/emarseille99/`

## Question 6 – Identifying the Holiday Destination

The Instagram profile contained travel-related posts that indicated locations the insider had visited. These posts showed a holiday in:

`Singapore`

## Question 7 – Identifying Where the Insider's Family Lives

One of the Instagram posts included a skyline that indicated where the insider's family was based.

![Dubai Skyline Post](dubai.png)

From the landmarks visible in the skyline, the location was identified as:

`Dubai`

## Question 8 – Identifying the Company Office Location

An image of the office was provided for analysis. A theatre was visible in the image, and searching for its name located the building.

![Theater Search](theatre.png)

The office was located in:

`Birmingham`

## Question 9 – Identifying the Webcam Location

The final task was to geolocate an image captured by an IP camera, which had been supplied by the intelligence team.

![Reverse Image Search](notre.png)

A reverse image search matched the image to a university campus in:

`Indiana`

## Conclusion

This investigation demonstrated how information exposed across platforms such as GitHub, Instagram and Steam can be correlated to build a detailed profile of an insider threat. Individually, each source revealed little; combined, they exposed credentials, tooling, personal relationships and physical locations.

The workflow drew on username enumeration, repository analysis, credential decoding, reverse image searching and social media profiling. It also highlighted how leaked credentials and publicly visible social media activity can contribute substantially to threat intelligence and attribution.

Key skills developed in this lab:

- Reviewing public code repositories for exposed secrets
- Identifying and decoding Base64-encoded data
- Username enumeration across platforms
- Social media profiling
- Image-based geolocation and reverse image searching
