# session 7 search log: missing ConsoleLogin

**Date:** 12/13/26
**Sign-in:** steven-admin, console, with MFA
**Sign-in time:** 4:58:51 PM ET / 21:58:51 UTC 
**Trail:** seclab-trail (multi-region, Logging)

| Folder checked | Files opened | ConsoleLogin? |
|---|---|---|
| us-east-2/2026/12/13 | 2 (17:03, 17:20) | No |
| us-east-1/2026/12/13 | 2 (17:03:54, 17:04:23) | No |

## What I found
- Region folders under CloudTrail/: us-east-1, us-east-2, us-west-2, so the trail is multi-region.
- The trail is writing logs. The us-east-1 files have my console session starting at 21:58:58 UTC all from steven-admin with MFA.
- The two us-east-1 files I opened were the first ones delivered after my sign-in. The one before them is from 16:37, way before I signed in.
  
## Theories
1. Wrong region folder: checked us-east-2 and us-east-1, not found in either
2. UTC date vs local date: ruled out, 21:58 UTC is still 12/13

