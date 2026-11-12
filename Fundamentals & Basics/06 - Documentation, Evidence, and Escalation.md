# Documentation, Evidence, and Escalation

You can be the best analyst in the world, but if you can't prove what you found and hand it to the next person clearly, your work is almost useless.
This page is about the three habits that turn an investigation into something other people can trust and act on ;D

### Documentation

Documentation is writing down what you saw, what you checked, what you found, and what you decided. Simply: if it isn't written, it didn't happen.

So, why does this really matter so much?
- You will forget why you closed it after a couple of other alerts.
- Somebody else will read it; whether a Tier 2, in the next shift, a manager, or even an auditor months later.
- It protects you. If a closed alert turns out to be an incident, your notes show you made a reasonable decision with the info you had!
- It improves detection! Patterns in old tickets are how rules get tuned.

###### Quick look into a good ticket :
- A Summary : One or two sentences, 3 max. What happened, in plain & easy words.
- Alert Details : Rule name, time, severity, source (SIEM/EDR)
- Affected assets : Host, user, IPs involved.
- Timeline : What happened (in order), with timestamps
- Investigation Steps : What you checked and what each check showed
- Findings : The facts you confirmed.
- Verdict : TP/FP/Suspicious, and benign/malicious
- Priority : Severity + Context
- Action Taken : Closed, escalated, contained, and who you told.
- Next Steps : What still needs to be done, and by whom.

---

But... what makes a good note bad and a good note good?

Well, a good note usually is summed up and it differs a fact from an assumption.
Take these for example: 

> Looked at alert. PowerShell executed, and attacker logged in from 203.0.113.50.

> **Summary**: Word spawned an encoded PowerShell command on WS-102 (user John Doe) at 14:32 UTC, which then connected to 203.0.113.231.    
> **Checked**: The IP is flagged as malicious on VirusTotal. John received an email with an attachment at 14:30 UTC. No other hosts contacted the IP in the last 24 hours.  
> **Verdict**: True Positive, malicious.    
> **Action**: Escalated to Tier 2 as high priority. WS-102 isolated through EDR at 14:41 UTC.

You can clearly see the difference between the bad and the good note.
The bad note assumed who is the attacker, it gave a very brief summary with no useful information.
The good note was very specific; It explained the attack, the machine on which it was carried out on, the user, the time, and a very well written investigation!

---

###### Good Documentation Habits

- Use UTC for timestamps. Different systems and mixed time zones can ruin your timeline.
- Write in order. Timelines go from first event to last.
- Be specific! "A bad IP" is useless. "203.0.113.231 flagged by 14 engines on VirusTotal" is useful.
- Stay neutral. No jokes, no blame, no "the user was careless". Don't kill other's motive for yours XD
- Write while you investigate, not after. Notes written from memory are always worse.
- Keep it short but complete. A reader should understand it in a minute.
- Don't paste secrets, such as passwords or tokens. Note that it exists and where, but not the value itself.
- Defang indicators when you write them in notes or reports!

#### Defanging IoCs

When you write a malicious link or IP in a ticket, email, or chat, someone might click on it by accident. Defanging makes it harmless by breaking the link on purpose. For example : 
"htpt://evil-site.com/payload.exe" becomes "hxxp://evil-site[.]com/payload[.]exe"
Readers can still understand it, but a stray click won't do anything. Many SOC tools can do this for you.
One such tool is [defang.me](https://defang.me/)

#### Shift Handover

Since SOCs run 24/7, your documentation must also cover the handover to the next shift. A good handover note would be something like:
- What's still open, what's waiting on someone
- What's suspicious but unconfirmed
- Anything unusual you noticed (Spike in alerts, noisy rule, etc.)
- Any ongoing incident and its current status

### Evidence

The proof that backs up your findings. Without it, your verdict is merely an opinion.
But what exactly can be classified as evidence?
Well... Logs(Auth, process creation, firewall, proxy), alerts & telemetry (The SIEM alert itself and EDR data), screenshots (Dashboard, email, or even a tool result!), email data (Original email with headers, not just a screenshot of the body), files & hashes, network captures (PCAP files), and lastly.. memory or disk images (Although usually collected by incident response and not Tier 1)

But how do we know if the evidence is correclty preserved and well-handled? We follow some rules :D
First, don't change the original. Try to work on copies whenever possible.
Second, collect before you clean! Don't wipe or reboot an infected machine before evidence is gathered (It can erase the evidence). However, you can isolate it from the network, but ask your team's process first.
Thirdly, record how you got it. Where it came from, who collected it, and when it was collected and happened.
Fourth, HASH IT!! A hash proves the file hasn't changed since you collected it.
Fifth, store it safely. In the approved location with limited access. Never on your personal machine or a random chat.
And lastly, keep it as long as the policy says. Don't delete the evidence early.

Also, follow the order of volatility to preserve evidence. Since some evidence disappears faster than others, you need to preserve the volatile one first.
Start from the most fragile : RAM.
Work your way through them after the RAM; Network connections & running processes, temporary files & caches, disk contents, and logs on remote systems and backups.

###### Chain of Custody
The record of who handled the evidence, when, and what they did with it. From the moment it was collected until now.
Most Tier 1 work doesn't need a formal chain of custody, but in serious incidents (legal action, HR cases, law enforcement) a broken chain can make your evidence worthless, so build the habit early :)

--- 

Now remember that an alert isn't proof. It is simply the system saying something happened.
A strong ticket links every claim to a piece of evidence.

---

### Escalation 

Escalation is passing an alert or incident to someone with more experience, authority, or access to handle it.
It is not a failure, and it's not a 'giving up'. Knowing when to escalate an dhow to do it well is one of the most important skills in SOC.

There's 2 types of escalation: Functional and Hierarchical.

**Functional** means to send it to someone with deeper technical skills. This means the escalation goes up through the tiers. From Tier 1 all the way to Tier 3, or maybe even the malware analysis team.
**Hierarchical** means to give the choice to someone with the power to make bigger decisions. Maybe sent to the SOC lead, or to the security manager, or even to the CISO.

Some situations can even call for other teams; IT may be needed to disable an account, legal/HR to deal with an insider threat, or communications to face a public-facing breach.

###### When to escalate
- You have confirmed or strongly suspect a True Positive
- The priority is High or Critical
- A critical asset or privileged account is involved
- There are signs of spreading (Lateral Movement) or data theft (Exfiltration)
- You're stuck or the case is outside your tier or skill.
- The SLA is about to be missed
- The playbook tells you to (Many do for specific alert types)
- Your gut says something is wrong and you can't explain it away.

Keep in mind that it is better to escalate and be wrong than to stay quiet and be right. Nobody gets in trouble for a well-documented escalation that turns out to be a false alarm. People *do* get it trouble for sitting on a real attack.

###### When *not* to escalate
- Don't escalate a clear false positive just to be safe. That floods Tier 2 and creates alert fatigue one level up.
- Don't escalate without doing basic triage first. Tier 2 expects you to have collected the basics.
- Don't escalate with "this looks weird" and no evidence!

###### *After* you escalate
- Stay reachable, since you may be asked for details.
- Keep your ticket updated and add what the next person does and learns.
- Follow up if you don't hear back within the expected time
- Learn from it. Read what Tier 2 found and consider it free training on how deeper investigation works ;)
- Don't take it personally if they say it was a false positive. That's how you calibrate your instincts.

Sometimes the alert is also handed back down with feedback. Read those carefully, since they're how yo get better at triage.

---

Now let's take a look into the previous ticket example, but this time escalation instead of ticket. Like before, I am using a "bad, good" example.

> Look at WS-102. Something is off with PowerShell. Likely came from 203.0.113.231.

> **Escalating**: Possible malware execution on WS-102, High priority. At 14:32 UTC, WINWORD.EXE spawned an encoded PowerShell commannd on WS-102 (user : John Doe). The command connects to 203[.]0[.]113[.]231, which is flagged malicious on VirusTotal (14 engines). John received an email with a .docx attachment at 14:30 UTC (original email and headers attached). No other hosts have contacted this IP in the last 24h.      
> **My Assessment**: True Positive, likely a phishing-delivered payload. I have not yet decoded the command.    
> **Done so far**: WS-102 isolated via EDR at 14:41 UTC.        
> **Needed**: Please review the decoded command, check for persistance, and decide whether to reset John's credentials.

---

Alright, and now that you know all this... what are you supposed to do with it?
Well, it is your main job. Document alerts, provide evidence, and escalate it (if needed).
Consider it a loop : 
Without documentation → evidence has no story
Without evidence → documentation is just an opinion
Without both → your escalation is merely a feeling.

Do all 3 well and you become the analyst everyone wants on shift :D