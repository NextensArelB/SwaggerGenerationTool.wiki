For information about the concept of persona:
[E2E Personas regression test set](/Nextens-Quality-Assurance--\(QA\)/Nextens-Test-Automation-Policy/Test-automation-scope/E2E-test/E2E-Personas-regression-test-set)

For the fiscal application we have created persona tests for the IB aangiftes, VPB aangiftes and Schenken aangiftes.
Currently they are configured for IB2020 but can be used with IB2021but only locally.
These persona tests all have the same flow:

- Login to Nextens
- Create client
- Create specified aangifte
- Fill in all necessary pages for the persona scenario
- Set the state of the aangifte past the checked state
- Get the data of the taxpayer(s) and setup a downloadstring (necessary for some random data input)
- Download the verzendbestand(s)
- Login to the VTS
- Upload and validate the verzendbestand(s) to the VTS
- Match the content of the XBRl to predefined strings to check the data

The reason we do not send the aangifte to the Taxauthorities is because we cover that step in the smoketests.
It would be a waste of time to do so for all persona scenario's.

This looks like:
![image.png](/.attachments/image-9f3f3915-d1ba-4a2b-937d-5c20a66ec09f.png)

The persona data is written down in Excel. For IB and VPB:
https://reedelsevier.sharepoint.com/:x:/r/sites/RBINLDSG/Projects/nextens/_layouts/15/Doc.aspx?sourcedoc=%7B85468014-EC39-48CF-952B-7663794309D4%7D&cid=d7962743-b846-4b0f-a919-c11ab206ad0a

For Schenken:
https://reedelsevier.sharepoint.com/:x:/r/sites/RBINLDSG/Projects/nextens/_layouts/15/Doc.aspx?sourcedoc=%7B30CEC79A-4B1C-4C77-9F29-E9069EA94E90%7D&cid=e9be8933-fadc-46df-b1cb-b0f20871a4ff

