# Security Testing

I use my Kali VM on the Host-Only network to test `robytech.local` and then check what shows up in Wazuh. Everything stays inside my own VirtualBox lab.

## What I tried so far

### Ping / network
After I switched from Internal Network (`labnet`) to Host-Only, Kali and the Domain Controller could ping each other. That was the first thing I had to get working before anything else.

### Null session / anonymous SMB
I tried listing users with a blank username and password. The Domain Controller blocked it (`ACCESS_DENIED`). At first I thought I did the command wrong, but looking it up, modern Windows Server blocks anonymous enumeration by default. So that result was actually good.

### Kerberos pre-authentication
I checked whether any accounts had “Do not require Kerberos preauthentication” turned on. With it off, AS-REP roasting didn’t work. I turned it on for one lab account on purpose so I could see what the hash looks like. After that test, I need to turn that setting back off — leaving it on is a bad misconfig.

### Service account
I created a SQL service account and set an SPN with `setspn`. Next I want to try Kerberoasting against it in the lab, then write how I’d fix it (strong unique password, better account type if possible, and watch the logs).

## Wazuh side
The Windows Server and Ubuntu agents both showed as Active. I still need to spend more time matching tests from Kali to the alerts. Event IDs I’m watching for:
- 4624 / 4625 — logon success / failure
- 4768 / 4769 — Kerberos tickets
- 4720 — new user created

I had to look some of these up the first time, so I’m keeping the list here.

## Still to do
- Finish the Kerberoasting test (lab only)
- Find the same activity in Wazuh
