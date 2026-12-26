# Cyber Security 101

Structured notes from TryHackMe learning paths: network fundamentals, cryptography, web hacking, OWASP Top 10, offensive and defensive security, exploitation basics, Active Directory, and Linux/Windows fundamentals. Each note is written from the lab work, with screenshots and captions.

## active-directory-basic

- [Active Directory Basics](active-directory-basic/activedirectory.md)
- [Authentication Methods in Active Directory](active-directory-basic/authenticationmethod.md)
- [Group Policies in Active Directory](active-directory-basic/grouppolicies.md)
- [Managing Computers in Active Directory](active-directory-basic/managecomputerad.md)
- [Managing Users in Active Directory](active-directory-basic/managinguserinad.md)
- [Trees, Forests, and Trusts](active-directory-basic/treesforestsandtrusts.md)
- [Windows Domain](active-directory-basic/windowsdomain.md)

## command-line

- [Investigating Windows](command-line/investigatingwindows.md)

## command-line / linux-shell

- [Interacting with the Shell](command-line/linux-shell/interactwithshell.md)
- [Shell Scripting Components](command-line/linux-shell/shellscriptingcomponents.md)
- [The Locker Script](command-line/linux-shell/thelockerscript.md)
- [Types of Shells](command-line/linux-shell/typeofshell.md)

## command-line / windows-command-line

- [Basic System Information Commands](command-line/windows-command-line/basicsysteminformation.md)
- [File and Disk Management Commands](command-line/windows-command-line/file-and-disk-management.md)
- [Network Troubleshooting Commands](command-line/windows-command-line/networktroubleshooting.md)
- [Task and Process Management Commands](command-line/windows-command-line/task-and-process-management.md)

## command-line / windows-powershell

- [Navigating the File System in PowerShell](command-line/windows-powershell/navigatethefilesystem.md)
- [Pipelines, Filtering, and Sorting in PowerShell](command-line/windows-powershell/pipelinefilteringsorting.md)
- [Real-Time System Analysis with PowerShell](command-line/windows-powershell/realtimesystemanalysis.md)
- [PowerShell Scripting](command-line/windows-powershell/scripting.md)
- [System and Network Information in PowerShell](command-line/windows-powershell/systemandnetworkinfo.md)
- [What Is PowerShell?](command-line/windows-powershell/whatispowershell.md)

## cryptography

- [Dark Matter Room: Breaking Weak RSA](cryptography/darkmatterroom.md)

## cryptography / cryptographybasic

- [Basic Maths for Cryptography](cryptography/cryptographybasic/basicmaths.md)
- [Historical Ciphers: The Caesar Cipher](cryptography/cryptographybasic/historoicalcypher.md)
- [Why Cryptography Is Important](cryptography/cryptographybasic/importance.md)
- [From Plaintext to Ciphertext](cryptography/cryptographybasic/plaintexttociphertext.md)
- [Types of Encryption](cryptography/cryptographybasic/typesofencryption.md)

## cryptography / hashing

- [Hash Functions](cryptography/hashing/hashfunction.md)
- [Hashing for Integrity, HMACs, and Encoding](cryptography/hashing/hashing4integrity.md)
- [Insecure Password Storage](cryptography/hashing/insecurepasswordstorage.md)
- [Password Cracking with Hashcat](cryptography/hashing/passwordcracking.md)
- [Recognising Password Hashes](cryptography/hashing/recognisingpasswordhashes.md)

## cryptography / johntheripper

- [Cracking Basic Hashes with John the Ripper](cryptography/johntheripper/crackingbasichash.md)
- [Custom Rules in John the Ripper](cryptography/johntheripper/customrules.md)
- [Cracking `/etc/shadow` Hashes](cryptography/johntheripper/etcshadowhashes.md)
- [Cracking a Password-Protected RAR File](cryptography/johntheripper/passwordprotectedrarfile.md)
- [Cracking a Password-Protected Zip File](cryptography/johntheripper/passwordprotectedzipfile.md)
- [Single Crack Mode in John the Ripper](cryptography/johntheripper/singlecrackcode.md)
- [Cracking an SSH Private Key Passphrase](cryptography/johntheripper/sshkey.md)
- [Windows Authentication Hashes (NTLM)](cryptography/johntheripper/windowauthenticationhashes.md)

## cryptography / publickeycryptography

- [Common Uses of Public Key Cryptography](cryptography/publickeycryptography/commonuse.md)
- [Diffie-Hellman Key Exchange](cryptography/publickeycryptography/diffiehellman.md)
- [Digital Signatures and Certificates](cryptography/publickeycryptography/digitalsignaturecertificate.md)
- [PGP and GPG](cryptography/publickeycryptography/pgpandgpg.md)
- [RSA](cryptography/publickeycryptography/rsa.md)
- [SSH Keys and Authentication](cryptography/publickeycryptography/ssh.md)

## defensive-security / digitalforescics

- [Digital Forensics Methods](defensive-security/digitalforescics/digitalforensicsmethods.md)
- [Evidence Acquisition](defensive-security/digitalforescics/evidenceacquisition.md)
- [Practical Digital Forensics: File and Photo Metadata](defensive-security/digitalforescics/practicaldigitalforensics.md)
- [Windows Forensics](defensive-security/digitalforescics/windowsforensic.md)

## defensive-security / firewall

- [Linux Firewall: iptables and UFW](defensive-security/firewall/linuxiptablefirewall.md)
- [Firewall Rules](defensive-security/firewall/rules.md)
- [Types of Firewalls](defensive-security/firewall/types.md)
- [Windows Defender Firewall](defensive-security/firewall/windowsdefenderfirewall.md)

## defensive-security / ids-fundamentals

- [IDS Example: Snort](defensive-security/ids-fundamentals/idsexamplesnort.md)
- [Snort Usage](defensive-security/ids-fundamentals/snortusage.md)
- [Types of IDS](defensive-security/ids-fundamentals/types.md)
- [What Is an IDS?](defensive-security/ids-fundamentals/whatisids.md)

## defensive-security / incident-response

- [Incident Response Process](defensive-security/incident-response/incidentresponseprocess.md)
- [Incident Response Techniques and Tools](defensive-security/incident-response/incidentresponsetechnique.md)
- [Incidents, Events, and Alerts](defensive-security/incident-response/incidents.md)
- [Types of Incidents](defensive-security/incident-response/typeofincidents.md)

## defensive-security / logs-fundamentals

- [Introduction to Logs](defensive-security/logs-fundamentals/intro.md)
- [Types of Logs](defensive-security/logs-fundamentals/typesoflogs.md)
- [Web Server Log Analysis](defensive-security/logs-fundamentals/webserverloganalysis.md)
- [Windows Event Log Analysis](defensive-security/logs-fundamentals/windowseventloganalysis.md)

## defensive-security / security-solutions

- [Alert Process: Creating Detection Rules](defensive-security/security-solutions/alertprocess.md)
- [Logs Everywhere: Log Sources and Their Problems](defensive-security/security-solutions/logseverywhere.md)
- [Log Sources and Log Ingestion](defensive-security/security-solutions/logsource.md)
- [SIEM Features](defensive-security/security-solutions/siem.md)

## defensive-security / socfundamentals

- [People in a SOC](defensive-security/socfundamentals/people.md)
- [Purpose of a SOC](defensive-security/socfundamentals/purpose.md)

## defensive-security / vulnerable-scanning

- [CVE vs. CVSS](defensive-security/vulnerable-scanning/cvevscvss.md)
- [OpenVAS Setup with Docker](defensive-security/vulnerable-scanning/openvas.md)
- [Tools for Vulnerability Scanning](defensive-security/vulnerable-scanning/toolsforscan.md)
- [Vulnerability Scanning](defensive-security/vulnerable-scanning/vulnerabilityscaning.md)

## defensive-security-tooling / capa

- [Dissecting CAPA Results (Part 1): General Information, MITRE ATT&CK, and MAEC](defensive-security-tooling/capa/dissectingcaparesult1.md)
- [Dissecting CAPA Results (Part 2): Malware Behavior Catalogue (MBC)](defensive-security-tooling/capa/dissectingcaparesult2.md)
- [Dissecting CAPA Results (Part 3): Capability and Namespace](defensive-security-tooling/capa/dissectingcaparesult3.md)
- [Introduction to CAPA](defensive-security-tooling/capa/intro.md)
- [CAPA Tool Overview](defensive-security-tooling/capa/tooloverview.md)

## defensive-security-tooling / cyberchief

- [CyberChef: Before Anything Else](defensive-security-tooling/cyberchief/beforeanythingelse.md)
- [CyberChef Practical](defensive-security-tooling/cyberchief/cyberchief-practical.md)
- [CyberChef Basics](defensive-security-tooling/cyberchief/cyberchief.md)
- [CyberChef Operations Practice](defensive-security-tooling/cyberchief/practice.md)

## defensive-security-tooling / flarevm

- [Analysing a Malicious File in FlareVM](defensive-security-tooling/flarevm/analyzingmaliciousfile.md)
- [FlareVM: Arsenal of Tools](defensive-security-tooling/flarevm/arselaoftools.md)
- [FlareVM: Commonly Used Tools in an Investigation](defensive-security-tooling/flarevm/commonlyusetoolinvestigation.md)

## defensive-security-tooling / remux

- [Fake Network to Aid Analysis with INetSim](defensive-security-tooling/remux/fakenetworktoaidanalysis.md)
- [File Analysis in REMnux: Malicious Excel Macro](defensive-security-tooling/remux/fileanalysis.md)
- [Memory Investigation with Volatility](defensive-security-tooling/remux/memoryinvestigation.md)

## exploitation-basic / metasploiteexpo

- [Metasploit Exploitation — Payloads and Sessions](exploitation-basic/metasploiteexpo/exploitation.md)
- [Metasploit Database](exploitation-basic/metasploiteexpo/metasploitdatabase.md)
- [Msfvenom Payloads and Handlers](exploitation-basic/metasploiteexpo/msfvenom.md)
- [Scanning with Metasploit](exploitation-basic/metasploiteexpo/scanning.md)
- [Vulnerability Scanning with Metasploit](exploitation-basic/metasploiteexpo/vulnerabilityscan.md)

## exploitation-basic / metasploitintro

- [Main Components of Metasploit](exploitation-basic/metasploitintro/maincomponentmetasploit.md)
- [Msfconsole Basics](exploitation-basic/metasploitintro/msfconsole.md)

## exploitation-basic / meterpreter

- [Meterpreter Commands](exploitation-basic/meterpreter/commands.md)
- [Meterpreter Flavours](exploitation-basic/meterpreter/flavors.md)
- [Meterpreter](exploitation-basic/meterpreter/meterpreter.md)
- [Meterpreter Post-Exploitation in Practice](exploitation-basic/meterpreter/post.md)
- [Meterpreter Post-Exploitation](exploitation-basic/meterpreter/postexpolitation.md)

## exploitation-basic / monikerlink

- [Detecting the Moniker Link Attack with YARA](exploitation-basic/monikerlink/detection.md)
- [Moniker Link Exploitation — Capturing Net-NTLMv2 with Responder](exploitation-basic/monikerlink/exploitation.md)
- [Outlook Moniker Link Vulnerability (CVE-2024-21413)](exploitation-basic/monikerlink/monikerlink.md)

## exploitation-basic / scripting

- [Decoding Base64 Repeatedly with a Script](exploitation-basic/scripting/base64.md)
- [Encrypted Server Chit-Chat — UDP and AES-GCM](exploitation-basic/scripting/encrypted-server-chitchat.md)
- [Python Sockets](exploitation-basic/scripting/socket.md)

## exploitation-basic / toolsrus

- [ToolsRUs — Exploitation Basics Practical](exploitation-basic/toolsrus/exploitation-basic-practical.md)

## linux-fundamentals

- [Automation with Cron](linux-fundamentals/automation.md)
- [Linux Fundamentals Part 1](linux-fundamentals/linux-pt1.md)
- [Packages and Logs](linux-fundamentals/packages.md)
- [Linux Processes](linux-fundamentals/process.md)

## network / network-core-protocol

- [DNS (Domain Name System)](network/network-core-protocol/dns.md)
- [FTP (File Transfer Protocol)](network/network-core-protocol/ftp.md)
- [HTTP and HTTPS Methods](network/network-core-protocol/https.md)
- [IMAP (Internet Message Access Protocol)](network/network-core-protocol/imap.md)
- [POP3 (Post Office Protocol Version 3)](network/network-core-protocol/pop3.md)
- [SMTP (Simple Mail Transfer Protocol)](network/network-core-protocol/smtp.md)
- [WHOIS](network/network-core-protocol/whois.md)

## network / network-secure-protcol

- [HTTPS Connection Flow](network/network-secure-protcol/https.md)
- [SFTP and FTPS](network/network-secure-protcol/sftpandftps.md)
- [Secure Email Protocols: SMTPS, POP3S, and IMAPS](network/network-secure-protcol/smtp-pop3s-imaps.md)
- [SSH (Secure Shell)](network/network-secure-protcol/ssh.md)
- [TLS (Transport Layer Security)](network/network-secure-protcol/tls.md)

## network / networking-concept

- [Encapsulation](network/networking-concept/encapsulation.md)
- [IP Addresses and Subnetting](network/networking-concept/ipaddresssubnetting.md)
- [OSI Model](network/networking-concept/osimodel.md)
- [TCP/IP Model](network/networking-concept/tcpipmodel.md)
- [Telnet](network/networking-concept/telnet.md)
- [UDP and TCP](network/networking-concept/udpandtcp.md)

## network / networking-essential

- [ARP (Address Resolution Protocol)](network/networking-essential/arp.md)
- [DHCP (Dynamic Host Configuration Protocol)](network/networking-essential/dhcp.md)
- [ICMP and Troubleshooting](network/networking-essential/icmptroubleshooting.md)
- [NAT (Network Address Translation)](network/networking-essential/nat.md)
- [Routing Protocols](network/networking-essential/routing.md)

## network / nmap

- [Nmap Output Options](network/nmap/output.md)
- [Nmap Options Summary](network/nmap/summary.md)
- [Nmap Timing and Performance](network/nmap/timing.md)
- [Nmap Service and Version Detection](network/nmap/versiondetection.md)
- [Nmap Port Scanning: Who Is Listening](network/nmap/whoislisting.md)
- [Nmap Host Discovery: Who Is Online](network/nmap/whoisonline.md)

## network / tcp-dump

- [Tcpdump Advanced Filtering](network/tcp-dump/advancefiltering.md)
- [Tcpdump Basic Packet Capture](network/tcp-dump/basicpacketcapture.md)
- [Tcpdump Displaying Packets](network/tcp-dump/displayingpacket.md)
- [Tcpdump Filtering Expressions](network/tcp-dump/filtering-expression.md)

## network / wireshark

- [Wireshark Packet Dissection](network/wireshark/packetdissection.md)
- [Wireshark Packet Filtering](network/wireshark/packetfiltering.md)
- [Wireshark Packet Navigation](network/wireshark/packetnavigation.md)
- [Wireshark Tool Overview](network/wireshark/tooloverview.md)

## offensive-security / gobuster

- [Introduction to Gobuster](offensive-security/gobuster/intro.md)
- [Gobuster Use Case: Directory Enumeration](offensive-security/gobuster/usecasedir.md)
- [Gobuster Use Case: Subdomain Enumeration](offensive-security/gobuster/usecasesubdomain.md)
- [Gobuster Use Case: Virtual Host Enumeration](offensive-security/gobuster/usecasevhost.md)

## offensive-security / hydra

- [Using Hydra](offensive-security/hydra/using-hydra.md)

## offensive-security / shells

- [Bind Shell](offensive-security/shells/bindshell.md)
- [Shells Practice](offensive-security/shells/practice.md)
- [Reverse Shell](offensive-security/shells/reverseshell.md)
- [Shell Listeners](offensive-security/shells/shell-listner.md)
- [Shell Payloads](offensive-security/shells/shell-payload.md)
- [Web Shell](offensive-security/shells/web-shell.md)

## offensive-security / sqlmap

- [Automated SQL Injection with SQLMap](offensive-security/sqlmap/automated-sql-tools.md)
- [SQLMap Practice](offensive-security/sqlmap/pracitce.md)
- [SQL Injection Vulnerability](offensive-security/sqlmap/sql-vulnerability.md)

## owasptop10 / application-design-flaw

- [Cryptographic Failures](owasptop10/application-design-flaw/cryptographic-failures.md)
- [Insecure Design](owasptop10/application-design-flaw/insecure-design.md)
- [Security Misconfiguration](owasptop10/application-design-flaw/security-misconfiguration.md)
- [Software Supply Chain Failures](owasptop10/application-design-flaw/software-supply-chain-failure.md)

## owasptop10 / iaaa-failure

- [Authentication Failures](owasptop10/iaaa-failure/authentication-failure.md)
- [Broken Access Control](owasptop10/iaaa-failure/broken-access-control.md)
- [Logging and Alerting Failures](owasptop10/iaaa-failure/logging-and-alert-failure.md)
- [What Is IAAA?](owasptop10/iaaa-failure/whatisiaaa.md)

## owasptop10 / insecure-data-handling

- [Cryptographic Failure](owasptop10/insecure-data-handling/cryptographic-failure.md)
- [Injection](owasptop10/insecure-data-handling/injection.md)
- [Software and Data Integrity Failures](owasptop10/insecure-data-handling/software-or-data-integrity-failures.md)

## security / security-principles

- [The CIA Triad and Related Principles](security/security-principles/cia.md)
- [The DAD Triad](security/security-principles/dad.md)
- [Fundamentals of Security Models](security/security-principles/fundamentalsofsecuritymodel.md)
- [ISO/IEC 19249 Design Principles](security/security-principles/isoiec.md)

## web-hacking / burp-suite

- [Burp Suite Basics — Case Study](web-hacking/burp-suite/burp-suitecasestudy.md)
- [Burp Proxy](web-hacking/burp-suite/burpproxy.md)
- [Burp Suite Dashboard](web-hacking/burp-suite/dashboard.md)
- [Burp Suite Features](web-hacking/burp-suite/features.md)
- [Navigating Burp Suite](web-hacking/burp-suite/navigation.md)
- [Burp Suite Options](web-hacking/burp-suite/options.md)
- [Proxying HTTPS — Intercepted Request and Reflected XSS](web-hacking/burp-suite/proxyinghttps.md)
- [Scoping and Targeting in Burp Suite](web-hacking/burp-suite/scopingandtargeting.md)
- [Site Map, Issue Definitions and Scope](web-hacking/burp-suite/sitemapandissue.md)

## web-hacking / javascript-essential

- [JavaScript Essentials — Dialogs, Minification and Obfuscation](web-hacking/javascript-essential/untitled.md)

## web-hacking / sql

- [SQL Clauses](web-hacking/sql/clause.md)
- [SQL CRUD Operations](web-hacking/sql/crud.md)
- [SQL Databases and Tables](web-hacking/sql/database.md)
- [SQL Functions](web-hacking/sql/function.md)
- [SQL Operators](web-hacking/sql/operators.md)

## web-hacking / web-application

- [HTTP Messages](web-hacking/web-application/httpmessage.md)
- [HTTP Requests](web-hacking/web-application/httprequest.md)
- [HTTP Responses](web-hacking/web-application/httpresponse.md)
- [HTTP Security Headers](web-hacking/web-application/securityheader.md)
- [Uniform Resource Locator (URL)](web-hacking/web-application/uniformresourcelocator.md)

## windows-fundamentals

- [App & Browser Control](windows-fundamentals/appandbrowsercontrol.md)
- [BitLocker Drive Encryption](windows-fundamentals/bitlocker.md)
- [Change User Account Control Settings](windows-fundamentals/changeuacsetting.md)
- [Command Prompt](windows-fundamentals/command-prompt.md)
- [Computer Management](windows-fundamentals/computer-management.md)
- [Device Security](windows-fundamentals/devicesecurity.md)
- [Windows File System (NTFS)](windows-fundamentals/file-system.md)
- [Firewall & Network Protection](windows-fundamentals/firewall-networkprotection.md)
- [Registry Editor](windows-fundamentals/registry-editor.md)
- [Resource Monitor](windows-fundamentals/resource-monitor.md)
- [System Configuration and Advanced System Settings](windows-fundamentals/systemconfiguration.md)
- [System Information](windows-fundamentals/systeminformation.md)
- [User Account Control (UAC)](windows-fundamentals/useraccountcontrol.md)
- [User Accounts and Profiles](windows-fundamentals/useraccountprofile.md)
- [Virus & Threat Protection](windows-fundamentals/virusandthreatprotection.md)
- [Volume Shadow Copy Service (VSS)](windows-fundamentals/volumeshadowcopy.md)
- [The System32 Folder](windows-fundamentals/window-system32.md)
- [Windows Security and Windows Update](windows-fundamentals/windowssecurity.md)
