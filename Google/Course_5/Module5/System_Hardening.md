### Defense in depth 
The concept of having multiple, overlapping systems of defense to protect IT systems 

# Two important terms to know when talking about security risks 
- Attack vectors 
- Attack surfaces 

### Attack Vector 
The method or mechanism by which an attacker or malware gains access to a network or system 

### Attack surface
The sum of all the different attack vectors in a given system 

​There are lots of approaches you can use as an IT support specialist to reduce ​attack surfaces, all of them boiled down to simplifying systems and services. The less complex something is, the less likely there will be undetected flaws. ​So make sure to disable any extra services or protocols, ​if they're not totally necessary, then get them out of there.

So for example, it's probably not necessary for employees to be able to ​access printers directly from outside of the local network. 
​You can just adjust firewall rules to prevent that type of access.

Another way to keep things simple is to reduce your software deployments. Instead of having five different software solutions to accomplish five separate ​tasks, replace them with one unified solution, if you can. 

Telnet access for a managed switch has no business being enabled in a real world environment 

### Bastion Host
A specially secured computer that acts as a gateway between an external network and a private network. Allows controlled access to internal systems.
Does three things
- **Enforcing stricter security measures**: Because a bastion host acts as a single, hardened entry point to an internal network, administrators can enforce strict authentication (such as multi-factor authentication) and minimize running services to reduce the attack surface.
- **Applying more restrictive firewall rules**: Internal servers can block all external traffic and only accept connections coming directly from the bastion host's IP address.
- **Having more detailed monitoring and logging**: Funneling all administrative connections through one centralized gateway simplifies auditing, session recording, and tracking access attempts.

### Host-based firewalls 
Protect individual host from being compromised when they're used in untrusted potentially malicious environments 

A **host-based firewall** plays a big part in reducing what's accessible to an outside attacker. It provides flexibility while ​only permitting connections to ​selective services on a given host ​from specific networks or IP ranges.

If the users of the system have admin rights, then they have the ability to change **firewall rules and configurations**

### Security information and event management systems (SIEMS)
A centralized log server, it has some extra analysis features too 

### Normalization
The process of taking log data in different formats and converting it into a standardized format that's consistent with a defined log structure 

# Examples of Things to Log

- **Login Attempts:** Successful and failed logins.
- **Firewall Traffic:** Source/destination IP addresses and ports.
- **Network Activity:** Devices communicating with each other.
- **Security Events:** Malware detections and suspicious activity.
- **System Errors:** Application and service failures.
- **User Activity:** Actions performed by users.

# Important Log Information

- Timestamp (when it happened)
- Event or error code
- Service or application
- User/account involved
- Devices involved
- Source and destination addresses


Once logs are centralized and standardized, you can write automated alerting based on rules 

#  ​Some examples of logging servers and SIEM solutions are...
- rsyslog
- Splunk Enterprise Security
- IBM Security Qradar 
- RSA Security Analytics 

### Microsoft 365 Defender

- **Microsoft 365 Defender:** An integrated security suite that helps organizations prevent, detect, investigate, and respond to cyberattacks.

### Defender Services

- **Defender for Endpoint:** Protects devices like computers, servers, and mobile devices from threats.
- **Defender Vulnerability Management:** Finds security weaknesses and helps fix them.
- **Defender for Office 365:** Protects email, links, and attachments from phishing and malware.
- **Defender for Identity:** Detects compromised user accounts and stolen credentials.
- **Azure AD Identity Protection:** Detects and helps resolve risks to cloud identities.
- **Defender for Cloud Apps:** Monitors and protects cloud applications and data.

### Defender Portal Features

- **Identities:** Monitors suspicious user activity.
- **Devices:** Monitors devices for threats and attacks.
- **Incidents/Alerts:** Displays security incidents and warnings.
- **Advanced Hunting:** Searches for suspicious files and activities.
- **Threat Analytics:** Provides information about current cyber threats.
- **Secure Score:** Rates security settings and recommends improvements.
- **Reports:** Provides information about an organization's security.

### User Account Control (UAC)

- **UAC:** Limits standard users' permissions to prevent unauthorized system changes.
- Administrator credentials are required for tasks like installing programs or changing system settings.
- Helps prevent users from making unauthorized changes to computers.


Lots of unprotected systems would be compromised **in a matter of minutes** if directly connected to the internet without any safeguards or protections in place.

Antivirus software will monitor and analyze things, like new files being created or being modified on the system, in order to watch for any behavior that matches a known malware signature 

antivirus tools can be another threat to our system, this is because ​It takes arbitrary and potentially malicious binaries as input and ​performs various operations on them. ​Because of this, ​there are a lot of complex code where very serious bugs could exist. 

Why are we still recommending it as a core piece of security design, we are because it protects against the most common attacks out there on the internet 

**Antivirus software** is just one piece of out anit-malware defenses 
a shortcoming of antivirus software today is that it can't protect against unknown threats

Binary whitlisting software operates off a white list. It's a list of known good and trusted software and only things that are on the list are permitted to run.

### Full-disk encryption (FDE)
Works by automatically converting data on a hard drive into a form that cannot be understood by anyone who doesn't have the key to "undo" the conversation

### Secure boot
Uses public key cryptography to secure these encrypted elements of the boot process 

It does this by integrated code signing and verification of the boot files 

### Platform Key
The public key corresponding to the private key used to sign the boot files 
This platform key is written to firmware and is used at boot-time to verify the signature of the boot files. 

![key Diagram](../../images/key.png)

When you implement a full disk encryption solution at scale, it's super important to think about how to handle cases where passwords are forgotten 

### Key escrow
Allows the encryption key to be securely stored for later retrieval by an authorized party 

### File-based encryption 
Where only some files or folders are encrypted and not the entire disk 

Home directory or file-based encryption only guarantees confidentiality and integrity of files protected by encryption 