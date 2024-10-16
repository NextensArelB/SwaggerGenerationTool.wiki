##Objective 
Perform regression/smoke test after merge Feature with Delivery

##Who 
- Quality engineers (QA), Developers (DEV), User Experience (UX)
 
##Where
- Check out the [browser testing page](https://dev.azure.com/NextensNL/Test%20Automation/_wiki/wikis/Test-Automation.wiki/1295/Browser-testing) in Wiki.

##What
After completion of the testing on the DEV environment and 1 or more feature are ready to release to production, the code is merged to Delivery. After the merge a manual smoke/regression test is performed to check if no regression occurred after the merge.
Steps to follow:
- Perform manual smoke/regression test
- In case of failed: register a bug and assign to developer 
- When bugs are delivered to retest: perform retest and when successfully retested, close the bug

