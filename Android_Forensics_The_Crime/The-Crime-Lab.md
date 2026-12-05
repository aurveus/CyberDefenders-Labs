# The Crime Lab – CyberDefenders

## Introduction

This lab involved the forensic examination of an Android device belonging to the victim of a murder case. The aim was to reconstruct the victim's activity in the period leading up to the incident using artefacts recovered from the phone. I used ALEAPP on Kali Linux to parse the extracted Android filesystem and generate a report covering installed applications, SMS messages, contacts, location activity, Discord conversations and other artefacts.

ALEAPP removed the need to query each database and directory manually by organising the evidence into categories that could be reviewed question by question. Throughout the investigation, I correlated artefacts across these categories to build a picture of the victim's financial situation, movements and travel plans.

## Setting Up ALEAPP

I installed and launched the ALEAPP GUI on Kali Linux. As the evidence had already been extracted from the device, I selected the extracted filesystem as the input and created a dedicated output directory for the generated report.

![ALEAPP Setup](aleapp.png)

The resulting report served as the primary source for every question in the lab, with artefacts grouped into sections such as installed applications, SMS messages, contacts, Discord chats and recent activity.

## Question 1 – Identifying the Trading Application's SHA256 Hash

The scenario stated that the victim was heavily involved in trading and had accumulated debt. The Installed Applications section was therefore the logical starting point, as Android records each installed package along with metadata such as its version and hash.

Reviewing this section for trading-related software, I identified the package:

`com.ticno.olymptrade`

which was consistent with the scenario.

![Installed Applications](hash.png)

The SHA256 hash associated with the application was:

`4f168a772350f283a1c49e78c1548d7c2c6c05106d8b9feb825fdc3466e9df3c`

Installed application artefacts are valuable in investigations because they reveal not only which software a user had, but also their interests, habits and, in this case, financial activity.

## Question 2 – Determining the Amount Owed

The next clue stated that the victim had been avoiding calls from a creditor. As this concerned communication, I reviewed the SMS Messages section and located a message demanding repayment.

![SMS Messages](sms.png)

The message stated that the victim owed:

`250,000 EGP`

The sender also referred to the unanswered calls and demanded prompt payment, which corroborated the witness account of the victim being under financial pressure. A single message of this kind can establish motive, relationships and an ongoing dispute.

## Question 3 – Identifying the Creditor

With the sender's phone number taken from the SMS, the next step was to determine who it belonged to. I searched the Contacts section for the same number and found a matching entry.

![Contacts Report](contact.png)

The number belonged to:

`Shady Wahab`

Although straightforward, this step highlights the importance of correlation. The SMS and contact records each provide only part of the picture; together, they attribute the threatening messages to a named individual.

## Question 4 – Determining the Victim's Location

The investigation then turned to where the victim went before disappearing. As this concerned movement, I examined the Recent Activity section of the report.

This section contained Google Maps activity dated 20 September 2023, including a snapshot captured from the Google Maps application.

![Recent Activity](location.png)

The snapshot showed the location:

`The Nile Ritz-Carlton, Cairo`

The associated timestamps matched the timeline provided by the victim's family. Even transient artefacts such as application snapshots can therefore serve as reliable evidence of a user's whereabouts.

## Question 5 – Identifying the Intended Travel Destination

The next clue indicated that the victim had booked a flight after the hotel stay. Reviewing the report, I found stored flight ticket images and related cached data indicating a planned trip.

![Flight Information](flight.png)

The intended destination was:

`Las Vegas, Nevada`

At this stage the evidence had begun to form a consistent timeline, with the hotel stay, the travel booking and the later conversations all aligning.

## Question 6 – Identifying the Meeting Location

To trace the victim's plans further, I reviewed the Discord chat artefacts, since messaging applications often contain direct arrangements for meetings and travel.

The report contained a conversation with the user:

`rob1ns0n`

in which the two parties arranged to meet at a specific location.

![Discord Conversation](discord.png)

The agreed meeting place was:

`The Mob Museum`

As The Mob Museum is located in Las Vegas, this finding is consistent with the travel evidence identified in the previous question.

## Conclusion

This lab demonstrated how separate Android artefacts can be combined to reconstruct a timeline of events. No single source answered the case on its own; the investigation relied on correlating installed applications, SMS messages, contacts, location activity, cached images and Discord conversations.

ALEAPP made the process considerably more systematic by categorising the artefacts so that each question could be approached through the relevant section. The lab also reinforced that mobile forensics is often less about locating one decisive file and more about connecting many small pieces of evidence until a coherent account emerges.

Key skills developed in this lab:

- Android mobile forensics
- Report generation and analysis with ALEAPP
- Artefact correlation across multiple data sources
- Timeline reconstruction
- Analysis of SMS and instant messaging data
- Examination of extracted mobile filesystems
