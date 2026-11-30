# Ticketing and Shift Handoff

In the last file, we talked about what to write down. Let's now talk about where it gets written and how it travels; From a ticket, then from one analust to the next when the shift ends.

### Ticketing

A ticket (Or case, however you wanna call it) is the official record of a piece of work.
In a SOC, it's usually created for an alert that needs investigation, or for an incident that is being handled.
If an alert is "Look quick, something happened", then the ticket is telling who's dealing with it, what they've done, and where it stands.

So... why not use a SIEM or a chat?
Simply because alerts and chat messages disappear. A ticket gives you ownership, history, accountability, tracking, metrics, and evidence for audits & reviews.

Ticketing tools will vary by company. Large enterprises will often use ServiceNow, while some SIEM/SOAR tools have it built-in! (Such as Splunk or Sentinel)

#### Ticket types

- ***Alert Ticket*** : Created from an alert that needs a look (Most of Tier 1's day XD)
- ***Incident Ticket*** : A confirmed security incident being handled!
- ***Request Ticket*** : Someone is asking for something; "Please block this domain", "Check this suspicious email"
- ***Problem/Tuning Ticket*** : More about fixing something rather than an attack. Could be a noisy rule that needs tuning.

It's normal and common for 1 incident ticket to have many alert tickets linked to it.

#### Ticket Lifecycle

Names change between companies, but that doesn't usually matter. What matters is executing it right ;)  

Here's some statuses and meanings that should help you understand it:
- ***New*** : Alert just landed and nobody has touched it yet.
- ***Assigned*** : Someone owns it.
- ***In Progress*** : The owner is actively investigating.
- ***Pending/ On Hold*** : Waiting on something outside your control (A user's reply, another team, a vendor. Just mention what it's waiting for, so it won't be sitting for days on end :D)
- ***Escalated*** : Passed to a higher tier or another team.
- ***Resolved*** : The work is done. A verdict and action are recorded.
- ***Closed*** : Confirmed finished, usually after a review.


#### Ticket Fields

Although tools come with already built-in fields, it's still important to know them! Who knows, you might needs it to search or track them.

- **Title** : Short & Specific      
- **Severity & Priority** : Not the same thing.     
- **Status** : Where it is in the lifecycle     
- **Owner/Asignee** : Who's responsible right now.  
- **Category/Type** : Phishing, malware, brute force, policy violation.     
- **Affected assets & user** : Hosts, accounts, IPs, etc.   
- **Timestamps** : Created, last uploaded, resolved (In UTC)    
- **SLA Timer** : How much time is left.    
- **Verdict** : TP/FP/ suspicious, benign/malicious     
- **Tags & Links** : Related tickets, MITRE ATT&CK, techniques, IOCs.       

For the title, use a clear description of the attack; "Suspicious PowerShell spawned by Word on WS-102", "Possible brute force on SSH, web-01, source 203.0.113.50".

---
Also, update the ticket as you work. A ticket is a living record, not something you just fill in at the end.
Add a comment for each meaningful step. Update the status whenever it changes. Note what you're waiting and what you're waiting for. Attach evidence to the ticket directly and don't just mention it. Record time-sensitive actions with exact timestamps.

Your ticket should easily be picked up by someone else. If it can be continued without you asking anything, then yes. Your ticket is in good shape.     

---

#### Linking, Duplicates, Merging
The same activity often triggers several alerts. Don't investigate the same thing 3 times; Just link them to one main ticket and note it. This is what duplicates are.  
If you notice that today's alert involves the same IP as last week's, link them. That connection might be the whole story.  
If, and when, alerts turn out to be part of one attack, roll them into a single incident ticket so the full picture is in one place.

#### Closing a Ticket Properly
If you don't close it properly, someone else might assign to it. So before you close, make sure of this checklist: 
- [ ] Verdict is recorded with reasoning?
- [ ] Is the action taken written down?
- [ ] Is the evidence attached?
- [ ] Are there any follow-ups created as their own tickets?
- [ ] Is the closure reason clear?

And about closures: Be careful with FPs. Write *why* it's a false positive. "FP" with no explanation is exactly the note that looks bad later if it turns out to be real.   

#### Ticketing Mistakes
- Vague titles ("Alert", "Issue")   
- Silent tickets with no updates for hours  
- Wrong status (Leaving it as "New" or "In Progess" when it's actually waiting) 
- No owner, so everybody assumes someone else has it    
- Notes in chat only with nothing in the ticket     
- Closing without reasoning.    
- Mixing facts and guesses, and not labelling which is which
- Copy-pasting the raw alert and calling it documentation

### Shift Handoff

SOCs often run 24/7, so analysts work in shift (You can't carry a 24 shift all by yourself XD). A shift handoff, or handover, is the moment where one analyst passes everything in progress to the next one.
This is one of the most dangerous moments in a SOC. Information gets lost, assumptions get made, and an attack that was half-investigated at 17:59 can be forgotten by 18:05. 

#### Handover failures
Misunderstandings, "Follow-The-Sun" (Teams in different timezones) shifts, and bad communication is what leads to a bad shift handoff.

"I assumed you know" is one of the destructive miscommunications. Context that's obvious to you isn't obvious to the next person, especially if they're in a different country/place.
Rushing at the end of the shift, notes only in your head or a private chat, unclear ownership, missing "why" and time zone confusion are other reasons that lead to it.

#### What A Good Handoff Includes:
1. Active Incidents
- What's happening, and the current status  
- What's been done, and what's still pending    
- Who's involved (owners, other teams, management)  
- Any actions that are time-sensitive ("We're waiting for IT to disable the account, expected by 20:00 UTC")  

2. Open Tickets
- Anything in progress and where you stopped  
- Anything pending, and what it's waiting for   
- Anything about to breach its SLA

3. "Suspicious-but-unconfirmed" items
- Things you weren't able to rule out
- What you'd check next if you had more time

4. Environment changes and noise
- Unusual spikes in alerts or a rule that's suddenly noisy  
- Planned maintenance, vulnerability scans, or tests that will trigger alerts (so the next shift doesn't panic) 
- Systems that are down, or tools that aren't working properly.

5. Requests & Follow-Ups
- ANything promised to another team or a user
- Calls or messages expected from someone.

6. Anything unusual that doesn't fit elsewhere
- A feeling, a pattern, something small that bothered you; Flag it. A good analyst's gut feeling is valuable information.

Here's a layout you can use: 
> **Shift Handoff** : [Date] | [Outgoing Analyst] → [Incoming Analyst]      
> **Shift** : 06:00-14:00 UTC → 14:00-22:00 UTC     
> **Active Incidents** :    
> - INC-1042 : Possible Malware on WS-102 (High)       
>       - Status : Host isolated at 11:41 UTC. TIer 2 reviewing decoded PowerShell.     
>       - Waiting on : Tier 2 for persistence check. IT for credential reset.              
>       - Next step : Check if other hosts contacted 203[.]0[.]113[.]231.       
> **Open/Pending Tickets** :        
>       - TKT-3381 : Brute force on web-01. Pending reply from the user (asked at 12:10 UTC)        
>       - TKT-3390 : Phishing report. SLA expires at 15:30 UTC.     
> **Suspicious, Unconfirmed** :     
>       - Odd login from a new country for a finance user. Couldn't reach the user yet.     
> **Environment Notes** :       
>       - Vulnerability scan from 10.0.0.15 scheduled tonight at 20:00 UTC (expect port-scan alerts, benign)        
>       - EDR agent offline on 3 hosts, IT is aware     
> **Follow-ups** :      
>       - I promised the helpdesk an update on TKT-3355 by end of day.      


A good handoff is a mix of both written + verbal. 
Written is the permanent record (In ticketing system, a shared doc, handoff channel, etc.). Verbal is aa quick call or in-person chat to walk through the important parts and answer questions.
Writing makes sure nothing gets lost. Talking makes sure it's understood. If you can only do one, do the written one, but for active incidents always try both.

---

#### Ownership Transfer
You have to be expkicit about who owns what. Until that's clear, a ticket is in the danger zone, where both people may assume the other has it. Always update the owner field in the ticket too, so the system matches reality. 

#### Receiving Side
Handover is a 2-way job. If you're the incoming analyst:
- Read the notes fully before the outgoing analyst leaves so you can ask questions.
- Ask about anything unclear.
- Confirm what you own and what's still with someone else.
- Review the queue yourself, and don't rely only on what you were told.
- Pick up the time-sensitive items first.

#### Handoff habits 
Keep notes during the shift, and don't try to reconstruct them in the last 10 minutes. That's how tickets get bad.      
Start the handoff early, ideally 15-30mins before the shift ends so that you won't be in a hurry.   
Use UTC and exact times.    
Be honest about what you didn't finish, because that's more useful than hiding it.  
Include the "why" behind any instruction.   
Keep the tone neutral and factual with no blame.
Don't dump the problem. Handong over a mess with no explanation isn't a handoff; it's abandonment!

#### Ticketing & Handoff Connection
They're 2 halves of the same system.        
If your tickets are clean, your handoff takes 5mins. If your tickets are messy, you'll spend the whole handoff trying to explain what happened, and something still gets missed.