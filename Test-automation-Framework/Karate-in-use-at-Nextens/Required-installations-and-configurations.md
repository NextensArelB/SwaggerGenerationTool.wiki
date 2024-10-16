[[_TOC_]]

#Introduction
This section describes how to connect to the repository to be able to create and maintain your tests and store them in the repository. Currently in Nextens we use two kinds of repositories: Git or TFS. 

#TFS configuration
When your team is using TFS as repository/source control you can use the following instuctions to make an connection so you can create and maintain the (Karate) files. 

##Connecting to DevOps
In order to connect to DevOps to retrieve the scripts we use Visual Studio.
The connection is the same for every developer, meaning that if you are not able to connect to the Nextens DevOps, most developers can help you setting it up.

In Visual Studio go to Team explorer
![image.png](/.attachments/image-f33ae7c5-d36c-4568-ba41-099060b27183.png)
Inside the team Explorer, click on the green connector-icon
![image.png](/.attachments/image-37b301d9-abd6-4964-a861-04078106c5b6.png)
In the new modal the DevOps server should be visible
Collapse the 'dev.azure.com' to reveal 'Nextens-LNRS' and select it. 
Click on the Connect button at the bottom of the modal.

![imag.png](/.attachments/image-5d29df2c-7634-4451-8e0c-c2e72ba7cb4d.png)

#Karate UI storage
The karate UI tests for fiscal applications are stored in Cumulus/UiTests
The karate UI tests for portal applications are stored in TBD

#Karate API storage
The karate API tests for fiscal applications are stored in TBD
The karate API tests for portal applications are stored in GIT, not TFS
The karate API tests for Intelligence are stored in Cumulus/ApiTests/intelligenceApi/Karate

#Java JDK
Karate requires Java 8 or higher, you can get the Azul JDK at: [Azul JDK](https://www.azul.com/downloads/?package=jdk#download-openjdk)
Do note that the most recent version of Java might not be supported yet.

#IDE
You an use any text editor or Visual Studio but it is recommended to use Vsual Studio Code as IDE. When configured with the Karate plugins you can efficiently develop and maintain your Karate files. 

#Visual Studio Code Extensions
Required Visual Studio Code extensions are:
-Karate Runner ![image.png](/.attachments/image-26155036-3efb-4204-8d1a-4f41fdef4588.png)
-Cucumber/Gherkin![image.png](/.attachments/image-fc2c6860-6795-4cdb-a340-17c71f575e0e.png)



