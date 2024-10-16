We assess coverage on the following categories:

- Unit Tests coverage (Backend)
- UI coverage
- API coverage

Pre-requisite:
- For unit tests coverage can be determined from the pipelines, so check the pipelines before the assessment
- Consider talking to the developers of the team to understand how the coverage is done for API and UI.

**Unit Tests Coverage:**

We are using MS unit tests for backend code and Jest for UI unit tests.

For unit tests we check the classes and the no. of methods. Validate that against the covered methods. For this we used the pipeline where unit tests are covered.

Below are the fields that can be used for determining the total coverage

- [ ] Pipeline/Pullrequest 	
- [ ] Amount of methods	
- [ ] Covered methods 	
- [ ] Method coverage 	
- [ ] Classes	


**UI coverage**


For UI tests coverage we check the total no. of screens were considered against the total no'of tests covered. Ideally the coverage should tell us if all the fields are clicked or if it covered using the UI tests. This was becoming tedious for us for the Team Portal assessment. So we used a guesstimate to find out the assets and how much of UI tests are covered.

Ideal fields that we would like to check are below:

- [ ] Screen 	
- [ ] Sub part of screen 	
- [ ] Description 	
- [ ] Control 	
- [ ] Status 	
- [ ] Events	
- [ ] Coverage 

**API coverage:**

For API coverage we check the total no. of end points, request type, and if all the possible cases for the request type are covered along with the Parameters used.

Below are the fields that can be used for determining the total coverage

- [ ] End point (Swagger)	
- [ ] Call / Request body 	
- [ ] Type of Parameters 	
- [ ] Tests covered (positive, negative, edge cases)	
- [ ] Customer impact (if its High, Medium, Low)

An example template is attached that we used for assessing team portal. For any queries please check with @<649AFEBA-DF1F-68B7-8BE5-31E322D4EA9E> 

[Code coverage team portal.xlsx](/.attachments/Code%20coverage%20team%20portal-6318b527-9c6c-4988-8f18-bcf0b0841bd3.xlsx)