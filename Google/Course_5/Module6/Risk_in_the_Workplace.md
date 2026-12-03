If your company handles credit card payments, then you have to follow the **PCI DSS**, or **Payment Card Industry Data Security Standard**

# PCI DSS objectives...
1. Build and maintain a secure network and systems.
2. Protect cardholder data.
3. Maintain a vulnerability management program 
4. Implement strong access control measures 
5. Regularly monitor and test networks 
6. Maintain an information security policy

Security is all about determining **risks** or exposure; understanding the likelihood of **attacks**; and designing **defenses** around these risks to **minimize** the impact of an attack 

Security risk assessment starts with **threat modeling**

High-value data usually includes account information, like usernames and passwords 

Typically, any kind of user data is considered high value, especially if payment processing is involved 

### Vulnerability scanner
A computer program designed to assess computers, computer systems, networks or applications for weaknesses 

### Penetration testing
The practice of attempting to break into a system or network to verify the systems in place

**Privacy policies** oversee the access and use of sensitive data 

It's a good practice to apply the principle of **least privilege** here, by not allowing access to sensitive or restricted data by default 

Any access that doesn't have a corresponding request should be flagged as a **high-priority potential breach** that needs to be investigated as soon as possible 

**Data-handling policies** should cover the details of how different data is classified 

Once different data classes are defined, you should create **guidelines** around how to handle these different types of data 

### Data Destruction
The process of making data unreadable so an operating system or application cannot access it. Used when devices or data are no longer needed.

**Three Data Destruction Methods:**

### 1. Recycling
Removes data while allowing the device to be reused.
- **Erasing/Wiping:** Overwrites data on a hard drive to remove it.
- **Low-level formatting:** Replaces data with zeros.
- **Standard formatting:** Removes the path to data but doesn't actually erase it. Data may still be recovered.

### 2. Physical Destruction
Physically destroys a device to prevent data recovery.
- **Drilling:** Drills holes into a device, but data may still be recovered from undamaged areas.
- **Shredding:** Breaks storage devices into small pieces, making data recovery difficult.
- **Degaussing:** Uses a powerful magnet to destroy data on storage devices.
- **Incinerating:** Burns the device to destroy its data.

### 3. Outsourcing
Uses a third-party company specializing in data destruction.
- Provides a **Certificate of Destruction** as proof that the work was completed.
- The certificate includes the destruction method, date, vendor, and other details.

**Important:** A certificate doesn't guarantee that the vendor is properly trained or audited.