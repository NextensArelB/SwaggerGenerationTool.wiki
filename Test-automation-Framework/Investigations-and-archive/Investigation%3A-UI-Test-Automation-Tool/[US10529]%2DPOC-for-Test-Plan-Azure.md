As part of exploring test management tool, I have covered trivial steps to start using Test Plan as a tool to manage test cases as per our need.

## Create Test Plans and Suites:

For each development cycle and release of your product, you create a test plan and import the existing test cases into that plan. You can also, if you wish, divide the test cases into separate test suites within the plan to enable easier management and monitoring of these separate sets of test cases

After you create your test plan, you assign test configurations and assign testers to cover the required test matrix. These testers run the tests and gauge the quality of the product. Testers continue testing until the product meets exit criteria. For the next development cycle and release, you can create a new test plan and reuse the same test cases. You repeat this development-test-release cycle by importing the same test cases into each new test plan

![image.png](/.attachments/image-9b40b43c-2a98-4478-9273-8a09fda1ca37.png)



![image.png](/.attachments/image-7fdb76e2-517f-4c23-a83b-0d8a62c1e477.png)




## Create Test Cases:

You can choose to add a test case to the header of the test plan or create sub folders and put test cases into the folder under the define tab

![image.png](/.attachments/image-5e552cbb-1ac9-421a-b2e7-01a6e26de676.png)

### Grid view to create test cases:
You can enable grid view to create test cases


![image.png](/.attachments/image-1ce41fb9-f1f4-4b8c-9168-49c508b74174.png)


## create shared steps:

While you're editing a test case, select a sequence of steps that you want to share. The steps you selected are replaced with a link to the new shared steps work item
When you run a test, you can either mark the whole shared sequence as passed or failed, or mark each step separately.
![image.png](/.attachments/image-1c6f3097-c18b-44e5-8a00-4f47e3571028.png)

## Run Test cases:
Test cases can be run using the test runner, which has options to create bug reports and link the failed test case to a user story.

![image.png](/.attachments/image-68b211a1-5321-460c-920c-8a25f59d4eac.png)

![image.png](/.attachments/image-0de903b2-632b-4959-b15d-d2833e75e5eb.png)


![image.png](/.attachments/image-e3c8fe2d-5683-4a9b-8e72-8117791dd80c.png)

## Screen capture
Capture annotated screenshots from your app:

Open Test Runner and choose the Capture screenshot icon. Ensure that the app from which you want to capture data is selected.

![image.png](/.attachments/image-1a3d13cc-b0b5-4939-bc38-e767f596e142.png)

Image action log
Capture your interactions with the web or desktop app as an image action log that provides context.

![image.png](/.attachments/image-744b9640-cab9-42ba-98b4-8aa09da7a363.png)

## Test tracking

Quickly configure lightweight charts to track your manual test results using the chart types of your choice and pin the charts to your dashboard to easily analyze these results.

![image.png](/.attachments/image-1d87f70b-525a-4c5d-b5f0-0c26a314e8e4.png)

## Progress Report

To track the progress of more than one test plan or test suite, use the Progress Report
- How many tests are done?
- What is the current status how many tests have passed, failed or are blocked?
- Are the tests likely to complete in time?
- What is the rate of execution on a daily basis?
- Get a breakdown by test plan and suite to understand where execution is going slow or where many failed or where tests are blocked.
- View the progress each suite has made within a test plan and identify the areas that need attention

![image.png](/.attachments/image-6cef7259-5780-4ebb-adb6-85ab97902a8b.png)

Automated Tests can be linked and run against a build, progress report of the tests can be tracked exclusive to the automation test suite. More information on this could be found here

https://docs.microsoft.com/en-us/azure/devops/test/run-automated-tests-from-test-hub?view=azure-devops

There is a detailed documentation on this which can be used to customise Test Plans to your need. Also a lot more options to explore:
https://docs.microsoft.com/en-us/azure/devops/test/?view=azure-devops