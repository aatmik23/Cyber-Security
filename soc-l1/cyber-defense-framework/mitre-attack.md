# MITRE ATT&CK, CAR and D3FEND

## Objective

Use MITRE ATT&CK to research a threat group, its techniques, mitigations and detection strategies. Also learn what MITRE CAR and D3FEND document.

## Tools Used

- MITRE ATT&CK
- MITRE CAR (Cyber Analytics Repository)
- MITRE D3FEND

## What I Did

1. Looked at how an ATT&CK technique page is organised, using Active Scanning as the example.
2. Searched ATT&CK groups for the aviation sector.
3. Checked the group's techniques, the linked tool, the mitigation and the detection strategy.
4. Reviewed CAR analytics and the D3FEND framework.

## Findings

An ATT&CK technique page shows the technique name, its sub-techniques, the description, and ID and related information such as tactic and platforms. For example, Active Scanning is T1595, under the Reconnaissance tactic, with sub-techniques for scanning IP blocks, vulnerability scanning and wordlist scanning.

![](../../cyber-security-101/assets/Pasted%20image%2020260902155947.png)
*Figure: ATT&CK technique page for Active Scanning (T1595) with sub-techniques and related information.*

The APT group that has targeted the aviation sector and has been active since at least 2013 is **APT33** (G0064), also known as HOLMIUM, Elfin and Peach Sandstorm. It is a suspected Iranian threat group with a particular interest in the aviation and energy sectors.

![](../../cyber-security-101/assets/Pasted%20image%2020260903184308.png)
*Figure: ATT&CK group entry for APT33, active since at least 2013, targeting aviation and energy.*

The ATT&CK sub-technique used by this group that is a key concern for companies using Office 365 is **Cloud Accounts** (T1078.004), under Valid Accounts. APT33 has used compromised Office 365 accounts to try to gain control of endpoints.

![](../../cyber-security-101/assets/Pasted%20image%2020260903184705.png)
*Figure: APT33 techniques T1078 Valid Accounts and T1078.004 Cloud Accounts.*

The tool linked to APT33 and this sub-technique is **Ruler**. APT33 used compromised Office 365 accounts in tandem with Ruler.

![](../../cyber-security-101/assets/Pasted%20image%2020260903184942.png)
*Figure: APT33 used compromised Office 365 accounts with Ruler to gain control of endpoints.*

The mitigation that advises removing inactive or unused accounts is **User Account Management** (M1018): periodically review user accounts and remove those that are inactive or unnecessary, and limit the ability of user accounts to create additional accounts.

![](../../cyber-security-101/assets/Pasted%20image%2020260903194604.png)
*Figure: Mitigation M1018 User Account Management: remove inactive or unnecessary accounts.*

The Detection Strategy ID for abused or compromised cloud accounts is **DET0546**, "Detection of Abused or Compromised Cloud Accounts for Access and Persistence". Its analytics cover anomalous authentication, unusual API calls, unexpected cloud productivity tool use, and login patterns that deviate from typical Microsoft 365 or Google Workspace profiles.

![](../../cyber-security-101/assets/Pasted%20image%2020260903194828.png)
*Figure: Detection strategy DET0546 with analytics AN1503 to AN1506 for compromised cloud accounts.*

### MITRE CAR

CAR documents analytics for detection. Each analytic describes:

- What behaviour we are detecting
- Why that behaviour is suspicious
- Which ATT&CK technique it relates to
- What data or logs are needed
- Pseudocode describing the detection
- Sometimes real queries or implementations for tools such as Splunk

For example, CAR-2020-09-001 covers Scheduled Task file access and maps to the Scheduled Task/Job technique.

![](../../cyber-security-101/assets/Pasted%20image%2020260903195132.png)
*Figure: CAR-2020-09-001 Scheduled Task analytic and its ATT&CK detections.*

CAR also gives implementations, such as pseudocode and a Splunk search for Windows task file creation.

![](../../cyber-security-101/assets/Pasted%20image%2020260903195402.png)
*Figure: CAR implementations: pseudocode and Splunk search for Windows task file creation.*

The ATT&CK tactic associated with [CAR-2019-07-001](https://car.mitre.org/analytics/CAR-2019-07-001/) is **Defense Evasion**, for File and Directory Permissions Modification.

![](../../cyber-security-101/assets/Pasted%20image%2020260903195715.png)
*Figure: CAR analytic ATT&CK detections showing the Defense Evasion tactic.*

The Analytic Type for Access Permission Modification is **Situational Awareness**.

![](../../cyber-security-101/assets/Pasted%20image%2020260903195827.png)
*Figure: CAR analytic details showing Analytic Type: Situational Awareness.*

### MITRE D3FEND

**D3FEND** (Detection, Denial, and Disruption Framework Empowering Network Defense) is a knowledge graph of cybersecurity countermeasures. Its main areas are Model, Harden, Detect, Isolate, Deceive, Evict and Restore.

![](../../cyber-security-101/assets/Pasted%20image%2020260903200103.png)
*Figure: D3FEND countermeasure areas: Model, Harden, Detect, Isolate, Deceive, Evict and Restore.*

The sub-technique of [User Behavior Analysis](https://d3fend.mitre.org/technique/d3f:UserBehaviorAnalysis/) used to analyse geolocation data of user logon attempts is **User Geolocation Logon Pattern Analysis** (D3-UGLPA). It monitors geolocation data of logon attempts and compares it to a baseline profile to identify anomalies in logon location.

![](../../cyber-security-101/assets/Pasted%20image%2020260903200220.png)
*Figure: D3FEND User Geolocation Logon Pattern Analysis (D3-UGLPA) for logon location anomalies.*

## What I Learned

- ATT&CK connects groups, techniques, tools, mitigations and detection strategies in one place.
- One group entry can lead from a sector, to a technique, to a tool, to a mitigation and a detection strategy.
- CAR turns detection ideas into documented analytics with pseudocode and queries.
- D3FEND describes defensive countermeasures, including user behaviour analysis.

## Conclusion

Starting from the aviation sector, I traced APT33 to Cloud Accounts, the Ruler tool, mitigation M1018 and detection strategy DET0546. CAR and D3FEND then show how to detect and counter such techniques.
