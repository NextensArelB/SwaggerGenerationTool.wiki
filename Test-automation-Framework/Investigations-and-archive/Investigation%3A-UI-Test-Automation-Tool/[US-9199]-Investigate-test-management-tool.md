# Introduction

We as a team we maintain our test cases in excel, a test management tool can help to store information on a generic platform, showcase how testing is to be done, plan specific testing activities, and report the complete status of testing activities.

In order to determine the effectiveness of a tool, we as a team came up with the following points to measure our advantages over disadvantages:

**Pros**

-    Visibility on test coverage of features – manual and automated
-    Visibility on test status of features – manual and automated
-    Visibility on bugs found when testing features – manual and automated
- Registration of regression cases which can be reused for releases
- Proactive action can be taken on test case maintenance when feature is updated in a next sprint
- Reusable and repeatable tests of features – manual
- More consistent testing
- 1 single point of truth
- Means of communications between manual and automated tester on what needs to be automated and what is automated
- Reporting
- [ ]   This can help us as a team to determine what our improvements are and learn from our previous releases(e.g. less regression bugs) 
- [ ]   Stakeholders and higher management can use this report to understand our progress
- Predictive analysis to help avoid bugs for certain functionality, based on analysis done with historical execution results, defect tracking.

 
**Cons**

- Administrative additional work during preparation phase
- When used as means of communication steps, data and expected outcome needs to be described in a clear and conscious way
- In order to set it up properly, time needs to be spend on how to configure and how to register (structure, naming conventions, etc)
For who are we doing it?

# Tool(s) investigation:

Irrespective of the pros/cons we have started to analyze the **Azure Test Plan** to consider it as an option for our Test Management.

Documentation on Azure Test Plan can be found here : https://docs.microsoft.com/nl-nl/azure/devops/test/create-a-test-plan?view=azure-devops

**Pros** - Test Plan can offer the following:
- Easy test creation
- Organize tests with Projects, Test Suites, Features, and Test Cases.
- Creation of parameterized tests
- Import and Export of test cases in CSV
- Test Runs + assign users
- Tree-structured view with folders and subfolders for each module
- Reports for each test suite, test plan
- Automated test results associated with builds

**Cons** - Test Plan doesn't offer the following:

- Change tracking, versioning
- Adapting to different testing methodology
- Traceability Matrix, Requirement Coverage dashboard are not available
- Import and Export not available in other formats
- Associated Automation tab is non-editable
- Need additional extension _Test & Feedback_ for Exploratory testing, also this is available only for certain subscription plan. Details on the subscription plan can be found here : https://docs.microsoft.com/nl-nl/azure/devops/test/perform-exploratory-tests?view=azure-devops









