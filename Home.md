This repository contains the material for the SAP TechEd 2022 session - Design and Develop Extensions on SAP Service and Sales Cloud Version 2 Using SAP AppGyver

Overview
This session introduces attendees to Design and Develop extensions in AppGyver and Embed extension as a mashup in SAP Sales and Service Cloud Version 2. 
In this session you learn about:

The hands-on session will involve two exercises.

* Design and Develop extension in AppGyver and Embed as Mash up in SAP Sales and Service Cloud Version 2 
* Embed a pre-delivered Mashup in SAP Sales and Service Cloud Version 2 


## Design and Develop an extension in AppGyver and Embed it as Mash up in SAP Sales and Service Cloud Version 2 

1. log in to SAP Service Cloud Version 2 or SAP Sales Cloud Version 2.

2. Navigate to the app switcher, and choose AppGyver.
![AppSwitcher](https://user-images.githubusercontent.com/114897342/196336426-951f9368-cffa-4fc0-b772-32e13fbd8616.gif)

3. A new browser tab opens, displaying the AppGyver lobby.
![image](https://user-images.githubusercontent.com/114897342/196337870-571a4437-84b3-4157-9809-3a15624dafd3.png)


## Designing and Developing AppGyver Extensions
1. Click Create to start a new project. Enter a Project Name* and a Short Description for your project, and click Create.
<img width="1506" alt="image" src="https://user-images.githubusercontent.com/114897342/196338720-48bbce42-a9c4-4c1a-8dc1-a8becbad7af6.png">

2. A pop-up is displayed as shown below.
![image](https://user-images.githubusercontent.com/114897342/196338203-da85f68c-8d86-4120-91a1-b425181a1e50.png)

3. Once the app is created, you can see the UI Canvas.
<img width="1510" alt="image" src="https://user-images.githubusercontent.com/114897342/196339150-fa111a23-279e-42a9-97af-444d050cece5.png">

4. Go to the Auth tab to enable Authentication. Click Enable Authentication.
![image](https://user-images.githubusercontent.com/114897342/196342880-5c778529-ffb1-4a6e-bdbe-02a4ec4d47e2.png)

5. All the available authentication methods are displayed. Choose SAP BTP authentication from the authentication methods.
![image](https://user-images.githubusercontent.com/114897342/196342946-739e808e-8150-43f3-8995-c0161e20f64b.png)

6. A pop-up similar to the one below is displayed.
![image](https://user-images.githubusercontent.com/114897342/196343083-60d9ebc1-6c3a-42b8-994d-23b2ee00496c.png)

7. Click OK.
![image](https://user-images.githubusercontent.com/114897342/196343154-852ad308-8b54-41d9-865c-89e7adb10011.png)

8. Click Only Web in BPT configuration and the Save BTP Configuration button.
![image](https://user-images.githubusercontent.com/114897342/196343237-b996fa5b-9ec1-4ba4-9e4c-5281f38ac93a.png)

9. Navigate to the Data tab, Integrate with SAP Service and Sales Cloud Version 2 using BTP destinations and REST API content in your SAP AppGyver App. Select the ADD INTEGRATION.
![image](https://user-images.githubusercontent.com/114897342/196343422-3a667025-c976-43cb-8938-13e2cfbf66d0.png)

10. On the Add Integration page, click BTP DESTINATIONS.
![image](https://user-images.githubusercontent.com/114897342/196343467-a42dc73c-09b9-4a0b-aed5-566698ef06b9.png)

11. You will see a list of BTP Destinations.Note: BTP Destinations listed here are the destinations to your own SAP Service and Sales Cloud Version 2 API destination as it is set up on the BTP sub-account by the SAP AppGyver support team when the SAP Service and Sales Cloud Version 2 system is provisioned.
<img width="1494" alt="image" src="https://user-images.githubusercontent.com/114897342/196343633-48aadb73-2d9a-4216-9842-a627a11c584f.png">

12. Click on S4HANACLUD_SO AND S4HANACLOUD_CUSTRETURNS
<img width="1501" alt="image" src="https://user-images.githubusercontent.com/114897342/196344105-1f9e788d-1e04-460b-b3fd-72ad09339758.png">
<img width="1502" alt="image" src="https://user-images.githubusercontent.com/114897342/196344152-cd6dbb6f-7d37-4bea-ace1-c8909159c5a7.png">

13. Click on UI Canvas and go to Market Place
![image](https://user-images.githubusercontent.com/114897342/196349784-093f4794-cbdf-4865-8757-4579e5f1d03a.png)

14. Search for "Soft tabs"
![image](https://user-images.githubusercontent.com/114897342/196350050-989661cc-0843-47f1-a9c4-d64f798beb43.png)

15. Click on the "Soft tab" and INSTALL
![image](https://user-images.githubusercontent.com/114897342/196350230-c1624871-1728-4c73-8015-ce8f8ea6736f.png)

16. You can now see "Soft tabs" in the Installed
![image](https://user-images.githubusercontent.com/114897342/196350825-12e6f390-cd16-4130-af24-d4a338ecd389.png)
Click on SAVE

17. Remove "Headline" and Text "Lorem ipsum dolor sit amet, consetetur sadipscing elitr"
![image](https://user-images.githubusercontent.com/114897342/196351162-d74b5473-a782-4be2-96c5-edcf9a1d1454.png)

18. Pull "Soft tabs" on the UI Canvas
![image](https://user-images.githubusercontent.com/114897342/196352118-f7316905-fb2a-4d79-a4e8-f85cce462262.png)


19. Click on VARIABLES
![image](https://user-images.githubusercontent.com/114897342/196352299-a15f567a-5126-4f55-bba2-85be234c1da0.png)


20. Go to PAGE VARIABLES and Click on "ADD PAGE VARIABLE" 
![image](https://user-images.githubusercontent.com/114897342/196356117-92515220-d4ed-4e10-9124-3e26800e8d30.png)


21. Rename "variable 1" to "orders", Variable value type = "List" and List Item Type = "Object"
![image](https://user-images.githubusercontent.com/114897342/196356409-3b278e0a-5c97-4c54-8b6c-583e939e45fd.png)

22. Add New Property as "label"
![image](https://user-images.githubusercontent.com/114897342/196356812-d075ed97-0300-48ff-9f1d-1a5930bf1a40.png)






