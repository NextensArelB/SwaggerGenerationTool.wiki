**Introduction**
This page explains on Karate framework for both UI and API with examples from the framework that is being used in Nextens.

Main file structure:
![image.png](/.attachments/image-8923f374-3521-416b-9d93-a61b23fc1b36.png)

API and UI folder share almost the same structure:
![image.png](/.attachments/image-53f23d77-1e87-4aa0-abea-83c06c6563b8.png)

Notice the split between Features and Tests. The features should be setup dynamically and reusable to allow a great amount of testcases to put into Tests. Tests folder only executes created features. It is a collection of flows and their configurations. Test cases are giving arguments to the features in the Features folder. If an argument is not given, the feature will resolve to its default data provided by the InputData folder:
![image.png](/.attachments/image-72ab6022-ec80-41a5-9eb0-33806c4ca748.png)
Notice the optional Paths folder. We can use such a folder to easily manage paths needed for a feature. For the UI version it is called Locators and is for UI mandatory.

Full structure for API and UI folders:
![image.png](/.attachments/image-fd135eb2-7d6e-4ba8-92e7-b8f5bb3f34ee.png)![image.png](/.attachments/image-54ac8944-43f8-4585-9a16-8c45ba84ea5e.png)

As an example; a structure for UI tests where we have tests on 'archiving clients' and using the 'search filter':
![image.png](/.attachments/image-d855a9d1-af78-4afa-a56f-64d2dc8b8bbc.png)

Locators holds key value combinations where the value is your locator used to identify your html element:
![image.png](/.attachments/image-28123294-a3a2-4687-bb88-28fa3eb52cb5.png)

Configuration holds retry configurations and environment specific values like environment urls:
![image.png](/.attachments/image-07f66a3f-f8b9-4de5-9fa4-6d1bede188e0.png)

Shared contains default login script and places for json and custom javascript code:
![image.png](/.attachments/image-919e26f3-17a7-4348-b2ef-8281c18ba649.png)

Constants.json contains default strings to be used for either assertions or configurations:
![image.png](/.attachments/image-c1c88b78-5f76-4ac2-b2de-1719e7081cd7.png)

Last we have the rootfolder including karate configs, the jar and powershell scripts for the pipelines:
![image.png](/.attachments/image-13c8e8b5-c538-42c9-911f-101dc5bbaeb9.png)

Full example structure
![image.png](/.attachments/image-cba523f5-7a76-4807-b551-be67c35183d6.png)
