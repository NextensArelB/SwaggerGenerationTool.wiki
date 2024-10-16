[[_TOC_]]

##Introduction
On this page we will set out the our preferred way of putting together your Karate API tests here at Nextens. This way we like to make it uniform between the teams so it is maintainable and structured. At this moment we use Karate for testing  API, UI and End to end testing. 
You also might have a look at the [generic best practices page](https://dev.azure.com/NextensNL/Test%20Automation/_wiki/wikis/Test-Automation.wiki/887/Best-practices-and-guidelines-WIP-) before start writing you test cases. 

The syntax for writing your tests can be done in Cucumber that is language-neuteral. In practice this means non-developers can also write tests. 

##General documentation for Karate
The Github documentation page contains good information to get started with Karate and get some basic understanding of the syntax:
https://github.com/intuit/karate 

##File structure for Karate test suite.
In general Karate uses the structure commonly used in Java development projects where the feature files (the actual test input files) are located in a folder call 'src' or in a folder below the 'src' with a name of the logical tested component. The  result files and temp test data is put in a folder called 'target'. When the test project is not too large we recommend to keep the (input) files together in the 'src' folder.  However if the tests can be divided in sub-parts you can create sub-folders below the src folder to group the feature files logically together. 

##File types in the 'src' folder
In general we have the following file types in the src folder: 
- .feature file - The file containing the test definition
- .json file - Contains data used for testing, for example the parameters used for calling the API. 
- .js - Java script can be used for supporting functions like creating test report 
- .ps1 - Powershell scripts can hook all the functions together: call karate tests and call javascript. 
- .md - Markdown file containing formatted documentation for example how to run the test. 

##Saving sensitive data (passwords etc.)
Most of the tests will use a username and passwords and some might even contain api keys or other secrets. The way to handle this is as following
- Save these items in a local json file.
![image.png](/.attachments/image-1fa8ed60-2abd-4220-8901-b5df1c07dac7.png)

- Make sure this filename is part of the .gitignore file so it doesn't get commited
![image.png](/.attachments/image-5e06a810-efe6-4a19-8e68-5b4b01e9d5b2.png)

- Create a template of this local json file with all the sensitive data masked
![image.png](/.attachments/image-a3d5ef7d-a17a-4d5e-89f1-8e76cec6d68d.png)

- Refer to this file in karate.config in an if statement making sure that if you run this from you laptop it will use this file, else (in the pipelines) it will take this from a library in azure.
![image.png](/.attachments/image-49bfc9b6-9ac1-41d5-a88e-4bbfd53681ca.png)
(Karate will first try to take the username, password and sharedSecret from the library and later if runEnv = local overwrite it)
![image.png](/.attachments/image-07e38619-e335-4bda-8ba7-b19b2ea4cf3d.png)
(This function makes sure to get the values from library)
- Create this library in azure (Pipelines -> Library)
![image.png](/.attachments/image-3df214c1-e1f6-46ef-a5d2-83237932a378.png)

- Make sure this library is used in the pipeline
![image.png](/.attachments/image-63affe45-02b1-4d80-8447-58fc58543de7.png)

![image.png](/.attachments/image-e3f607a1-fc59-4ca6-b47d-0f6da70dc206.png)

##Best practice bullets
- Try to separate each logical group of steps in a separate feature file. For example if you have CRUD tests put the create, read, update and delete in separate feature files with the name of the function. 
- Also if you have helpers functions or functions that can be reused put them in a separate feature file and reuse as much code as possible. 
- **This one is important: let someone (dev or QA or both) do a review of your scripts**. If you cannot find anyone contact your TA representative to make sure a review is performed. 
- Try to keep configuration separate for the test functionality itself. For example you can create test data files in json and use the Examples construction to include this file in your feature file: 

![image.png](/.attachments/image-eccb24e0-90b4-4def-a428-a23337146719.png)

This way your test will read the definitions in the json file and perform an action using the variables defined in this file. 

##Tips and Tricks to enhance the code 
###Handle default and actual input arguments 
Sometimes it can be handy to combine arguments read from a Json file and combine them with input arguments. If this is the case you can use a small litle piece of Javascript helper that will merge the two: 

The Javascript merge function looks like this: 
![image.png](/.attachments/image-5e580315-a95b-4244-b062-ff6ad601d7a3.png)
And then you combine the two like this: 
![image.png](/.attachments/image-b939e6c5-fb0e-4509-a2ca-fe601252439c.png)
That saves you from writing log lists like this: 
![image.png](/.attachments/image-0567abb6-dd64-4808-bbf3-17745c84a7b0.png)

###UI Karate scripts: Fix timing related issue's 
When you are creating UI Karate scripts for testing UI pages uses Ajax that triggers SaveAndLoad you might experience timeing related issue's. You could attempt to fix them by using waitUntil docReadyComplete (doesn not do a whole lot with Ajax calls) or input being entered slowly but there is a better solution: After entering the data wait for the saveAndLoad to complete by checking jQuery.active == 0 so: jsExpressions.jQueryActiveComplete:
 
![image.png](/.attachments/image-48a7e23a-af95-4fe8-8aeb-81d03759c9a1.png)