# Authentication

Almost every attack ends up needing access, and access usually means getting past a login. That's why authentication logs are some of the most valuable logs you'l' ever read.

### Authentication vs Authorization

People mix these up all the time, so let's separate them.   
Authentication (AuthN) happens first, before authorization (AuthZ). Authentication could be a password, an authenticator code, a fingerprint.. While Authorization are basically access controls.   

There's also a third one: Accounting. It means logging what you did, so everyone can be held accountable for their actions. 
Together, they're called AAA. Your logs are the "Accounting part".

#### Authentication Factors
A factor is a type of proof that you are who you claim to be.
It can be something you know, something you have, or something you are! It can range from a password, to a security key, and even to a fingerprint. 
If you use two factors, that's called Two-Factor Authentication (2FA), and if you use multiple, it's Multi-Factor Authentication (MFA). The more factors you use, the better.   
MFA matters because it makes a stolen password alone is no longer enough.   

#### Password Storing
A proper built system never stores your actual password; It stores a hash of it. When you log in, it hashes what you typed and compares it to the hash stored in the database.  
To further add another security layer, passwords are salted with random data before hashing, so that 2 users with the same password get different hashes.   
And for an even further layer, use a slow purpose-built algorithm (Such as bcrypt, scrypt, Argon2) to make guessing slower. 

Avoid unsalted hashes and obsolete algorithms (MD5, SHA-1, etc.), since they can be cracked quickly.    
If a hashed database is leaked, it can be downloaded by an attacker and cracked offline; That's why long, unique passwords matter.  

#### Common Authentication Methods 
Local accounts, stored on the machine itself.   
Directory services (Active Directory, LDAP) are one central place for company accounts, so you log in once and it works across the network. 
Kerberos is a ticket-based protocol Windows domains use. You prove your identity once and get tickets to access services.   
SSO (Single Sign-On), log in once and access many apps by using standards like SAML or OAuth/OIDC.  
Keys and tokens could also be used; SSH keys, API keys, session cookies, access tokens.. they all prove identity without typing a password each time, so if they're stolen, consider yourself already impersonated by an attacker :)    

A special mention for something already written above; Sessions. After you log in, the system gives your browser a session cookie. If an attacker steals that cookie, they can skip the whole login entry, even with MFA.   

#### Authentication Attacks
Authentication can be attacked in a lot of possible ways, and in this job, we have to know what to look for that shows us it happened: LOGS!    
Starting with the easiest : Phishing. The user is tricked into handing over their credentals. Check for a successful login from a strange location and no failed attempts.  
I shouldn't even go through brute force by now. Look for lots of failed logins for one user in a short time.    
Another password guessing technique is password spraying. Attackers try 1 or 2 passwords across many accounts, showing a few failures spread across many users, all coming from 1 source. **NOTICE** how it stays under the 10 failed logins on one account threshold? That's why a good detection also counts failures per source IP across many users.    
Kerberoasting is an attack method that requests service tickets to crack offline. Look for unusual spikes in Kerberos service ticket requests.  
Pass-The-Hash is basically the reuse of a stolen hash or Kerberos ticket instead of the password. The logs will show logins that don't match normal patterns, often between internal hosts. 

#### Find the Logs

##### Windows
You have to open the Event Viewer. You can do it in a couple of different ways; ***1***, by using the Start Menu, type Event Viewer and select the top result (Run it as admin!). ***2***: With Power User menu, right click the Start Windows button or press Win+X and choose Event Viewer. If you're feeling like using the cmd, ***3***; eventvwr.exe. This also works with the Run console (Win+R).

Now that you're in the Event Viewer, take a look through this table :)

| Event ID | Meaning |
| :--- | ---: |
| 4624 | Successful logon |
|4625 | Failed logon |
| 4634/4647	| Logoff |
| 4648 | Logon using explicit credentials |
| 4672 | admin privileges assigned |
| 4720 | A user account was created |
| 4768/4769 | Kerberos ticket requests | 

And if you want to go further through them, here's a website you can use : [Randy's Windows Security](https://www.ultimatewindowssecurity.com/securitylog/encyclopedia/default.aspx)

Windows 4624 also has a Logon Type field that tells you how they logged in: 2 is at the keyboard, 3 is over the network, 10 is Remote Desktop (RDP). A type 10 from an unexpected IP is worth a look.   

##### Linux

In Debian and Ubuntu-based distributions, the logs are located at /var/log/auth.log 
If you're using an RHEL or Fedora distro, they're at /var/log/secure    
For systemd systems, the command "journalctl -u sshd" shows you SSH logs.   

#### Signs to look for
When you investigate a login alert, these are the questions that separate an attacker from a forgetful user:    
- Failed for several times, then success. Was it the user?
- Follow a baseline. Is this IP/location normal for this user?  
- An impossible travel. Where did the attack originate from?    
- Is it a normal user, or an admin/service account??    
- What happened after? New account created, privilege changes, mailbox rules, data access..?    
- Was MFA required? Was it satisfied normally or after a flood of prompts?  

### Good Authentication Practices (Defender's side)
- Use MFA, especially for admins and remote access. If there's anything more Phishing-resistant, do it too.
- Long, unique passwords and a password manager. Implement account lockout and rate limiting to slow down brute force.
- Don't give accounts more access than they need. Implement least privilege on them.
- Disable unused and default accounts, and watch service accounts (they often have weak or never-changed passwords).
- Monitor and alert on the patterns above. 