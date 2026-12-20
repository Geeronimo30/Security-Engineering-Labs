# 07-Incident Response & Digital Forensics Investigation

## Scenario
Investigated a suspected data breach and insider threat incident at **Giggly Goofo Game Studios** (discovered July 31, 2021 at 10:30 AM ET). Confidential game files were suspected of being exfiltrated from the corporate network. Operating in the **Analysis** and **Post-Incident Reporting** phases of the incident response lifecycle, I correlated network packet captures with an employee's disk image to reconstruct the attack timeline, identify compromised credentials, and uncover spyware persistence.

## Tools Used
* **RSA NetWitness Investigator (11.4)** – PCAP network traffic analysis and session reconstruction
* **Paraben’s Electronic Evidence Examiner (E3)** – Disk image forensics, Outlook `.ost` email analysis, Windows Registry inspection, and SQLite parsing
* **EpochConverter** – Translating Unix epoch timestamps from Windows Activity Timeline (`ActivitiesCache.db`) into human-readable dates
* **US-CERT Incident Report Template (PDF)** – Structured initial and follow-up incident documentation

## Key Tasks & Findings

### Part 1: Network Traffic Analysis (PCAP)
* Imported `IRcapture.pcap` into NetWitness Investigator and reviewed the **Time Graph** of session traffic (July 13, 2021, 14:31–14:33).
* Identified suspicious external source IP **`157.165.0.25`** communicating with internal FTP server **`172.31.0.20:21`** (all legitimate internal traffic belonged to the `172.x.x.x` range).
* Reconstructed the FTP session (`2021-Jul-13 14:33:00`) and uncovered compromised credentials (`GigglyGoofoDev` / `IloveC0d!nG`) alongside exfiltrated archive filenames (`additionalgameresources.zip`, `secretgameiteration134.zip`, `secretgameiteration121.zip`, `games.zip`) and a suspicious executable (`clickme.exe`).

### Part 2: Disk Image & Email Forensics (Paraben E3)
* Loaded suspect employee Marvin Jonson's disk image (`MJ_evidence.001`) into Paraben E3 and navigated to **Data Triage > E-mail Databases > `marvin.jonson@outlook.com.ost`**.
* Ran an **Advanced Search** for `GigglyGoofoDev` across `IPM_SUBTREE` and located a sent email (**"RE: I Need More"**, July 1, 2021) where Marvin sent the FTP IP and credentials to an external contact (`evildr683@yahoo.com` / "Dr. Evil").
* Filtered inbound emails from `evildr683@yahoo.com` and uncovered an email (**"Re: All wrong"**, June 30, 2021) instructing Marvin to install a keylogger and modify firewall/scheduled task settings.

### Part 3: Registry, Persistence & Timeline Analysis
* Inspected **Data Triage > Registry > Windows** for unauthorized changes:
  * **Scheduled Tasks (raw):** Located the scheduled task entry associated with the keylogger.
  * **Security > FirewallPolicy:** Checked inbound firewall rules allowing keylogger traffic.
  * **Programs > Services:** Located the `localSPM` (`REG_SZ`) registry key pointing to the keylogger executable path.
* Navigated to **Windows Activity Timeline > `ActivitiesCache.db` > `Activity` table** to track execution history, converting Unix `StartTime` values via EpochConverter and reviewing `ActivityType` codes (`5` = opened, `6` = interacted).

### Part 4: Incident Response Reporting
* Completed **Initial Incident Report (`report_1.pdf`)** documenting priority (`High`), incident types (`Compromised System`, `Compromised User Credentials`), scope, attack source/destination IPs, timeline, and handling log.
* Completed **Follow-up Incident Report (`report_2.pdf`)** capturing the expanded scope (addition of Marvin's workstation), registry/keylogger persistence findings, and updated timeline deltas.

## Evidence Screenshots
* `time-graph-pcap.png` – NetWitness session traffic time graph
* `ftp-session-details.png` – Reconstructed FTP session (`157.165.0.25` → `172.31.0.20:21`)
* `email-ftp-credentials.png` – Outlook sent email leaking FTP credentials
* `email-keylogger-demand.png` – Inbound email demanding keylogger installation
* `registry-localspm.png` – Windows Registry `localSPM` service entry for keylogger[cite: 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 59, 60, 61]

[Conducting an Incident Response Investigation (4e) - Elem - Gregory Allen-3.pdf](https://github.com/user-attachments/files/36622406/Conducting.an.Incident.Response.Investigation.4e.-.Elem.-.Gregory.Allen-3.pdf)
