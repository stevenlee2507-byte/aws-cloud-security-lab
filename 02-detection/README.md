# Phase 2: detection

Goal: know when something happens in the account, not just lock it down. 

12/12/26

Today I figured out why I couldn't find the ConsoleLogin for steven-admin yesterday. Root's login showed up in event history in us-east-1, so I thought steven-admin's would be right there too, but it wasn't. When I switched the region in the top right to us-east-2, steven-admin's logins were sitting right there. Event history only shows events for the region you're currently in, which was weird to me because it's the same account, but steven-admin's logins only showed up in us-east-2, and when I looked there, root's login was there too. So different sign-ins can land in different regions, and if you only check one region you can miss stuff. So I was basically looking in the wrong place the whole time.

After further research I realized the importance of this lesson. In real companies, attackers sometimes do stuff in regions the company doesn't normally use, because they know nobody's watching there. If a security team only looked at their main region they'd miss it completely, the same way I almost missed my own logins. 

I clicked into one of the ConsoleLogin events and read the details. It showed steven-admin as an IAMUser instead of Root like yesterday's events, the source IP, ConsoleLogin as Success, and that MFA was used.

![Login in us-east-2](screenshots/s6-01-login-us-east-2.png)
![Event details](screenshots/s6-02-event-details.png)

I also made my own trail, seclab-trail, so my logs get saved for real instead of only living in event history. Event history only goes back 90 days and you can't really do much with it, but a trail saves every event as a log file into an S3 bucket, where I can keep it as long as I want and hook it up to alerts later.

I went to CloudTrail, then Trails, then create trail, and named it seclab-trail. The most important setting was making it a multi-region trail, so it records every region and not just the one I'm in, which is exactly what yesterday's us-east-2 thing taught me. I had it make a new S3 bucket, seclab1-cloudtrail-logs-steven-2026, to store the logs. I also turned on sending the logs to CloudWatch Logs with a log group called seclab-cloudtrail-logs, because that's what I'll need to build alarms off of later in the lab.

After it was made I checked the trail page, and it said Logging was on and multi-region was Yes. I'm saving the actual testing part for tomorrow, since the whole point is to prove the trail actually catches stuff and not just that it exists.

![Trail created](screenshots/s6c-01-trail-created.png)
![Multi-region on](screenshots/s6c-02-multi-region-on.png)
