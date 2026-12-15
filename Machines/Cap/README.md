our session.
1. Reconnaissance
Start by identifying the exposed TCP services and their versions:
nmap -sC -sV -oN nmap_initial.txt <TARGET_IP>
​
-sC: runs Nmap's default safe scripts.
-sV: probes open ports to identify service versions.
-oN: saves the result in normal Nmap format.
<TARGET_IP>: use the IP assigned by the current HTB instance.
The documented Cap attack path involves these services:
Port
Service
Relevance
21/tcp
FTP (vsftpd 3.0.3)
Later used to understand the exposed plaintext authentication traffic
22/tcp
SSH
Remote access after credentials are recovered
80/tcp
HTTP (Gunicorn-backed application)
Security Dashboard and packet-capture feature
Do not copy an old target IP into a public write-up. HTB instance addresses can change.
2. Web enumeration — Security Dashboard
Open the HTTP service in a browser:
http://<TARGET_IP>/
​
The application exposes a Security Dashboard and a Security Snapshot feature. Inspect the generated capture link and pay attention to the resource identifier in its URL.
The documented vulnerable resource pattern is:
/data/<id>
​
The issue is an Insecure Direct Object Reference (IDOR): changing the identifier can expose a capture belonging to another user when the application does not enforce object-level authorization.
A commonly documented test uses an earlier identifier such as /data/0. Verify the behavior against the live lab and preserve the actual request and response as evidence; do not assume every identifier will behave identically.
3. Analyze the packet capture
Download the accessible capture through the application and inspect it locally. Do not commit the PCAP to GitHub: packet captures can contain credentials, cookies, and other private traffic.
A focused tshark query for FTP packets is:
tshark -r <capture.pcap> -Y 'ftp' -T fields \\
  -e frame.number -e ip.src -e ip.dst \\
  -e ftp.request.command -e ftp.request.arg
​
-r: reads the local capture file.
-Y 'ftp': filters packets using Wireshark's display-filter syntax.
-T fields: prints selected fields rather than the full packet dissection.
-e: selects a field to display.
The documented path identifies FTP authentication information in the capture. FTP sends authentication data without transport encryption, so anyone able to inspect the traffic may be able to recover it. Keep the actual password out of screenshots, notes, and the public repository.
4. Initial access — SSH
The documented route uses the recovered account credentials to authenticate to SSH:
ssh <USERNAME>@<TARGET_IP>
​
After connecting, verify the account and host context:
whoami
id
hostname
​
The key lesson is credential reuse: information exposed through one service can become an entry point to another service. Do not publish the recovered password.
Milestone: the recorded machine status confirms that the user-level objective was completed. The exact user flag value must never be included in the repository.
5. Privilege-escalation enumeration
First inspect permitted sudo commands:
sudo -l
​
Then enumerate Linux file capabilities:
getcap -r / 2>/dev/null
​
getcap: displays file capabilities.
-r: searches recursively.
/: starts at the filesystem root.
2>/dev/null: suppresses permission-related error messages.
The documented finding is:
/usr/bin/python3.8 = cap_setuid+ep
​
cap_setuid allows a process to change its user ID. When this capability is assigned to a general-purpose interpreter such as Python, a user who can execute that interpreter may be able to change the process UID to 0.
6. Privilege escalation — Python capability
The documented lab technique uses Python's os.setuid(0) to change the process UID and start a shell:
/usr/bin/python3.8 -c 'import os; os.setuid(0); os.system("/bin/bash")'
​
Verify the resulting identity rather than assuming the command succeeded:
whoami
id
​
Milestone: the recorded machine status confirms that the system/root objective was completed. Do not publish the root flag value.
7. Lessons learned
Resource identifiers are not authorization controls. Applications must verify access rights for every requested object.
FTP authentication is not encrypted. Sensitive services should use encrypted alternatives.
Credential reuse can turn an information disclosure into remote access.
Linux capabilities can be as security-sensitive as traditional setuid permissions.
A powerful capability should not be assigned to a general-purpose interpreter without a compelling reason.
Preserve evidence locally and redact credentials, cookies, tokens, and flags before publishing.
8. Evidence and accuracy notes
The attack path and technical findings above are a reconstruction based on the available Cap documentation, not a verbatim copy of the user's terminal history.
Any third-party screenshot must be attributed to its author and checked for reuse permission. It must never be represented as a screenshot captured by the user.
Prefer personal screenshots captured during the lab. Redact passwords and flag contents.
Do not upload PCAP files, credentials, VPN profiles, private keys, or flag values.
9. Completion checklist

Add personal Nmap output with sensitive details reviewed.

Add a screenshot of the Security Dashboard.

Add evidence of the IDOR request/response with private data redacted.

Add a screenshot of the PCAP analysis with credentials blurred.

Add an SSH foothold screenshot with the flag value hidden.

Add the getcap finding.

Add root identity verification with the flag value hidden.

Review the repository for secrets before publis
