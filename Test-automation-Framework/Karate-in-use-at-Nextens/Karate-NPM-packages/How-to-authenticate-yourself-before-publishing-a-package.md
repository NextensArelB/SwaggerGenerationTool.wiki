**How do I authenticate myself in Azure devops in order to publish a package?**

In most cases, when you want to publish an npm package to our feed, you need to take several steps in order to do so. There are one liner scripts that can do this, but they don't always work and in order to avoid confusion. It's best do it manually and once you've done it, there's no need to redo it. Let's get started!

**Personal access tokens**

In the first step, we need to authenticate ourselves to our internal azure devops system. In order to do this, we need to use a user level .npmrc file and a personal access token. If both of these concepts sound foreign to you, don't worry this is all quite simple. 

1. Go to the following link: https://dev.azure.com/Nextens-LNRS/_usersSettings/tokens
If the link doesn't work, go to artifacts in azure devops, then on your user icon. Select personal access token. See below:

![Screenshot 2023-04-25 094758.png](/.attachments/Screenshot%202023-04-25%20094758-e1244cd5-ae6d-41e7-880e-8ff8cf91547d.png)

2. On the personal access token page, select New Token and under packaging select Read & Write. The name isn't important as long as it's relevant and informative. See below:

![Packaging.png](/.attachments/Packaging-00f8edf8-e0a8-4612-b53d-3c4c6377718a.png)

3. After clicking create, make sure to copy the token shown to you as it won't be visible anymore. 

4. Open your file explorer and go to your root drive for example C:\\ then go to Users and select your user. Check if in that folder you have a file called .npmrc (See below)

![npmrc.png](/.attachments/npmrc-a8abeae4-4b2c-4a8a-ba41-4a94828b0fa5.png)

5. If the file exists, open it and add the following. (If it doesn't create a notepad file and call it .npmrc)

; begin auth token
//pkgs.dev.azure.com/NextensNL/Nextens/_packaging/KarateNPM/npm/registry/:username=NextensNL
//pkgs.dev.azure.com/NextensNL/Nextens/_packaging/KarateNPM/npm/registry/:_password=[BASE64_ENCODED_PERSONAL_ACCESS_TOKEN]
//pkgs.dev.azure.com/NextensNL/Nextens/_packaging/KarateNPM/npm/registry/:email=npm requires email to be set but doesn't use the value
//pkgs.dev.azure.com/NextensNL/Nextens/_packaging/KarateNPM/npm/:username=NextensNL
//pkgs.dev.azure.com/NextensNL/Nextens/_packaging/KarateNPM/npm/:_password=[BASE64_ENCODED_PERSONAL_ACCESS_TOKEN]
//pkgs.dev.azure.com/NextensNL/Nextens/_packaging/KarateNPM/npm/:email=npm requires email to be set but doesn't use the value
; end auth token


6. Open a command shell and enter the following: 

node -e "require('readline') .createInterface({input:process.stdin,output:process.stdout,historySize:0}) .question('PAT> ',p => { b64=Buffer.from(p.trim()).toString('base64');console.log(b64);process.exit(); })"YOUR TOKEN HERE

![authentication.png](/.attachments/authentication-91600939-883c-47d3-b114-fb710c239af4.png)

7. In the area where I wrote YOURTOKENHERE paste your token in it's place and press enter,. You will get a token in return. Copy that token

8. In your .npmrc file, paste your **NEW** token where it says [BASE64_ENCODED_PERSONAL_ACCESS_TOKEN] in both locations

9. Save the file and then you can move onto the next tutorial about publishing your own package.