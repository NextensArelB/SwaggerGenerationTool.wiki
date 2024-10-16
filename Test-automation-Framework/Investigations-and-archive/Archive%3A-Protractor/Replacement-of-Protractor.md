**Introduction**

Like described in this article: [https://github.com/angular/protractor/issues/5502](Angular will drop support of Protractor) you can read that we need an replacement for Protractor as a tool for e2e testing. 

**Candidates**

Looking at the current market for e2e testing tools you see there are 3 parties that are interesting for us to investigate if it meets the companies requirements: 

1. Karate UI
2. Selenium

**Investigation (POC)**

We can execute an POC to see what product suites best, following these steps: 

1. Ask the buisiness to come up with 3 business critical scenario's and see if we can build them in the tool. 
2. Let the team members build the test scenario's and focus on: 
- speed of development of the tests
- easiness of use of the tool 
- debugging capabilities of the tool
- reporting results
- rubustness
- integration of the tool in our CICD pipeline
