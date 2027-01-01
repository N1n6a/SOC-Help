# Log Sources & Basics

Here's Log Sources & Basics in your voice. I wrote it mostly as prose, with one table for the log sources since that's where a table actually helps. Copy it and tweak whatever you like.

---

###  Log Sources & Basics

We've already talked about what a log is, and we've read plenty of them in the Alert & Detection, Authentication, and Networking files. This page is about something different: where logs come from, and how they end up in front of you :D

A SOC doesn't have one big log. It has hundreds of small ones, scattered across laptops, servers, firewalls, and cloud accounts. Your job is to know *which* one holds the answer to the question you're asking.

### Log Source Types

Think of each log source as a witness. Each one saw a different part of the story, and none of them saw all of it.
Not to waste more time, especially since we've talked a lot about logs in the past files, I've made a small table that should come in handy :)
| Source | Where it comes from | The question it answers |
|:---|:---:|---:|
| **Endpoint** | EDR, Sysmon, Windows/Linux system logs | What ran on this machine, and who ran it? |
| **Network** | Firewall, IDS/IPS, proxy, DNS server | Who talked to whom, and what did they ask for? |
| **Identity** | Active Directory, SSO, VPN | Who logged in, from where, and with what privileges? |
| **Email** | Mail gateway, Microsoft 365, Google Workspace | Who sent what to whom, and who clicked it? |
| **Cloud** | AWS CloudTrail, Azure, Google Cloud | Who changed what in the cloud environment? |
| **Application** | Web servers, databases, custom apps | What did people actually do inside the service? |

 **No single source tells the whole story, and that's why analysts jump between all of them.**

### How Logs Reach the SOC

Obviously, analysts don't log into every machine to read the logs; That would take too much time. The logs are collected and sent to a central place, usually the SIEM.  
  There are two common ways to do it:  
   By an agent (a small program installed on the machine that reads logs and ships them out). This is how EDRs and most Windows collection.    
  Or agentless collection. The device sends its logs by itself, most commonly through syslog. This is how firewalls and routers and many Linux services usually do it.        


### Parsing & Normalization

Here's a problem: every vendor writes logs differently. One firewall calls the source address "src", another calls it "source_ip", and a Windows log calls it "IpAddress".   
If your SIEM kept them as raw text, you'd need a separate rule for every product, so the SIEM parses each log (breaks the text into labeled fields) and normalizes it (renames those fields into one common set). After that, a single detection rule, like "10 failed logins in 5 minutes", can work across every source at once.  

When a search returns nothing even though you know the activity happened, a broken parser is a very common culprit. The log arrived, but the field you're searching for was never extracted.

### Time Matters

Logs from different systems only line up if their clocks agree. 
Machines keep time using NTP (Network Time Protocol), and if a clock drifts, its logs land minutes or hours away from where they really belong, and your timeline falls apart.  
 Time zones cause the same mess, which is why we always say to write time in UTC. When two events look impossible together, like a login that appears to happen after the file was accessed, check the timestamps before you check anything else.

### Retention & Log Tampering

Logs aren't kept forever. Retention is how long they're stored. It's a balance between cost, privacy rules, and how far back investigators might need to look. Many attacks are discovered weeks or months late, so a log that was deleted after 7 days may be the exact one you needed.

Attackers know this. Covering tracks by clearing logs is one of their classic moves (MITRE ATT&CK T1070).   
On Windows, clearing the Security log creates event 1102, and clearing the System log creates 104. Seeing one of those right after a suspicious login is a strong red flag, since normal users almost never clear logs. It's also why logs get sent to a *separate* central system. If the attacker wipes the local copy, your SIEM still has the original.

### Blind Spots

This is the most important idea on the page: **no logs doesn't mean no attack.**

A machine might not be sending logs because the agent crashed, logging was never turned on, a rule filtered the events out, or an attacker disabled it. A log source that suddenly goes silent is worth investigating, especially if it happens on an important server. And remember, you can only detect what you can see. Before you trust a "nothing found" result, ask yourself whether the right source was even collecting that day.

