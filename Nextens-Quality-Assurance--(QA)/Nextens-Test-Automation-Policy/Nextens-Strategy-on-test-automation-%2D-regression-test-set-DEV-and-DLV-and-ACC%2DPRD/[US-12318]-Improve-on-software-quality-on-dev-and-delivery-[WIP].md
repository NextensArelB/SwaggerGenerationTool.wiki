[[_TOC_]]

## Introduction 
This US has all to do with the test scope and overall software quality. 

##Background 
Currently we have the siuation where we have multiple dev env's where the sub parts of the Nextens product is build and maintained and we have one Delivery env where all sub products of the product come together by merging the code. On the dev env the team is responsible for maintaining this env and design, build and test their product on. To be able to test on some env's you need other API's and portals to make this product work. A team has also an Azure deployment env and database to be able to make all the functionality working. 

All dev env's are configured with the components needed to build and test the sub part of the product but they don't have the same setup as on production; they are incomplete. This has also to do with costs for using Azure resouces. 

##The problems 
For some of the sub-parts of the product that are reasonably isolated this construction works well. However for more complex sub-parts this raises issue's when they merge and test on Delivery. These issues can have various causes: 

- There could be code conflicts that results in merge conflicts that could lead to defects in functionality or defective screens or configuration 
- Not forseen dependencies between sub parts of the product (API's, config (ALM), database, Azure config etc.)
- Test coverage problems because the focus is on the sub-part. 
- Not being able to test everything on the dev env
- For a part of the complete Nextens product we miss integration/regressions tests 

##The questions 
- What should be the test scope on the (incomplete) dev env? 
- What should be the merge strategy for the teams when they merge to Delivery?
- What should be the test strategy for the teams when they test on Delivery? 

##Team responsebility 
- The team should have a good feeling on all dependencies and make sure they have tests for them
- The team should come up with a merge strategy to have a feeling on the overall quality 
- The team should run unit tests, integration tests and regression tests and fix issue's if there are any 

##The current status on testing on delivery environtment before a release 
We (Test automation team) need to get insight on what tests are currently running on Delivery and get control of that. 

##The goal 
The ultimate goal is that the Test automation team has good insight on what tests are executed (in the pipleline) and make sure the results of the tests are examined when a team has merged to Delivery (to prepare for release) by memebers of the team. The results should be compared with previous results to see if there are regressions. Failures of tests should results in fixing the code or somtimes assessing the test. 

##Proposed actions 
We have diffent layers of testing used within Nextens: 
- C# unittest 
- API tests 
- Integration tests 
- End to end tests 
- UI tests

For each level of tests we will define what tests needs to be executed to prove the quality of the complete Nextens product on Delivery environment. 

###C# Unittests on Delivery environment 
The C# unittest are closely related to the C# code it hits during testing. Because of this when you change code that is covered by Unittest it will automatically be tested by triggering the build in the pipeline.

###API, Integration, E2E tests 
For our main current fiscal platform: Base 3 we have made a overview about: 
- What pipelines contains what API tests
- Where to find these pipelines
- Where to find the regression tests 
- Where the pipelines reside that run all tests 

All this can be found in this [Assets and pipelines for Base 3 testing.xlsx](/.attachments/Assets%20and%20pipelines%20for%20testing-0ae8f076-50dd-406e-b085-3377f401b174.xlsx).  

##The current status on testing on dev environments 
The team is responsible for there own test scripts that should be sufficient for testing the code they are responsible for. If the team likes to test other part(s) of the product outside there domain then can decide to merge the test scripts to there own envirionment to be able to execute it there. This can also be performed on the Delivery env because all teams merge there code (including test code and scripts) to that envirionment. 
