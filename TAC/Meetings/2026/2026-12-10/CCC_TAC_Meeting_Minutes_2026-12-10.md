# **CCC TAC Bi-Weekly Meeting Minutes: December 10, 2026**

## **7 \- 9am PST**

## **Links**

> * **Code of Conduct**: [code-of-conduct.confidentialcomputing.io](https://code-of-conduct.confidentialcomputing.io/)  
> * **CCC Charter**: [charter.confidentialcomputing.io](https://charter.confidentialcomputing.io/)  
> * **LF Training course on DEI**: [Inclusive Open Source Community Orientation (LFC102) (free)](https://training.linuxfoundation.org/training/inclusive-open-source-community-orientation-lfc102/)  
> * **Declared project dependencies**: [Google Sheets](https://docs.google.com/spreadsheets/d/1UKnbbGWXYLjnPZsox3zmYo59nv3XSXjePfas5E2fER0/edit#gid=0)  
> * **CCC YouTube**: [youtube.confidentialcomputing.io](https://youtube.confidentialcomputing.io/)  
> * **LFX**: [lfx.linuxfoundation.org](https://lfx.linuxfoundation.org/)  
> * **Join the CCC**: [join.confidentialcomputing.io](https://join.confidentialcomputing.io/)  
> * **Contact the CCC**: [confidentialcomputing.io/contact-us/](http://confidentialcomputing.io/contact-us/)  
> * **Zoom for CCC TAC meetings**: \<[https\://zoom-lfx.platform.linuxfoundation.org/meeting/94618773737?password=4b2a5cdf-685a-4ea3-822d-24ff7ddab72e](https://zoom-lfx.platform.linuxfoundation.org/meeting/94618773737?password=4b2a5cdf-685a-4ea3-822d-24ff7ddab72e)\>  
> * **Recording**: [Zoom](https://zoom.us/rec/share/ZACptk896HTAYFr6y1sJEtqLZW7hA2CFNuGDcyPetyG8N4Rfm8axoJBL0tJKRsw.G_CE88N5ovNNH9fW)

## **Agenda and Minutes**

> * Simon Gallagher (SG) opened the call, noting he is taking over as TAC Chair this meeting and onwards, reviewed the CCC's values and the Linux Foundation antitrust policy, and confirmed the group did not have quorum for voting but that this was not an issue since no voting topics were on the agenda.  
> * SG asked whether anyone present had not yet introduced themselves; no new attendees came forward.  
> * Mark Novak (MN) asked at the top of the call whether TACRA could be discussed, noting he could only stay for the meeting's first hour; SG and Dan Middleton (DM) agreed to take it before the storage topic.  
> * SG reviewed the agenda: TACRA discussion (MN), continuation of the confidential-computing-for-storage topic (Chandra Nelogal, CN), and any other business.

## **Attendance**

Per the [charter](https://charter.confidentialcomputing.io), all [CCC Premier members](https://confidentialcomputing.io/members/) receive one vote on the TAC. Quorum for votes is at least 50% of voting members present. 

### **Voting Members of the TAC**

☐ Ahmed Magdy (Meta)  
☐ Alec Fernandez (Microsoft)  
☐ Bob Blessing-Hartley (Shielded Technologies)  
☑ Fritz Alder (NVIDIA)  
☐ Mingshen Sun (TikTok)  
☑ Nathaniel McCallum (AMD)  
☐ Rene Kolga (Google)  
☑ Scott Raynor (Intel)  
☐ Yongzheng Wu (Huawei)  
☐ Caihua Li (Volcano Engine)  
☐ Alpha Compute (rep TBD)

### **Alternate Voting Members**

☑ Dan Middleton (NVIDIA, outgoing TAC Chair)  
☐ David Kaplan (AMD)  
☐ Keith Moyer (Google)  
☑ Simon Gallagher (Microsoft, incoming TAC Chair)  
☐ Simon Johnson (Intel)

### **Project Staff**

☐ Ben Sternthal (LF PMO)  
☐ Michelle Roth (LF PMO)  
☐ Mike Bursell (CCC ED)

### **Other Attendees**

☑ Chandra Nelogal (Wiwynn)  
☑ Chris Ramming (Unaffiliated)  
☑ Daniel Masny (Meta)  
☑ Edward Boggis-Rolfe  
☑ Jens Albers (Fr0ntierX Inc)  
☑ Jeremy Powell (Advanced Micro Devices (AMD))  
☑ Jordi Guijarro (OpenNebula Systems)  
☑ Manu Fontaine (Hushmesh)  
☑ Mark Novak (JPMorgan Chase & Co)  
☑ Ofir Azoulay-Rozanes (Anjuna Security, Inc.)  
☑ Ram Pai (International Business Machines Corporation)  
☑ Steven Bellock (NVIDIA Corporation)  
☑ Syama Poluri (Dell)  
☑ Tom Jones (VeriClouds)

## **Welcome New Community Members**

> * No new community members were introduced this meeting. 

## **Old Business**

> * SG initially believed the agenda deck's "Old Business" slide (referencing the November 12 meeting — rotating chair DM, Islet project review, and NVIDIA confidential-bare-metal tech talk) was out of date. Ofir Azoulay-Rozanes (OAR) and Scott Raynor (SR) confirmed the November 12 meeting was in fact the most recent one, as no meeting was held November 26 (US Thanksgiving). No further old business was raised.

## **Announcements**

> * The December 24, 2026 meeting is canceled for the holiday season.  
> * SG confirmed he is the new TAC Chair for 2027, succeeding DM, who is stepping down after several years in the role; SG and DM thanked each other, and the group thanked DM for his contributions.  
> * SG noted that Alec Fernandez (Microsoft's primary voting representative) remains unavailable for personal reasons; Microsoft is working to identify another secondary/alternate representative, with resolution expected by the January 7, 2027 meeting.

## **New Business**

> * **TACRA adoption discussion** — Mark Novak (MN)  
> * MN raised making TACRA, a workload-identity/remote-attestation project he has been developing, a CCC consortium project.  
> * DM described the normal process: a public proposal, followed by discussion, followed by a TAC vote, assuming the project meets the criteria of being confidential-computing-related and open source; DM noted the TAC has historically accepted most projects, with occasional exceptions for very early-stage work.  
> * MN described TACRA's 30-second pitch: alongside performance, workload identity is a key adoption blocker for confidential computing, because organizational friction makes it difficult to change clients and servers at the same time; TACRA aims to remove that blocker by making it possible to move a workload anywhere while retaining confidential-computing isolation, by adding (rather than replacing) remote attestation to existing credential-acquisition protocols (SPIFFE/SPIRE, ACME, EST).  
> * MN said there are open-source SPIRE changes proposed, changes to EST implemented against GlobalSign's open-source EST implementation (in Golang), working demos across multiple protocols, and IETF drafts and a recorded presentation (from the Attestation SIG / Data Station SIG) already shared with the TAC mailing list.  
> * DM suggested, since no further TAC meeting will occur before year-end, that members review MN's existing recorded materials rather than scheduling a separate virtual session.  
> * MN requested a vote on TACRA's consortium adoption as soon as possible; DM said he would send MN the link to the formal project-submission form, which MN agreed to complete once received.   
  >   
> * **Confidential computing for storage (continued)** — Chandra Nelogal (CN)  
  * CN continued the presentation begun at the October 29 meeting (not fully covered then due to time constraints), highlighting new material added since: confidential compute remains undefined for storage subsystems at the industry-standard level (NVMe, PCIe, TCG), though industry traction is increasing, driven by AI workloads and GPU vendors, including at TCG.  
  * CN presented a new deployment model ("Model 2") adding PCIe peer-to-peer capability to map a trusted device interface (TDI) within a storage device via a peer device, rather than only via a root port as in the original model.  
  * CN formalized trust-boundary roles: trusted virtual machines (TVMs) and the SPDM responder must sit inside the trust boundary; the hypervisor/VMM and the machine operator or CSP (including colo owners) sit outside it and control the physical device and admin queue, but not tenant data.  
  * CN proposed a new capability for AI-inferencing workloads requiring tenant- and session-level data isolation at the storage-device level: extending today's in-memory confidential-compute encryption to data-at-rest, with encryption keys tied to a workload via remote attestation rather than static LBA-range-based encryption. OAR confirmed this understanding, and CN confirmed it.  
  * MN raised a concern about depending on remote attestation for local/persistent data access, arguing keys should instead be derived and sealed locally (tied to workload measurements), with remote attestation reserved for recovery scenarios (e.g., moving a workload to a new node), since dependence on a remote attestation service risks outages and added latency.  
  * Nathaniel McCallum (NM) agreed, adding that gating local persistent-storage access on remote attestation also creates "attestation storms": during a broad outage, every workload coming back up at once is gated on attestation simultaneously, creating significant latency exactly when it is most critical. NM suggested mitigations such as an encrypted local counter and time-bound key access.  
  * CN acknowledged both points but noted that, in CN's prior employment, some financial institutions chose remote attestation even at boot, specifically when they did not own their data center (e.g., colo or CSP deployments) and wanted to mitigate the risk of device theft or data loss. MN, speaking from financial-institution experience, responded that locally derived keys tied to workload measurements avoid those risks and are easier to justify to an auditor; CN and NM acknowledged policy-based approaches (e.g., timed key retrieval) can balance the two approaches.  
  * CN presented confidential-compute storage requirements built around TCG Opal functionality at a granular TDI level: a still-missing mapping mechanism between underlying storage capacity and a TDI (expected to require NVMe or TCG specification work), multi-initiator support for the new peer-to-peer deployment model, and device queue (submission/completion, admin) establishment, management, and teardown tied to TDI lifecycle state.  
  * In response to a question from DM about whether local key-sealing capability is already shipping, NM confirmed it has been released on AMD platforms for roughly four generations, with software examples available though not universally implemented; SR confirmed Intel TDX also supports this, more recently than AMD's implementation; OAR separately confirmed with SR that SGX remains usable alongside/within the TDX solution.  
  * CN closed by asking TAC members and their organizations to participate in the related PCIe SIG, NVMe, and TCG standards work as it progresses.  
> * **Other business**  
> * Chris Ramming (CR) asked whether the CCC has considered redoing a roughly four-year-old study on the diffusion of confidential computing technology (availability across public clouds and private data centers). DM recalled the Outreach group had sponsored that study previously via a third-party agency and suggested CR email both the TAC and Outreach mailing lists proposing a refresh, noting this year's Outreach budget is largely set but scope is still in flux. SG agreed this was a good suggestion.

## **Work in Progress**

> * Confidential compute for storage: CN's requirements work (Model 2 peer-to-peer TDI mapping, multi-initiator support, device queue management, data-at-rest encryption via remote attestation) continues, pending further NVMe/TCG/PCIe SIG specification development.  
> * TACRA: awaiting the formal project-submission form from DM to MN; TAC review of MN's shared materials (source code, IETF drafts, recorded presentation) is pending ahead of a future adoption vote.

## **Future Business**

> * Next meeting: January 7, 2027, chaired by SG.  
> * No meeting on December 24, 2026 (holiday).  
> * A vote on TACRA's adoption as a CCC consortium project, once TAC review of the submitted materials is complete.  
> * Possible refresh of the confidential-computing diffusion study, pending a joint TAC/Outreach discussion.

## **Action Items**

> * Dan Middleton: Send Mark Novak the link to the formal TACRA project-submission form.  
> * Mark Novak: Complete and submit the formal TACRA project-submission form once received.  
> * TAC members: Review Mark Novak's shared TACRA materials (recorded presentation, IETF drafts, source code) on the TAC mailing list ahead of a future vote.  
> * Simon Gallagher: Schedule a TAC vote on TACRA's consortium adoption, per Mark Novak's request.  
> * Simon Gallagher: Email the wider TAC mailing list requesting feedback on improving inclusivity for TAC members in time zones where live attendance is difficult.  
> * Simon Gallagher / Microsoft: Resolve Microsoft's open alternate TAC representative seat following Alec Fernandez's continued unavailability, targeted for the January 7, 2027 meeting.  
> * Chris Ramming: Email the TAC and Outreach mailing lists proposing a refresh of the confidential-computing diffusion study.  
> * Chandra Nelogal: Continue engaging PCIe SIG, NVMe, and TCG standards participants on the storage requirements work.