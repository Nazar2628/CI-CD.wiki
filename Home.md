### Welcome to the MVC Deployment and hosting Document.
 
1. Create a Git Repository for the MVC Application

2. Go to [Azure DevOps](https://dev.azure.com/).

3. Navigate to your project and create a new repository under the Repos section.

![image](https://github.com/user-attachments/assets/53fe9d77-1cfe-42a8-b707-b1f3a826f565)

4. Click on new repository and provide the repo name

![image](https://github.com/user-attachments/assets/02772500-ad15-4a0c-a4f4-be3ac4ef0404)

5. Click on create

6. Find the below newly created repo with name SampleProject

![image](https://github.com/user-attachments/assets/6a0d5fd8-4c42-44c1-824d-843b94990e7f)

7. Click on clone to start working on it.

![image](https://github.com/user-attachments/assets/f65f47cf-5017-498e-bc16-a27ad1175105)

8. Copy the URL from the commandline and clone it in the local folder

![image](https://github.com/user-attachments/assets/8ea71b21-3f60-42ae-8be1-879a2f846e35)

9. After cloning the project in the local folder

![image](https://github.com/user-attachments/assets/239159d2-2bc7-4d7c-be2d-b7650441273a)

10. Launch the Visual Studio and select the cloned repository folder and create MVC application

![image](https://github.com/user-attachments/assets/fba243ce-0f6d-4416-8455-8e996eab6efe)

11. Click on create and project will be created like below snippet

![image](https://github.com/user-attachments/assets/f2c5fa8b-f53e-4cc4-924c-1680dd0b3684)

12. Find the staged inital commit changes and click on commit Stage and push.

![image](https://github.com/user-attachments/assets/d2b411f6-58c8-4466-bb6b-101143ef6228)

13. After push you'll find the below snippet

![image](https://github.com/user-attachments/assets/9bf46935-958c-45e4-9b53-3359b2de17c6)

14. And you'll find the below commit changes in Azure Devops

![image](https://github.com/user-attachments/assets/8afdf3ba-3aff-4e21-8956-ef8fd6d39cad)

15. Now need to create Pipelines and release

16. Click on Pipelines

![image](https://github.com/user-attachments/assets/6069f14d-aec1-42a3-961f-73e17f485e21)

17. Click on new pipeline

![image](https://github.com/user-attachments/assets/483f85e4-8599-40cc-9d91-6a56a2b6569e)

18. Select Azure Repos Git

![image](https://github.com/user-attachments/assets/d3edf873-3dc0-4170-8bf0-f1303561ae68)

19. Select the repo SampleProject

![image](https://github.com/user-attachments/assets/eee5cd9a-1f0a-4e8a-84f9-fc43c5a39398)

20. Review the Yaml and click on Save and Run the pipeline

![image](https://github.com/user-attachments/assets/0ae93514-2858-48da-b5e2-d0033ef1b027)

21. Save and Run

![image](https://github.com/user-attachments/assets/a4392a85-8b0a-4732-9e16-26aae671538e)

22. It will start running the pipeline

![image](https://github.com/user-attachments/assets/fee4f78a-bb8d-4996-8237-f6a313158672)

23. Create web app in azure portal. Go resource group if already cretaed if not need to create new resourceGroup.

24. Click on create to create new web app

![image](https://github.com/user-attachments/assets/784db616-1776-40c8-9b50-a90d6f2a0461)

25. Search for web app in market place and select the web app.

![image](https://github.com/user-attachments/assets/9706a76f-f3fc-466c-9323-f27d2cbab49a)

26. Click on create 

![image](https://github.com/user-attachments/assets/53b6e0d2-a1dc-403c-81c0-edee6f36e1ad)

27. Click on review and create

![image](https://github.com/user-attachments/assets/bab2d58e-23eb-42aa-9b80-cfc9589f6173)

28. Review the template and click on create

![image](https://github.com/user-attachments/assets/11d43034-ff1f-4092-8145-94a37c2ca183)

29. It will take few seconds to deploy the newly created webapp

![image](https://github.com/user-attachments/assets/b20aa341-4646-45d0-8adb-bfd6bbc4f6b8)

30. After deployment web app i ready to use

![image](https://github.com/user-attachments/assets/4c380425-9083-4cc8-b3d0-fb37724d7e94)

31. Now click on releases in DEvops to create release and select the repo for the creating the Release

![image](https://github.com/user-attachments/assets/81226bf8-c45a-40a3-9e51-1580305e23cc)

32. Click on Tasks and select the Azure subscription and select the newly created web app

![image](https://github.com/user-attachments/assets/1a1ca1bf-31da-41ec-9761-7af591c55240)

33. Click on save and create the release

![image](https://github.com/user-attachments/assets/fe470626-61dc-4a3d-8a6e-f91011d96611)

Here's a summarized version of the entire process, from setting up the repository and creating an MVC application to deploying it using Azure DevOps pipelines
 
 