[[_TOC_]]

##Introduction
As part of their role, QA  is responsible for ensuring the quality and correctness of software applications. Reviewing unit tests is one way to validate the functionality and behavior of individual components or units of code.

##Why do we want to do a review? 
- QA testers are responsible for the quality and correctness of software applications
- Unit tests are at the bottom of the test pyramid: should cover a great deal of the correctness of code. 
- Validate coverage of all relevant cases
- Validate edge cases (together with the developer)
- Get an idea of the test coverage (explained later)

It is important to understand what is being tested by the title and the simple implementation of the test. Understanding these tests will give you more trust on what to test when exploratory testing in the feature branch, it also determines what needs to be automated in the other test types.

##Together with the developer
It might be the case that a review is too technical for you. In that case you can ask the developer to do the review process together where you can ask questions. You can ask questions about the following topics: 
- Let the developer explain what he has done 
- The tested code of a Unit test should belong to the right Task and PBI 
- The naming of Unit test file and functions (explained later)
- The functions in Unit test functions should be small (lines of code)
- See if you can spot the negative situations test 
- If you look at the code and think something has been forgotten or might be wrong….
And most important: <U>Ask questions!</U>


##The review process wise
The review process of a QA is part of the DOD. Once a developer has completed the development process (the creation of code and unit test scripts) the review process could be done in 2 ways:
1. Review meeting with QA and Dev  
1. Review on a changeset or Pull request 

This can change over time, the team can start with option (1) and when everyone feels more confident continues with option (2), however it could also be that the developer as well as the QA prefer the option (1) as it is a learning conversation for the both of them.

##What 
When you look at the code basically everything that pops up in your mind is eligible to remark as a review comment. 
Use as a reference your own test preparation and compare it with the coverage of the unit tests:

- Are all relevant scenarios and edge cases covered
- Are the unit tests complete and consistent, see link for more info on scope of [unit test](https://dev.azure.com/NextensNL/Test%20Automation/_wiki/wikis/Test-Automation.wiki/1030/Unit-test)
- Is the code correctly formatted (see below)
- Does the Unit test belongs to the right Changeset or Pull 
- Check to see if an 'unit' has testable components, if so verify they are included 
- If required: contains configuration and if that is the case for all environments
- And anything else that could be related to the changeset to review (don't be afraid to ask questions)

The review can also identify potential issues such as inadequate error handling, insufficient test data, or test cases that do not align with the expected behavior of the system. 

##Two ways to handle the review process of Unit tests
With option 1 you are not really part of the review process of the Changeset or Pull request, but having a task on the board where you can plan the review. This way you can focus more on the feature instead of the code. 
With option 2 you are included in the changeset or pull request as a reviewer and this way of working  will be more of a code focus. Also using this option as a team you can involve the developer to do this together. 

##How - Option 1 - Review meeting with QA and Dev to go through the unit test

- Create a review task on the board
- Schedule joint session between Dev and QA 
  - Check together the code coverage, if the coverage is too low, discuss what is the reasoning behind it. Example how it looks like in:
    - [Nextens NL](https://dev.azure.com/NextensNL/Nextens/_build/results?buildId=40643&view=codecoverage-tab)
    - [Nextens LNRS](https://dev.azure.com/Nextens-LNRS/Cumulus/_build/results?buildId=851659&view=codecoverage-tab) 
  - If there is no code coverage indication available, ask your dev lead to configure this
  - Manually go through the unit test and compare it with your own test prep
  - Preferably the unit tests have logical naming, in this way it is already clear by the name what will be covered in the unit test
- Schedule Dev rework, when relevant unit tests are missing

##How - Option 2 - Review on a changeset or Pull request to make sure code has right coverage and correctness to include it in the main or master branch. 

Both methods can use the actions as mentioned in the [what section](#what) what section to see where to look for. 

##When  
- Review on a changeset or Pull request to make sure code has right coverage and correctness to include it in the main or master branch

##Code review best practices
- Create a code review checklist: Provide code reviewers with systematic guidelines to verify that the code meets quality standards
- Define the quality gate: Clearly identify criteria for the approval of code changes
- Set a collaborative tone: Focus on the code, not the coder, to achieve code review goals
- Focus on developing code review skills

##What is a pull request or changeset and where to find it
There are two repository variations Git and TFS. In Git you have pull requests and in TFS you have changeset's. 

A pull request or a changeset could be considered as a bundle of changed files. Officially a Pull request (**PR**) is a request to merge the changed (branch, files) in the Main branch. Normally you perform a review on a Changeset of Pull request when a developer of tester has finished a piece of work.

When you do a review of these files you check the code of a test on the points described in the previous chapter. 

##Code review checklist
- See if you can identify situations that are not covered in the Unit test. 
- A unit test function should be checking a small portion of the code so the test function should be small. 
- See if the naming structure of the functions in a unit test is correct (What_Situation_Expected)
- See if the function structure is correct (Arrange, Act, Assert)
- Ensuring Proper Documentation (comments in the code if complicated)
- Finding scope for improvement (yes by you ;-)): Look for any scope of improvement in the existing code. 
- If you feeling is telling you something might be wrong, ask and discuss with the developer

###The review process
When the developer  has completed their (scripting) work a review should be performed by one or more co-workers in the team. We like to encourage the teams to make it a shared responsibility, meaning QA is part of the review process if this is a testing related script or Unittest. The review then takes place by the developer and QA and if this is a technical change they can do it together. This will enhance the feeling for the QA about what has been covered in the Unittest and get a sense of the quality of the software involved. 

###Can the QA review the C# unittests? 
In general it is good practice to involve QA in changes to Unittests as well, so they have understanding what have been tested and to verify the coverage of the test. In the end they are responsible of the quality of the software. If a C# unittest is too technical like stated before you can do the review process together with the developer. Ask many questions so you will get a understanding about the code. 

###How to perform TFS changeset review 
With TFS you can put the task on the board to review and assign the task to the person that can do the review. The attached changeset to the task on the board should lead to the change file(s) (as described below). 

###How to perform Git pull request review 
With Git you can add people to the review process and if they are "Required reviewers" the code cannot be merged to the main branch if not all the required reviewers have approved. When a pull request is created it is recommended to add all the co-workers that can add to the quality of the code and add testers when you think there is testing work involved or test scripts are part of the code that have been changed. 

###C# unittest functions naming structure
The names of the Unit test functions in C# have a specific format you can check for: 
```
[Fact]
public void Add_EmptyString_ReturnsZero()
{
    // Arrange
    var stringCalculator = new StringCalculator();

    // Act
    var actual = stringCalculator.Add("");

    // Assert
    Assert.Equal(0, actual);
}
```
In this sample: "Add_EmptyString_ReturnsZero" is the function name and should follow the following structure: 
- The name of the method being tested (in this sample: Add).
- The scenario under which it's being tested (this this case: with empty string).
- The expected behaviour when the scenario is invoked (Should return Zero).

###C# Unit test structure: arrangement
The structure of a test function should have a: 
- Arrange
In this section all the setup should be done like assigning value's to variables. 
- Act
This is the section where the test is executed 
- Assert
In this section you verify the result 

section. 

```
[Fact]
public void Add_EmptyString_ReturnsZero()
{
    // Arrange
    var stringCalculator = new StringCalculator();

    // Act
    var actual = stringCalculator.Add("");

    // Assert
    Assert.Equal(0, actual);
}
```

##Definition of Done
Add in the team template of the Definition of Done a new line with "review unit test by QA" so that review process could be part as one of the items that should be performed. 

##Code Coverage
Check (together) the code coverage, example how it looks like in:
    - [Nextens NL](https://dev.azure.com/NextensNL/Nextens/_build/results?buildId=40643&view=codecoverage-tab)
    - [Nextens LNRS](https://dev.azure.com/Nextens-LNRS/Cumulus/_build/results?buildId=851659&view=codecoverage-tab) 
If the coverage is too low, discuss what is the reasoning behind it. You could also look at trends: if the code coverage is decreasing probably more Unit tests need to be made. At this moment trends are not created automatically so you will have to keep a record yourself. 
If there is no code coverage indication available, ask your dev lead to configure this (Not al pipelines are suitable for code coverage reporting)
