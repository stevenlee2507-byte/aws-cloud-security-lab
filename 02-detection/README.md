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

12/13/26

Today I tested the trail. The plan was this: sign out, sign back in as steven-admin, wait, then find that new ConsoleLogin in the trail's S3 bucket. If it shows up in the bucket, the trail works.

However, today a problem occurred. I signed out and back in, waited about 15 minutes since CloudTrail doesn't deliver log files right away, then went to my bucket and clicked through the folders, AWSLogs, then my account ID, then CloudTrail, then the region, then the year, month and day. I opened a few of the log files and my login just wasn't in any of them. There were other events in there, so the trail was clearly writing something, but not the one login I was looking for.

I didn't want to just assume the trail was broken, so I'm writing down what I know so far. The trail says it's logging, files are showing up in the bucket, but my specific login isn't there. Later I will digging into where it could have gone.

Time I signed back in: 12/13/26 4:58 PM ET / 21:58 UTC

![Bucket folders](screenshots/s7-01-bucket-folders.png)
![Log file without login](screenshots/s7-02-log-file-without-login.png)

After a break I tried to find my missing login from before. First I checked the other region folders in the bucket, since I learned my lesson about regions, and I went through us-east-2 and us-east-1, opening 2 log files in each from right after I signed in. I also saw there was a us-west-2 folder, which shows the trail is multi-region. I also thought about time zones, because CloudTrail uses UTC time, and if I signed in at night my time it could've been saved under the next day's folder. So I converted my sign-in time to UTC. I signed in at 4:58 PM ET, which is 21:58 UTC, and that's still 12/13, so the next day's folder wasn't it and I ruled that out.

I still couldn't find it. The trail was clearly writing logs though, because the us-east-1 files had my console session starting at 21:58:58 UTC with stuff like GetAccountInformation and GetCostAndUsage, just no ConsoleLogin. So I wrote down every folder I checked and every theory I had in my journal and in my repo notes.

I'm still not 100% sure why that login didn't show up. Tomorrow I'm going to stop searching for one event and check the health of the whole trail instead, so I know if the problem is the trail or just me looking in the wrong spot.

![Region folders checked](screenshots/s7-03-region-folders-checked.png)
![Notes on where I looked](screenshots/s7-04-notes-where-i-looked.png)

12/16/26 

Today I checked the trail's health with the CLI instead of guessing from the console. CloudShell is still blocked on my new account due to it being “reviewed as a new account”, so I ran everything from the terminal on my mac. First I ran aws sts get-caller-identity to make sure I was signed in as steven-admin and not root.

Then I ran aws cloudtrail trails, which shows how the trail is set up. seclab-trail had IsMultiRegionTrail set to true, LogFileValidationEnabled set to true, and it showed the S3 bucket and the CloudWatch log group it sends to. I also added a sed command at the end that swaps my account ID for X's, so it wouldn't show up in my screenshot.

But that only tells me how the trail is set up, not if it's actually running. So next I ran aws cloudtrail get-trail-status, and islogging came back true. The latestdeliverytime was 4:06 PM, which was only a couple minutes before I checked, and there were no delivery errors.
So that told me the trail itself is healthy. It covers every region, and it's delivering files to the bucket. Which means the login I couldn't find on 12/13 is more likely a me problem, like looking in the wrong place or the wrong time window, and not the trail being broken. 

![describe-trails](screenshots/s7c-01-describe-trails.png)
![get-trail-status](screenshots/s7c-02-get-trail-status.png)

4:20 PM signed out of the AWS console (21:20 UTC)

4:22 PM signed back in the console (21:22 UTC)

After a break, I finally proved the trail works. This time I did the test more carefully. I wrote down the time I signed out and signed back in as steven-admin, converted it to UTC so I'd know exactly which date folder to look in, and then waited for the log files to deliver.
Instead of clicking through every file in the console I used the S3 URI method. However I messed up at first and copied the URI of one file instead of the whole folder, so aws s3 ls only gave me one line back. Once I fixed it to the folder, I could see all the files. Then I downloaded them to my Mac with aws s3 cp and used jq to search all of them at once for ConsoleLogin.

And there it was my ConsoleLogin for steven-admin at 21:22:56 UTC with Success and MFA used, which matched the 4:22 PM I wrote down. That's the proof that my own trail is saving sign-ins to my bucket, and I'm not just relying on event history.

Then I checked CloudWatch Logs too. I went to my log group, seclab-cloudtrail-logs, and filtered for ConsoleLoginby steven-admin, and the same login was there. One thing I noticed is that the timestamp on the outside said 21:25:25, but the eventTime inside said 21:22:56. The outside one is when the log got to CloudWatch and the inside one is when I actually signed in. This matters because my alarms are going to be built off this log group, so if the logs weren't getting here the alarms would never fire.

Looking back the missing login from 12/13 is still not fully explained. But I learned more from that than if it had worked the first time, like checking every region, thinking in UTC, and proving the logging is healthy before blaming it.

![ConsoleLogin in S3](screenshots/s8-01-consolelogin-in-s3.png)
![Login in CloudWatch Logs](screenshots/s8-02-login-in-cloudwatch.png)

12/17/26

Today I built my first alarm which is for failed console logins. Having CloudTrail record everything is good but nobody at a real company sits there reading logs all day, so you need alerts that tell you when something important happens. A bunch of failed logins in a row can mean someone is trying to guess a password known as brute force attack.

This is how my AWS works. CloudTrail sends logs to my CloudWatch log group, then a metric filter looks for a pattern in those logs, and every time it matches it adds 1 to a metric. Then an alarm watches that metric and if it hits the number I set, it sends a message to an SNS topic, which emails me.

So first I made the SNS topic, seclab-alerts, and subscribed my email to it. I had to go to my inbox and click confirm subscription because if you don't confirm it the emails never actually get sent to you. Then I went to my log group, seclab-cloudtrail-logs, and made a metric filter.

My filter basically means "find every ConsoleLogin where the sign-in failed." It only counts the failed ones, because if I looked for every ConsoleLogin, it would count my normal logins too.I put the metric in a namespace called SecLab and named it FailedConsoleLogins.
Then I made the alarm, seclab-failed-console-login, which goes off if there's 1 or more in 5 minutes and sends to my SNS topic. I also set missing data to count as good, since no data just means nobody failed a login. At first it showed insufficient data because it was brand new, but then it switched to OK.

![Metric filter](screenshots/s9-01-failed-login-metric-filter.png)
![Alarm created](screenshots/s9-02-failed-login-alarm-created.png)

After that I built the second alarm which is for anyone using the root account. Back in Phase 1 I made steven-admin so I'd basically never use root so if root ever gets used, that's either me doing something rare on purpose or someone who shouldn't be in my account. I used the same chain as the first alarm, just a different pattern.

This filter catches anything done by root, but it skips events that came from AWS itself, so I don't get alerts for stuff that isn't actually a person using root. If I kept getting emails that didn't matter, I'd probably start ignoring them and then I could miss the real one.

I put it in the SecLab namespace too and named the metric RootAccountUsage. Then I made the alarm, seclab-root-account-usage, which goes off on 1 or more in 5 minutes and sends to the same SNS topic.

![Root metric filter](screenshots/s10-01-root-usage-metric-filter.png)
![Root alarm created](screenshots/s10-02-root-usage-alarm-created.png)

12/18/26

Today I tested both of my alarms because an alarm you never tested is basically just a guess. The plan was to trigger each one on purpose and then use the alarm emails as proof that they actually work instead of just assuming they do because they say “ok” in CloudWatch.

For the failed login alarm, I signed out and tried to sign in as steven-admin with the wrong password on purpose. Then I signed back in normally with the right password and my MFA, went to CloudWatch, and just kept refreshing the alarm. The datapoint got logged at 19:42 UTC (2:42 PM my time) with a value of 2.0, so it counted both of my wrong password tries. Then at 2:47 PM it switched from “ok” to In alarm and I got the alarm email for seclab-failed-console-login. 

For the root alarm, I signed out of steven-admin and signed in as root with my MFA. I clicked "Account" in the top right just to do one small thing that doesn't change anything, and then I signed right back out. The datapoint came in at 19:48 UTC with a value of 1.0, and at 2:53 PM I got the ALARM email for seclab-root-account-usage. 

In real companies testing alerts like this is a normal thing, because sometimes alarms get set up wrong and nobody knows until a real attack happens and nothing goes off. It could be a typo in the filter, the wrong region, or an email subscription that never got confirmed. 

![Failed login ALARM email](screenshots/s11-01-failed-login-alarm-email.png)
![Root ALARM email](screenshots/s11-02-root-alarm-email.png)

After that I built a third alarm for IAM policy changes. If someone gets into an account, one of the first things they usually do is give themselves more permissions like attaching an admin policy to a user or making a new policy version that lets them do everything. So I realized I needed an alarm for policy change. 

First I went to the seclab-cloudtrail-logs log group and made a metric filter called seclab-iam-policy-changes-filter. The filter pattern for this one is way longer than the other two, because there are a lot of different ways to change a policy. If any of those policy changes happen it adds 1 to the metric. Then I made an alarm off of it called seclab-iam-policy-changes, with the same setup as the others: Sum, 5 min, >= 1, sending to my email.

Then I tested it in a safe way. I made a test policy called seclab-test-policy and I didn't attach it to anything. Then I deleted it right after. That made 2 events, a CreatePolicy and a DeletePolicy, and the datapoint at 20:07 UTC came in at 2.0, which matches. At 3:12 PM I got the ALARM email. One thing I thought was interesting is that IAM is a global service, so those events get logged as us-east-1. My alarm is in Ohio though, and it still caught them, because my multi-region trail sends everything into the same log group.

In real companies you wouldn't test an alarm by actually giving someone admin, you'd use a fake policy like this and clean it up right after. 

![IAM policy metric filter](screenshots/s12-01-iam-policy-metric-filter.png)
![IAM ALARM email](screenshots/s12-02-iam-alarm-email.png)


12/19/26 

Today I built my fourth alarm and this one is for changes to CloudTrail itself. I think this is one of the most important alarms in the whole lab because if an attacker gets into an account, one of the smartest things they can do is turn off CloudTrail so nothing they do after that gets recorded. Then they basically go invisible. 

First I went into CloudWatch, opened my seclab-cloudtrail-logs log group and made a new metric filter. The filter watches for 5 events: CreateTrail, UpdateTrail, DeleteTrail, StartLogging and StopLogging, so basically anything that creates a trail, changes it, turns it on or off, or deletes it. I named it seclab-cloudtrail-changes, put it in the SecLab namespace like my other alarms, called the metric CloudTrailChanges, and set the metric value to 1 so every time one of those events happens it adds 1.

After that I made the alarm off that metric. I set it to go off if CloudTrailChanges is >= 1 for 1 datapoint within 5 minutes, so even one trail change is enough to set it off. I hooked it up to my email alert like the others. 

![CloudTrail metric filter](screenshots/s13-01-cloudtrail-metric-filter.png)
![Insufficient data](screenshots/s13-02-cloudtrail-alarm-insufficient-data.png)

Next, I tested the CloudTrail alarm by doing the exact thing an attacker would do. I went to CloudTrail, clicked on seclab-trail, and hit stop logging at 4:33PM. Then I turned it right back on with start logging at 4:35PM. I didn't want to leave it off for long, because while it's off none of my other alarms can see anything either which is exactly why an attacker would do it.

Then I waited. At 4:38PM I got the ALARM email from AWS Notifications, about 5 minutes after I stopped logging. The email said the alarm went from INSUFFICIENT_DATA to ALARM because 1 out of the last 1 datapoints was >= the threshold of 1.0, and it showed the namespace SecLab and the metric CloudTrailChanges, so I know it was my filter that caught it and not something else.

After that I went to event history in CloudTrail to find the proof of what happened.

The time between StopLogging and StartLogging is how long my account wasn't being recorded, which was about 2 minutes. Even though it was me and only for 2 minutes, it shows why this alarm matters so much. Anything someone did in those 2 minutes wouldn't be in my logs at all. In a real attack the security team would want to know right away, so they can turn logging back on fast and look at what the attacker did before and after the gap. The event also tells you who did it and whether they used MFA, which is a big deal, because if it was a real user's account that got stolen, that's where you would start.

![StopLogging event](screenshots/s13-03-stoplogging-event.png)
![CloudTrail ALARM email](screenshots/s13-04-cloudtrail-alarm-email.png)

12/21/26 

Today I built my fifth alarm which is for security group changes. Security groups are basically firewalls for stuff in AWS, they decide what traffic is allowed to get in and out. If someone opens a security group up to the whole internet, like letting anyone try to connect with SSH on port 22, thats a really easy way for something to get attacked. Attackers also sometimes change security groups after they get in so they can keep a way back in so it’s important to alert anytime a security group changes.

First I went into CloudWatch, opened my seclab-cloudtrail-logs log group, and made a new metric filter called seclab-security-group-changes. The pattern looks for 6 events: AuthorizeSecurityGroupIngress, AuthorizeSecurityGroupEgress, RevokeSecurityGroupIngress, RevokeSecurityGroupEgress, CreateSecurityGroup and DeleteSecurityGroup. Basically if a security group gets made, deleted, or has a rule added or taken away, it counts. I put the metric in my SecLab namespace and called it SecurityGroupChanges with a metric value of 1 and I left the default value empty like my other alarms.

Then I made the alarm off that metric, also named seclab-security-group-changes. Its set to Sum over 5 minutes and goes off if the count is >= 1, and it sends to my seclab-alerts SNS topic like the other 4. Right after I made it, it showed Insufficient data, which is normal since nothing had changed yet.

To test it I went into EC2 and made a temporary security group called seclab-test-sg, added an inbound HTTPS rule from My IP, and then deleted the group. After a few minutes the alarm went from INSUFFICIENT_DATA -> ALARM and I got the email at 2:42PM. Thats 5 alarms built and tested now.

![Security group metric filter](screenshots/s14-01-security-group-metric-filter.png)
![Security group ALARM email](screenshots/s14-02-security-group-alarm-email.png)

Right after that I built my sixth alarm, for S3 bucket policy changes. A bucket policy is what decides who's allowed to get into a bucket, so if someone changes it they could make a bucket public without anyone noticing. Public buckets are one of the most common ways companies leak data like customer info just sitting out on the internet for anyone to download. 

The metric filter for this one is called seclab-s3-bucket-policy. Its a little different from my other ones because it has 2 parts. First it checks that the event came from S3 with $.eventSource = s3.amazonaws.com, and then it looks for any of these 9 events: PutBucketAcl, PutBucketPolicy, PutBucketCors, PutBucketLifecycle, PutBucketReplication, DeleteBucketPolicy, DeleteBucketCors, DeleteBucketLifecycle and DeleteBucketReplication. I put it in the SecLab namespace as S3BucketPolicyChanges with a metric value of 1.

Then I made the alarm seclab-s3-bucket-policy, same settings as the others, Sum over 5 minutes, >= 1, and sent it to seclab-alerts. Now my alarms page shows all 6. The 3 I tested on 12/18 are back to OK, the CloudTrail one and the new S3 one are on Insufficient data, and the security group one was still In alarm from the test I just did.

![S3 metric filter](screenshots/s15-01-s3-metric-filter.png)
![S3 alarm created](screenshots/s15-02-s3-alarm-created.png)

