# bronze-analysis
cyber security web analysis for deloitte
I recently participated in Deloitte's job simulation on the Forage platform, and it was incredibly useful to understand what it might be like to participate on a cyber security team at Deloitte.

I was able to help a client determine the source of a data breach and answer questions to identify suspicious user activity.

Doing this program confirmed that I really enjoy working on cyber problems for clients and I'm excited to apply these skills on a team at a company like Deloitte.
I just completed Deloitte Australia's Cyber Job Simulation on Forage. In the simulation I:
 * Completed a job simulation involving reading web activity logs
 * Supported a client in a cyber security breach
 * Answered questions to identify suspicious user activity

 automated polling
Dec 11, 2026
·
Ntobeko Shange
Two sessions look automated, and one of them is linked to a second session withmatching request times. Both need to be confirmed with the account owners.
Part 1: Could an attacker reach the dashboard from the internet?
The log cannot answer this on its own. Every entry comes from an internal address(192.168.0.x), and the log does not record how each request reached the server.
A reverse proxy in front of the dashboard would make the logged IP the proxy's, notthe client's.
Check whether the dashboard has public DNS, port forwarding, a public proxy or loadbalancer, and whether the VPN gateway reaches the intranet.
The network layout is needed to settle this.
Finding 1: Hourly automated polling
IP 192.168.0.101, user ID
mdB7yD2dp1BFZPontHBQ1Z
Logged in at 2021-06-25 16:14:54, then loaded the dashboard normally.
From 17:00:48 on 6/25, requested the status of all four factories (meiyo, seiko,shenzhen, berlin) at :00:48 every hour, in the same order.
Each hourly run is API calls only. No page, CSS or JS requests come before them, sothe page was never refreshed.
Intervals are exactly 3600 seconds, to the millisecond. A person does not do that.
From 00:00:48 on 6/26 the requests return 401 for about 16 hours, which fits anexpired session with the script still running. The client logged in again at 16:04 on 6/26and resumed the hourly pattern.
This looks like a script running under a real user's session.
Finding 2: A session with matching request times
IP 192.168.0.41, user ID
mdB7yD2dp1BFZPontHBQej
1 / 2
This session starts at 2021-06-25 16:14, and its login and dashboard load fall within thesame second as those of 192.168.0.101. Its later requests land on identical timestamps:16:15:18, 16:16:09, 16:16:48, 16:17:30 and 16:18:39.
Two independent people almost never produce matching request times like this. The twouser IDs differ only in their last few characters, so one session may have been cloned ordriven by the same script. Treat it as linked to Finding 1 until shown otherwise.
Summary of flagged sessions
Limits of the evidence
The Resources section diagram referenced in the scope was not available, so theanalysis used the stated hints and the log's structure.
Hourly polling could be a legitimate monitoring integration. Nothing in the log showsone, and the account owner must confirm it.
The log does not show what the script did with the data, or whether anything left thenetwork.
Next steps
IP
User ID
Evidence
Assessment
192.168.0.101
mdB7yD2dp1BFZPontHBQ1Z
Hourly API polling at :00:48,no page loads, 401 run andre-login
Likelyautomated
192.168.0.41
mdB7yD2dp1BFZPontHBQej
Requests at identicaltimestamps to 192.168.0.101
Linked, needsreview
Confirm with the owners of user IDs
mdB7yD2dp1BFZPontHBQ1Z
and
mdB7yD2dp1BFZPontHBQej
whether they run any scripts.
Identify the devices at 192.168.0.101 and 192.168.0.41 from DHCP or asset records. Theaddresses are static, so this should be quick.
Review how the dashboard is exposed to the internet to answer Part 1.
