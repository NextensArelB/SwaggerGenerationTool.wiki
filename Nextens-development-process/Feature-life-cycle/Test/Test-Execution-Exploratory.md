# Objective
In most cases separate from the Acceptance Criteria noted to a task, User Story or Feature, you as a tester should try and find issues that relate to the functionality but were not covered or thought of before. This is what we call exploratory testing.
Exploratory testing is not just randomly clicking around (monkey testing), but is beforehand thinking what scenario's could result in unexpected behaviour of the application. See below for a list of examples of exploratory testing.  

# Who
- Quality engineers (QA)

# Where
- Check out the [browser testing page](https://dev.azure.com/NextensNL/Test%20Automation/_wiki/wikis/Test-Automation.wiki/1295/Browser-testing) in Wiki.

# What/How
DevOps has a feature where you as tester can record actions via a browser extension and automatically connect the executed steps to a task. 

**Extension: Test & Feedback**
To install the extension follow [this link](https://marketplace.visualstudio.com/items?itemName=ms.vss-exploratorytesting-web&utm_source=vsts%20XT&utm_medium=referral&utm_campaign=vsts%20XT%20tip)

**Connect the extension to DevOps board**
1. Go to settings by clicking on the settings icon (see below)
1. Add the server URL of the project in DevOps 
1. Select the team you are going to do work for
_*you can always switch teams or projects if needed_

![image.png](/.attachments/image-d98a578b-14ee-4bd1-b295-1609646a5ccd.png)

**Start tests**
1. Press the Play button
1. Now you can use the loop icon to add your actions to a DevOps Task

![image.png](/.attachments/image-ace96a7d-6786-47a1-969a-b86576ac3634.png)

**Log/Store your work**
When done you can store the steps taken to a task. 
You can create either a task, a bug or even a test case
The created task will automatically be added as a child of the workitem to which you chose to commit the exploratory testing 

![image.png](/.attachments/image-9c90ec8f-e804-4294-878d-0ffa595d5ec8.png)

**Other functionality**
There are other options such as recoding a video or adding notes. Explore!


## Recording actions
The tool can also be used to record user/browser actions. The recording is saved as a .webm file. The recording can be downloaded and added as an attachment to the bug/task. Playing the recording you will need to install VLC player. (*you can request for an install of VLC via the [RBI Software Portal](https://rbiqhsasip001.b2b.regn.net/altiris/softwareportal/portal))

![image.png](/.attachments/image-d5c190f3-e43b-4c7d-a068-5e1d38b5f68e.png)