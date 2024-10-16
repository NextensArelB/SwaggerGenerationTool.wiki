**How do I use the package I just downloaded?**

Typically, each NPM package will have it's own set of instructions on how to use it. But there is a few general steps that you should always use regardless of the package you downloaded.

**Helper and consumer features**

Helper feature: Create a feature and scenario file and call it "helper.feature" (Just an example name). Under the scenario we will write one line that will call the features we would like to use from our newly installed npm package

* call read("file:node_modules/@nextens-karate/" + path) 

Instead of the bullet point make sure to use a star (shift + 8). Then we will create a second feature called "consumer.feature". In the second feature file we will call this helper file while giving it the name of our package to keep it customizable. Make sure to call the feature as  a background step.
The following line is used to call the helper feature:

call read("helper.feature") {path: "karate-ui-auth/features/login.feature"}

This line calls the helper feature, path is a variable we create that leads to our chosen feature within the package (in this case login.feature). Then the path is passed through to the helper.feature which calls the chosen feature for us. Make sure to call it as a background step to make sure it is a shared step. See the image below for the example of the consumer feature.

![karate-background.png](/.attachments/karate-background-055e2fd0-e24b-4958-8091-bf67d7bd9813.png)

After this stage, follow the instructions in the readme of the package to see how to continue. Let's follow the instructions for the karate-ui-auth package as an example:

1. install dependencies by running "npm i" in the visual studio code terminal
2. initialize your project with "npm run init"
3. Replace the karate-config.js to make sure it is correctly setup. In this case, since the karate-ui-auth package has it's own configuration and locators file in the package we want to inform our karate project to use those when running the login feature within the package. This is done by the following:

var env = karate.env;
    karate.log('Checking for Environment variables: ' + env);
     if (!env) {
       env = "tst";
     }

var config = karate.read("file:node_modules/@nextens-karate/karate-ui-auth/configuration/tst.json"); 
config.locators = read('file:node_modules/@nextens-karate/karate-ui-auth/locators.json');

  karate.configure('driver', { type: 'chrome',addOptions: ["--remote-allow-origins=*"], executable: 'C:\\Program 
  Files\\Google\\Chrome\\Application\\chrome.exe'});
 karate.configure("retry", config.karateSettings.retry);
 karate.configure("connectTimeout", config.karateSettings.connectTimeout);
 karate.configure("readTimeout", config.karateSettings.readTimeout);
 //karate.configure('afterScenario', read('file:Hooks/afterScenario.js'));
 return config;

This tells our karate-config to look for the configuration and locators within the node modules and the package itself. The last change we need to make is to add our username and password within the tst.json configuration file within the package.

Once all of this is done, all you need to do is run the consumer feature and karate UI will open a chrome browser that goes to naslag-tst and logs in. 