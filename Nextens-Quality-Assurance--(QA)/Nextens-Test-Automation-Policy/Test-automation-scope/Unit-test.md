##Objective 
To validate that each unit (function) of the software performs as designed and could be integrated into the repository. Individual Unit tests should be small and should cover as much as possible of the codebase. This can give enough confidence that the individual functions or units are correct. 
For each new piece of code added or modified the respective Unit test should be added or modified. When the code change is reviewed the reviewer should check that the Unit tests has been changed accordingly and build according to the standards. 

##Why Unit test
- Discovers bugs at a very early stage
- Can be used to see if the requirements are met
- Avoids (minor) bugs found in a later stage
- Is the basis for a smoother and more efficient development life cycle
- Reduces costs as the more early a bug is found the more cheaper it is
- Is a pre-requisite for a DevOps way of working
- Is repeatable and predictable

##Scope
- White box test
- Test on task/unit/class.function/component level
- Test of all paths (if/else) [PathIfElse]
- Test of all condition (and/or) [ConditionAnd // ConditionOr]
- Test of calculations [Calculation]
- Test of boundary's [DataValidationBoundary]
- Test of data validation [DataValidationLength // DataValidationType]
- Test of error/warning/information handling [ReturnsErrorMessage // ReturnsWarningMessage // ReturnsInformationMessage]  
- Test of input/output [InputOutput]

##Who
- Developer, code review by developer
- Functional review by QA based on own prepared functional tests

##When
- During all code changes. 

##Tools
- MS test
- Jest (Storybook/Angular)

##How
- See the page https://dev.azure.com/NextensNL/Test%20Automation/_wiki/wikis/Test-Automation.wiki/1040/MS-Test for detailed information how to write Unitests in a correct fashion and style. 

##Measurements
- Code coverage using the release pipeline  
- Use the code review tools of devops in the same way you use it for other code being able to comment on code
- Review by developer: check on: coverage, effectiveness, correct style, if not okay, review NOK and task back into ToDo state of the scrum board
- Review by QA: jointly discuss coverage and update DoD accordingly and see if you can match the requirements





