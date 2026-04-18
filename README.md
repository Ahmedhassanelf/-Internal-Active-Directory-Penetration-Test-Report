# Internal-Active-Directory-Penetration-Test-Report


📄 Internal Penetration Test Report 

⸻

📅 Engagement Details

* Assessment Type: Internal Penetration Test
* Environment: Active Directory 
* Date: May 5/12/2025

⸻

🧠 Executive Summary

This report presents the results of an internal penetration test conducted on an Active Directory environment to identify security weaknesses exploitable by an internal attacker.

The assessment revealed critical vulnerabilities in Kerberos authentication, including AS-REP Roasting and Kerberoasting, which enabled full attack chain execution—from initial access to complete database compromise.

⚠️ Overall Risk Rating: Critical

The identified vulnerabilities allow attackers to extract credentials, escalate privileges, and gain full access to sensitive enterprise systems, including databases.

⸻

🎯 Scope

The test was conducted in a simulated enterprise Active Directory environment.

In-Scope Assets:

* Domain Controller
* Domain User Machine
* Attacker Machine
* Internal SQL Server

⸻

🧪 Methodology

The assessment followed a structured penetration testing methodology aligned with OWASP standards:

1. Reconnaissance & Enumeration
2. Initial Access
3. Credential Harvesting
4. Privilege Escalation
5. Post-Exploitation & Impact Validation

⸻

🖥️ Environment Setup

* Windows Server (Domain Controller)
* Domain-joined User Machine
* Attacker Machine (Kali Linux)
* SQL Server Environment

⸻

🔍 Attack Path Overview

The following attack chain was successfully executed:

1. Network Enumeration
2. User Enumeration
3. AS-REP Roasting → Initial Access
4. Kerberoasting → Privilege Escalation
5. Database Compromise

⸻

🚨 Detailed Findings

⸻

🔎 Phase 1: Enumeration & Reconnaissance

📌 Description

Initial reconnaissance was performed to identify domain services and network exposure.

🧪 Evidence
<img width="1600" height="1000" alt="7F2984E6-7A68-45E2-97D1-5E2BBE154F7C" src="https://github.com/user-attachments/assets/6d8532e0-5635-4378-a04b-bc12f76c979c" />

Identified Active Directory services (Kerberos, LDAP, SMB) and extracted domain name.

⸻

👤 Phase 2: User Enumeration

📌 Description

Valid domain users were identified using Kerberos-based enumeration.

🧪 Evidence
<img width="1600" height="1000" alt="46177EB7-BD60-4E8D-8532-B5EFDE0C375F" src="https://github.com/user-attachments/assets/3b756c82-425d-4740-a1fd-76d9b707fb0c" />


Successfully discovered multiple valid users including Administrator and Employee1.

⸻

🔐 Finding 01: AS-REP Roasting (Initial Access)

📌 Description

Accounts without Kerberos pre-authentication were identified and exploited.

⚙️ Technical Details

* Used Impacket (GetNPUsers)
* Retrieved AS-REP hash for user Employee1

🧪 Evidence
<img width="1600" height="1000" alt="D5030D63-7A3E-434B-8E52-42CD983A81FD" src="https://github.com/user-attachments/assets/3e7bce56-c40f-41b0-9fc3-d65de5aabd7c" />

💥 Impact

* Credential exposure
* Unauthorized access to domain user

🧨 Business Impact

Attackers can gain initial foothold in the internal network without valid credentials.

⸻

🔓 Phase 4: Password Cracking

🧪 Evidence
<img width="1600" height="1000" alt="3AC44475-5BFA-47A3-A7BC-B75AD3188603" src="https://github.com/user-attachments/assets/74260552-0277-499d-b9dc-c36802af723d" />

Successfully cracked password: password@1234

⸻

💻 Phase 5: Initial Access

🧪 Evidence
<img width="1600" height="1000" alt="C70C0943-9A2E-4135-9A37-36CA02E45A8C" src="https://github.com/user-attachments/assets/24a3be62-ef70-43f7-8a6e-2d974301a3a7" />
<img width="1600" height="1000" alt="1973B635-1A79-4A99-980C-CB7080647B52" src="https://github.com/user-attachments/assets/7268f271-c6dc-4807-8864-b73677ac1b0f" />

Successfully authenticated and gained access to domain machine.

⸻

🔥 Finding 02: Kerberoasting (Privilege Escalation)

📌 Description

Service accounts with SPNs were identified and exploited.

⚙️ Technical Details

* Enumerated SPNs
* Extracted TGS hash using Impacket

🧪 Evidence
<img width="1600" height="599" alt="95EAA19B-28BF-47CD-88CC-59D190C7AD97" src="https://github.com/user-attachments/assets/42fe2794-f8fc-4b72-a463-782164c15d49" />

⸻

🔑 Phase 7: Service Account Cracking

🧪 Evidence
<img width="1600" height="411" alt="CAB37D55-D58B-463D-B011-3E91CB59402A" src="https://github.com/user-attachments/assets/e19a59f3-cf5a-4a3d-a28e-eae742a12844" />

Recovered service account password: P@ssw0rd

⸻

🏦 Phase 8: Full Database Compromise

🧪 Evidence
<img width="1600" height="1000" alt="75DA62CE-E8BE-49CC-92EC-E3F16ED7B027" src="https://github.com/user-attachments/assets/79bc1f38-a085-4b29-8e58-86362a0f41c7" />
<img width="1600" height="1000" alt="3B590966-ED90-4A80-BCFE-6B1E78F73DA0" src="https://github.com/user-attachments/assets/c88faeec-4c7c-4f2e-a165-35d2942ff0e6" />

💥 Impact

* Full access to sensitive databases
* Exposure of business-critical data

🧨 Business Impact

Attackers can access confidential financial and employee data, leading to data breaches, financial loss, and reputational damage.

⸻

🔐 Risk Analysis

Vulnerability	Severity	CVSS
AS-REP Roasting	High	8.1
Kerberoasting	Critical	9.0

⸻

🛡️ Recommendations

* Disable Kerberos pre-authentication bypass
* Use strong passwords for service accounts
* Implement least privilege principle
* Monitor Kerberos activity and anomalies

⸻

📊 Conclusion

The engagement demonstrated a complete attack path from initial reconnaissance to full database compromise through Kerberos-based attacks.

This highlights critical weaknesses in Active Directory configurations that must be addressed to prevent exploitation.

⸻

📚 Key Skills Demonstrated

* Active Directory Enumeration
* Kerberos Exploitation (AS-REP & Kerberoasting)
* Credential Cracking
* Privilege Escalation
* Post-Exploitation & Impact Analysis

⸻

👨‍💻 Author

Ahmed Hassan
Cybersecurity Specialist | Penetration Tester

⸻
