# DataMigration tool
To see general documentation see [tool wiki page.](https://dev.azure.com/NextensNL/Nextens/_wiki/wikis/Nextens.wiki/1464/Documentation)

# Intro
The DataMigration tool is used to migrate aangifte dossiers from one environment to another.

# Reason
To run Advice api test on another environment a lot of aangifte data across multiple aangiftes is needed. Migrating this by hand is quite time consuming. When migrating this data by hand to different environments you also need to retrieve a lot of newly created ids (aangifteId, partnerId, ondernemingId etc..) and change/add them in your testing script. This is what we want to improve and automate.

# Solution
Abstract usage of Ids (aangifteId, partnerId, ondernamingId etc) in scripts.
This will enable us to substitute ids after migration and not change test scripts.

## High level approach 

Ids would be read from json and use [embedded expressions](https://karatelabs.github.io/karate/#embedded-expressions) to substitute in place were they are used (see picture below).
![Advice Test GenericTool (1).jpg](/.attachments/Advice%20Test%20GenericTool%20(1)-90793a50-9ff4-41ce-863d-cc337926ff8b.jpg)

To run test on a different env, we will need to migrate aangiftes and generate a json file. No changes to test scripts. 

**Note:** swiching generated json from tool will be done as follows:
`"...pathTo/generatedFile/fromTool/"+ _env_+ ".json" `

# Run DataMigrationTool locally

## Location in Advice API testing project
The DataMigration tool is located in folder _.dataMigrationTool_

![image.png](/.attachments/image-6a6b12c9-4f53-4e19-9459-91ba481fac85.png)

## Running tool
To run the DataMigrationTool you can use VSC powershell terminal and run [export](https://dev.azure.com/NextensNL/Nextens/_wiki/wikis/Nextens.wiki/1464/Documentation?anchor=export-command) or [import](https://dev.azure.com/NextensNL/Nextens/_wiki/wikis/Nextens.wiki/1464/Documentation?anchor=export-command) command.

Or running the PowerShell script located in the root of the project:

![image.png](/.attachments/image-b3203eba-6192-44d2-891b-e91c9522435d.png)

_RunDownloadAangiftes.ps1_ and _RunImportAangiftes.ps1_ are generic PowerShell scripts and can be used to create other scripts or to run them directly with valid arguments. Other PowerShell scripts are set up for a specific environment.

## Running steps

#### Export process
- Open Advice project in VSC
- Open terminal
- In terminal type `.\RunDownloadAangiftes_DLV.ps1` and hit enter.
![image.png](/.attachments/image-2c66c116-96ab-49df-95fb-52238f5e5430.png)

This should initiate the tool to start the export process. 
*Currently downloaded aangiftes are saved to the ./SeedAangiftes folder, but this can be changed in the script.

#### Import process
- Open Advice project in VSC
- Open terminal
- In terminal type `.\RunImportAangiftes_Dev03.ps1` and hit enter.

![image.png](/.attachments/image-6c2f999c-5cd7-48a1-b110-3fd8bb9cb968.png)

This should initiate the tool to start the import process.
*Generated json with newly created ids are located in ./src/TestCaseData/
![image.png](/.attachments/image-a42b9586-ec4b-4474-98e5-b93917460ac3.png)