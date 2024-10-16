# Objective
The Quality Test Analyst (QTA) is responsible for detailing the business requirements as described in the epic/feature into user stories in such a way that the tech team is able to deliver the user story. 

## Who
- Quality Test Analyst in close collaboration with:
  - Product managers: owner of the customer problems and solutions
  - Business analyst: analysis of the customer problem and solution
  - Development teams: realization of the solution

## **How**
**Review and analyse**
- Create a refinement user story 
  - Naming convention: [feature name] Refinement
  - When feature is big and complicated, it is adviced to split up the analysis work, see [proposal for team fiscal](https://reedelsevier.sharepoint.com/:p:/r/sites/RBINLDSG/Projects/nextens/Shared%20Documents/12.%20Test%20%26%20Requirements/Requirements%20assessments%20and%20proposals/Requirements_area%20fiscal.pptx?d=w940579b471b94fec844c24ab1e63140a&csf=1&web=1&e=0zMjY2)
- Create refinement tasks 
  - Amongst others: functional analysis - technical analysis - test analysis - Definition of Ready 
  - Definition of Ready defines the ready state and consists of all the criteria to meet before it can be picked up by the team for realization, see [this page](https://dev.azure.com/NextensNL/Test%20Automation/_wiki/wikis/Test-Automation.wiki/1287/Definition-of-Ready) for more information and proposed criteria
- Review business requirements, flow diagrams, etc (everything delivered by PM and BA during handover)
- Review other documentation, such as information of the tax authorities, taxanomy, additional information available on the internet
- Review already existing comparable functionalities 
- Review UX design
- In case of unclearity align with the owner of the documents to get more information

**Create and validate (non) functional requirements**
- Depending on the scope, describe the level of detail required, this can be in the user story, on a wiki or when it is too much information it can be in a separate document (word or excel). Per type of criteria you can click on the link to determine what kind of information needs to be described.
  - General requirements:
    - [Validations](https://reedelsevier.sharepoint.com/:x:/s/RBINLDSG/Projects/nextens/EU1arkZcPYZCrwBB8x0vfkwBFmNa2zMAyPplTrR9-INKJg)
    - Authorizations
  - Requirements for UI:
    - Create UI design (in teams where no UX is involved)
    - Description of  input field definitions (length, mandatory, type of field, etc): [Input fields](https://reedelsevier.sharepoint.com/:x:/s/RBINLDSG/Projects/nextens/ESj8zQCjcd1Js6wS8pbLYz0BrETNn1vAbHXnWS2TBwPdaA)
    - Description of  output behavior (could be an action or display of fields (length, mandatory, type of field, etc):  [Output fields](https://reedelsevier.sharepoint.com/:x:/s/RBINLDSG/Projects/nextens/EVQvX6EbcDNEqUPj-x-QV8EBwUFWSZ6YonBlJ81gmzM7XQ)
    - Detailed Description of User (UI) flow, including alternative flows 
  - [Requirements for API](https://reedelsevier.sharepoint.com/:x:/s/RBINLDSG/Projects/nextens/EaTYGeERRmVCkdNJhSYrZ_cBbzn3RMj9vWQJ0pRaQmKP0w):
    - Detailed description of API handling and flows, including alternative flows
    - Mapping frontend and backend
    - Detailed descriptions of endpoints, including conditions when which endpoint, this is in collaboration with DevLead  
  - [Requirements for calculation](https://reedelsevier.sharepoint.com/:x:/s/RBINLDSG/Projects/nextens/EefXku3nyXJIg8JJkdFMTScBflf7qVCVtt2ttMrTVuDmIg):
    - Detailed description of the calculations and their conditions
    - Example calculation
  - Requirements for reporting:
    - Detailed description of the mapping, calculations and their conditions
    - Create Print designs (in word/excel)
  - [Requirements for XBRL](https://reedelsevier.sharepoint.com/:x:/s/RBINLDSG/Projects/nextens/EbOOYz3q3DZEpybCjxfxPRwBuxd_4SRIhvc7VNNBA0W4Sg)
    - Mapping of UI with GSP with XBRL tags
  - [Requirements for interactions with 3rd parties](https://reedelsevier.sharepoint.com/:x:/s/RBINLDSG/Projects/nextens/EaTYGeERRmVCkdNJhSYrZ_cBbzn3RMj9vWQJ0pRaQmKP0w):
    - Detailed description of the flow from 3rd party to us or from us to 3rd party, including conditions, conversions, alternative flows 
    - Mapping frontend and backend
    - Data privacy considerations
  - [Acceptance criteria](https://reedelsevier.sharepoint.com/:x:/s/RBINLDSG/Projects/nextens/EXYBskUbEh5ChcZYuYcau-EBgmHScn_vCck5gMsWXnHmRQ)
- Discuss the requirements during the refinement meeting
- Have the requirements validated

**Create user stories and tasks**
- Create the stories to deliver the requirements 
  - Naming convention: [feature name] name story
  - User stories should be SMART: Specific, Measurable, Achievable, Relevant, and Time-bound, providing clear details and criteria for success
- Create per user story the applicable tasks 
  - Use standard naming within your team, to make tasks recognizable
  - Each person working on the story should have own task(s)
  - Test automation task should be part of a user story, a user story is not completed if there is no test automation available
  - Example: Development - Manual test - Automated test - Definition of Done
  - Definition of Done defines the done state and consists of all the criteria to be completed before a user story can be considered complete, see [this page](https://dev.azure.com/NextensNL/Test%20Automation/_wiki/wikis/Test-Automation.wiki/1304/Definition-of-Done-Feature) for more information and proposed criteria

**Definition of Ready**
- When all the tasks part of the refinement are completed, the DoR can be completed 


## When
The detailing of the requirements starts after the handover from the business analyst to the development team and is the start of the realization phase and it is done per user story and in 3-weekly sprints. Business analysis starts at the discovery phase and ends at the ideation phase. 


## Tools
- DevOps US
- DevOps wiki
- Word, Excel