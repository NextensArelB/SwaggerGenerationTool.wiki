<b> How to work with Karate without using karate.jar?</b>

<p> Currently within Nextens, in order to use Karate, we work with a karate.jar file included in each set of tests. Karate.jar contains all the features of Karate in a standalone package. It's a simple and easy way to work with karate for anyone who doesn't want to get involved with technical steps. The biggest downside of this, is the reliance on the .jar file which is 50MB on it's own. It needs to be involved in every test and every pipeline which takes up space and is unwieldy. 

The biggest issue however is each standalone jar file is a product of it's time. Which is to say, every time there's a new karate version or update. For example new features, or security fixes, we would need to find every jar file and update it with the new jar all over again. This takes a lot of time and is a rather tedious process. Is there a way around this?

<b> What is jbang?</b>

Jbang is the answer to the tedious process of upgrading every file. JBang is a powerful tool designed to reduce all the complexities and tediousness of working with Java. it is designed to make everything accesible with one command. It takes away the need to compile and store jar files. It works from java 8 to the newest versions of java. It allows you to create anything from one simple script to an entire enterprise with one command. It makes everything much easier and allows us to really just focus on the tests themselves. The best part is there's even a way to use jbang with "zero install"  

Not convinced?  Let this Microsoft developer podcast convince you why jbang is the way to work with Java.
https://www.youtube.com/watch?v=u0kWB9S_np0

 
<b>How does this relate to Karate?</b>

Primarily, the biggest advantage it offers us, is the use of karate without the reliance of karate.jar. While karate exists with the use of a standalone.jar file, the maker of Karate has also created a jbang version. This version as mentioned above is a easier and faster way to work with karate. Not only does it remove the need of storing a .jar file that needs to be replaced with every update. It updates itself whenever there's a new version saving a lot of time whenever a new version comes out. It simplifies the process of working with karate. Instead of needing everyone to understand how to use and work with karate.jar it just makes it simple for anyone to work with karate immediately. No questions asked.

<b>Need more information on Karate Jbang?</b>

More information on karate Jbang can be found here on the official karate documentation:
https://karatelabs.github.io/karate/karate-netty/#jbang

<b> How do we use it within Nextens? </b>

At the moment, we use Karate Jbang in the Jumpstart repo template. This template is used to easily create a set of API tests with one simple step in order to set the environment up for testing. This allows everyone to start using karate easier and faster than ever before. Even without using the Jumpstart repo template, Jbang helps us save space by not requiring the karate.jar file for every set of tests. Additionally, it also removes any security risks introduced by the karate.jar and it updates automatically making the transition to a new karate version simple. 

<b> How do we install Karate Jbang in visual studio code? </b>

With a few simple steps, it is easy to setup karate Jbang within visual studio code. The steps are as follows:

**1. Create a new file within the root of the folder (where the karate tests are located) called "test.js". Copy and paste the following text into it:**

\#! /usr/bin/env node
const karate = require('@karatelabs/karate');
karate.exec();

**2. If there is no "package.json" present in your folder, please create a new file in the root of your tests folder called "package.json". In this package post the following:**

```
{
  "scripts": {
    "test": "node test.js"
  },
  "devDependencies": {
    "@karatelabs/karate": "*"
  },
  "dependencies": {
    "minimist": "*"
  }
}

 ```
  

**3. In the powershell terminal, right click on the parent folder of your tests, and click "Open in integrated terminal"
 Type the following "npm install". Then karate jbang and all its dependencies will be installed alongside it**

**4A. To run one test through the CLI or powershell run the following line:**
   
   "npm run test karate/httpbin.feature"

   In the line above, "karate", is the name of the folder where the test is located and "httpbin.feature" is the feature file.

  **4B. If you would like to run all the feature files in a folder, you can use the line below:**

     "npm run test karate"

     "karate" would be the name of the folder where all of the tests are located