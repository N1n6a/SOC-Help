# Communication

Here's something nobody tells a beginner: A huge part of SOC work isn't technical. 
You can decode the PowerShell, trace the attacker, and map the whole thing to ATT&CK.. but if you can;'t explain it to the person who has to act on it, none of it matters!

So why does it matter so much?
Because unclear messages cause delays, and delays on an incident cost real damage.  
Because most handoff and escalation failures are communication failures in disguise.    
Because technical skills get you hired, but communication gets you promoted ;)      

---
### Audience
 
To clearly communicate and explain the same incident to other people depends highly on what they need to know and what they will do with it. You can't explain an incident technically to a regular user and expect them to understand everything.

With **ellow analysts and higher tiers*, you can use technical details, evidence, and what you checked. Obviously, they'll understand technical terms; You can talk with them like a geek XD. The same goes for IT and system admins, but keep it to clear actions. You have to discuss with them what to do on their systems and how urgent it is.   
*Regular users* (oftentimes) don't have a very technical vocabulary. They may understand simple terms, but it's better to keep it to simple words and a step-by-step approach and no jargons. Have patience, and don't end up yelling at them, they're trying their best too (Even if you see them as the cause of an alert XD)   
*Managers* don't have time to waste. They care about the impact, risk, status, and what's needed from them. Keep your talk short, in plain language, and focused on the business effect.  
And if you thought keeping it short with the managers was enough, it gets even shorter with the *executives & leadership*. These people have excel sheets to look at the whole day, they keep track of financials (most of the time, some may have other tasks at hand too) and make financial decisions. Talk with them about the money, the reputation, and legal capabilities.    
But do alerts affect any of the *HR* work? Well, sometimes, yes. Tell them the facts, timelines, and data involved so that they know how and who to hire (If needed). Keep the talk careful, factual, with no speculations.   
As for *external parties*, don't share any private information. Keep the talk only to approved info, and only if you get approval from the right person.  

Here's an incident for three different audiences:
> **To Tier 2** : WINWORD.EX spawned an encoded PowerShell command on WS-102 at 14:32 UTC, connecting to 203[.]0[.]113[.]231 (Malicious on VirusTotal). Host isolated at 14:41. Need a persistence check.   
> **To user (John)** : Hi John, our security system flagged soomething unusual on your computer after you opened an email attachment today. We've disconnected your computer from the network as a precaution. Please don't turn it off, and we'll be in touch shortly about next steps.    
> **To the Manager** : One workstation was likely infected through a phishing email this afternoon. It's been isolated, and there's no sign yet of spread to other systems. Investigation is ongoing, and I'll update you at 17:00 UTC. 

### Core Rules of Good Communication
1. Lead with the point (BLUF)   
BLUF = Bottom Line Up Front. Say the most important thing first, and the details after. 
"We have a likely compromised account (finance user). It's been disabled. Here's what I found..." is better than "I was looking through the logs and I noticed something, and after after checking a few things.."  

2. Be clear and short   
Short sentences. One idea per sentence. Cut filler. If a message can be understood in 30sec, it should be.

3. Be specific  
"Something is wrong with the server" is not a message.  
"web-o1 is making outbound connections to an unknown IP on port 4444 since 02:10 UTC" is.   

4. Separate facts from assumptions  
Same rule as in documentation. Say that you confired it, or you suspect it but haven't confirmed it.    

5. Say what you need    
Every message should end with a clear ask or next step. If you need something, say it, and say by when. 

6. Avoid unnecessary jargon 
Use technical terms with technical people. With everyone else, explain it simply. If you must use a term, add a short explanation.  

7. Stay calm and neutral    
Panic spreads faster than malware. A calm, steady tone makes people more likely to follow your instructions.    

8. Don't blame  
"The user clicked a bad link" isn't helpful and it makes people hide mistakes next time. Phishing works because it's convincing. You want people to report quickly, and they only will if they're not afraid of you.    

### Channels
The ticket channel is for official record; findings, decisions, evidence. It's not for urgent things.   
Chat (Slack/Teams) is for quick questions, coordination, and fast updates. Don't send anything important without copying it to a ticket.    
Email is ***ONLY*** for formal updates, communication with users or other departments, and anything else that needs a paper trail. Don't use it to communicate or reach somebody on an email if you can't reach them on the chat.   
Keep phones & calls for urgent issues and active incidents. It leaves no record, so you might want to write a summary afterward ;)  
Incident bridge (sometimes called the war room) is for major incidents with many people involved. It needs a leader and structure, or else it easily turns into chaos.  
Face-To-Face is usually in handoffs and sensitive topics.   

Talk when it's urgent, write when it matters. Also, have a secure channel or out-of-band comm. If an email or chat is compromised, the attacker could get tipped over it.


### Sensitive Info Handling

Need-To-Know : Share info only with people who need it to do their job. More people in the loop means more chances of a leak or misinformation. 
TLP (Traffic Light Protocol): A labelling system for how freely information can be shared. You'll see it in threat intel reports and incident notes.    

TLP:RED is for named recipients only. Don't share further.  
TLP:AMBER is for limited sharing inside the organization and trusted partners if needed.    
TLP:GREEN can be shared within the community but not publicly.  
TLP:CLEAR means there's no restrictions, and info can be shared publicly.   


### Communicating with Users

- Be polite and calm    
- Reassure them if they did the right thing by reporting.   
- Give clear, simple steps. "Please don't open the attachment, and delete the email from your inbox" beats a technical lecture. 
- Don't blame or lecture!!! 
- Verify identity before sharing anything sensitive. It's a classic trick for an attacker to impersonate a "helpdesk" or "security team", so make sure the person you're talking to is who they say they are.   
- Close the loop. Tell them the outcome to encourage them to report next time.  

### Comms during an Incident

During an active incident, communication matters more than usual, and is harder to do well. Things move fast, people are stressed, and information changes by minute.   
Set roles clearly. Someone leads the incident, others investigate, and somebody else is reponsible for communicating updates. Don't have everyone talking to everyone, or it gets messy easily. 
Give regular updates, and agree on a cadence (30 or 60mins for a major incident), so you won't leave stakeholders to assume the worst when they hear nothing.   
Pick one source of truth; The ticket, or incident channel. Keep the official status tied to one place, so other people don't have 5 conflicting versions of reality.    
Here's an update format :   
> **Incident update** : INC-1042 | 15:30 UTC    
> **Status** : Contained  
> **What we know** : Phishing email led to malware execution on one workstation (WS-102). Host isolated at 14:41 UTC.     
> **What we don't know yet** : Whether any credentials or data were taken.  
> **Actions underway** : Tier 2 reviewing the malware command. IT resetting the user's credentials.     
> **Needed from you** : Approval to block the sender domain company-wide.   
> **Next update** : 16:30 UTC.  

### Written Communication Tips

- Subject lines should say something. "Action needed: Approve domain block (INC-1042)", for example.    
- Use structure; short paragraphs, headings for longer messages.    
- Put times in UTC or state the zone.   
- Defang IOCs (Explained before; hxxp://evil[.]com) 
- Re-read before sending, especially if you're tired or stressed. A typo in an IP address can cause a lot of wasted time ;) 
- Don't write angry; Chat and email are permanent, and might be read in a legal case!   

### Verbal Communication Tips  
- Say the headline first then give details. "We've confirmed phishing compromise, here's what we know..."   
- Slow down on calls, especially when giving IPs, hostnames, or hashes. Spell out unclear letters if needed.    
- Confirm understanding. "Just to make sure we're alligned; you'l disable the account, and I'll update the ticket. Right?"  
- Follow up in writing. A short message after any important call keeps the record straight. 
- Listen. The person on the other end probably knows something you don't; maybe that a server is running a test today.  

### Feedbacks

#### Receiving
Don't take it personally. It's about the work, not you. If it's vague, ask for specifics.   
Thank the person and apply it. That's how you improve faster.   

#### Giving
Focus on the ticket/action and not the person. You don't have to throw blame on him just because he's new.  
Be specific; "Next time, add the timestamp when you isolate a host". Mention what went well.    

### Common Communication Mistakes   
- Too much jargon with non-technical people 
- Too little detail with technical people   
- Burying the point in the middle of a long message 
- Vague words like "weird", "some", "a lot", "soon".    
- No clear ask or deadline. 
- Presenting guesses as facts   
- Blaming users 
- Using chat for something that belongs in the ticket   
- Over-sharing sensitive details in public channels 
- Radio silence during an incident. 
- Talking to the press or customers without approval.   
- Hiding mistakes.  

---


And lastly, asking for help isn't a weakness; that's how you build up from your mistakes. Good luck :)