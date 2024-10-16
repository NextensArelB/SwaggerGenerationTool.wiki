##Introduction 
UI testing tools keeps being not really unreliable due to various reasons and sometimes it's difficult to find the screen element whwre you want to perform your actions on. We keep a eye on what solutions there are and keep searching for a solution that is better to maintain and more reliable. 

##September 2024 UI tool investigation
We like to reconsider Playwright for the following reasons: 
- There is a big comunity arount this product
- It's a Microsoft product that means it integrates better in all our technological assets
- This product could be a better soluton to [build, debug, and maintain so more resilient](https://playwright.dev/) 

We will compare our current solution Karate UI with this tool to see if Playwright is a better fit for our UI testing. 

After some investigation and building a real scenario (Dividendbelasting AVA notes) we came up with the following pro's and con's: 

**Pros:**
- Big community supports this product 
- It is a Microsoft product (better integration)
- Possible to record the user actions 
- Good debug possebilities 
- Good integration in Visual Studio code
- Github co-pilot can really help writing scripts 

**Cons:**
- Typescript syntax might be complicated for non-technical people 
- Still having trouble locating the right UI elements 
- Sometimes Playwright has problems filling the fields in a aangifte (timing issue?)
- [Altough possible](https://playwright.dev/docs/api-testing), limited support for API testing 


##December 2023 UI tool investigation**

We were in search of a new UI automation tool to replace protractor, as protractor will be depreciated by the end of 2022. In our quest to find an UI automation tool, we did several research and PoCs for 3 different tools

In our first stage we looked at: 
- Selenium
- Cypress
- Karate UI

The above tools were analyzed and assessed based on the below criteria:

- [ ] Does the tool fit into our current processes?

- [ ] Does the tool fit into our technology solution?

- [ ] Are there trainings available?

- [ ] Which programming languages does it support?

- [ ] Is the tool easy to learn?

- [ ] Is the tool accessible to functional users?

- [ ] If selecting a vendor tool: What are the yearly cost of the tool

- [ ] If selecting an open-source tool: Does the tool have good community support and well-written documentation?It’s wise to find a toolset that can work with your available skills where the learning curve is minimal

- [ ] security?



Detailed comparison between these tools made can be found in the document below:

https://reedelsevier.sharepoint.com/:w:/r/sites/RBINLDSG/Projects/nextens/_layouts/15/Doc.aspx?sourcedoc=%7B5A2398FE-5830-4007-87A2-1D00D8051FA9%7D&file=Karate%20VS%20Selenium.docx&action=default&mobileredirect=true&cid=44de9421-d952-423e-baea-73e089863a52

After several comparison, discussion with developers, testers we have finalized **Karate UI**
 as a UI test automation tool. This tool satisfies our criteria and its been accepted as a unanimous tool across all teams which could play in our favour. This will help us as a team to be flexible and easy for other team members to adapt when they migrate or move accross different teams

**Pros:**
- Simplicity of the nature of the Gherkin syntax which is easy to learn and easy to read by non-developers
- High amount of custom capabilities
- Hybrid API and UI testing
- Easy to integrate with CI/CD pipeline

**Cons:**
- Less community support
- Debugging is not as sophisticated as compared to other frameworks