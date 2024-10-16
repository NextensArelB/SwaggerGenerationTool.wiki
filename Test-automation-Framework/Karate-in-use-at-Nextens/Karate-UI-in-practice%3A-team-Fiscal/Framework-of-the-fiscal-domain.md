The top layer of the framework includes:
![image.png](/.attachments/image-4cee6fb1-e8cb-40ee-87d1-aec0210e2542.png)

The E2E folder is setup with the following items:
![image.png](/.attachments/image-4d2a7c4a-510d-49a4-bc20-4a80c3c0fc4d.png)

The Aangifte folder contains all aangifte types, but also some folders that contain features which are usable across all aangiftetyps.
For example
- Navigation. It contains the features to go back to the klantenlijst or to a klantdossier from an aangifte.
- Reports. It contains the print UI tests.
- Workflow. It contains the feature to get through the workflow steps in order to send the aangifte to the tax authorities.

An aangifte folder may contain:
![image.png](/.attachments/image-4e87e2f3-97aa-4538-9789-8c37cf9a6d51.png)

The folder structure inside the Populate folder is equal to the tab and tree structure in the aangifte. In our framework we keep the input data in a sepperate folder at the same folder level as the feature.

![image.png](/.attachments/image-05179aae-708a-46dd-b076-34a822683c59.png)
The only issue is the frameworks alphabetical order
