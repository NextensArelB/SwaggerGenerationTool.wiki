**How to get started:**

1. Start off with an empty visual studio code project, then using the terminal in visual studio code type the following command: 
"npm init"

2. This will ask you a series of questions in order to create the package.json which contains all essential information for your package.

   Name: always start the name with "nextens-karate" as this is the scope we need within the feed. The name after this part is up to the naming guidelines (See page about "NPM naming guidelines")
The project initial version: 0.0.1
Project's description: write a useful description explaining the contents of this package and what can be found within
entry point: leave empty and press enter
test command: leave empty and press enter
git repository: leave empty and press enter
git keywords: place any keywords relevant to the project
Author: Nextens
license: leave empty and press enter

3. Once this is done the package.json will be initialized and created. Now we can start setting up the package itself. Start with placing all the relevant files under a feature folder. Attach any other relevant items such as karate-config.js, configuration file, locators etc all in their correct location. 

4. Create a .gitignore and add any folders and files that are  not needed within the package such as node_modules. 
For an example:

 *.tgz
 node_modules/

5. Add a .npmrc file and add the following to the file: 

@nextens:registry=https://pkgs.dev.azure.com/NextensNL/_packaging/NextensNL/npm/registry/ 
@nextens-karate:registry=https://pkgs.dev.azure.com/NextensNL/_packaging/NextensNL/npm/registry/ 

always-auth=true

6. Run the following command in the visual studio code terminal:
vsts-npm-auth -config .npmrc

7. In package.json make some modifications to make sure all the new folders are included:
Add a "files:" [] to the package and write the files and folders needed within this npm package
For example: "features/**/*"

8. Write "npm pack" to create a targz file, open that file to confirm that the desired content is within the package

9. Under package.json, add/replace the following:
 "scripts": {
    "vsts-npm-auth": "vsts-npm-auth",
    "init": "vsts-npm-auth -config ./.npmrc",
    "nextens-patch": "npm version patch",
    "nextens-publish": "npm run nextens-patch & npm publish"
  },

10. Create a readme that explains how the package works, what it does and how to set it up. Make it as detailed as possible

11. In order to publish the package, write the following command:
"npm run nextens-publish"

12. In a separate project, follow the tutorial on the following wiki page to create a consumer and helper feature: 
https://dev.azure.com/NextensNL/Test%20Automation/_wiki/wikis/Test-Automation.wiki/1596/How-to-use-an-downloaded-NPM-package-

13. Make sure that the package works with the help of the helper feature. If everything works as expected then your package is complete.







