Welcome to the MVC Deployment and hosting Document.
Create a Git Repository for the MVC Application
Go to [Azure DevOps](https://dev.azure.com/).
Navigate to your project and create a new repository under the Repos section. image
Click on new repository and provide the repo name image
Click on create
Find the below newly created repo with name SampleProject image
Click on clone to start working on it. image
Copy the URL from the commandline and clone it in the local folder image
After cloning the project in the local folder image
Launch the Visual Studio and select the cloned repository folder and create MVC application image
Click on create and project will be created like below snippet image
Find the staged inital commit changes and click on commit Stage and push. image
After push you'll find the below snippet image
And you'll find the below commit changes in Azure Devops image
Now need to create Pipelines and release
Click on Pipelines image
Click on new pipeline image
Select Azure Repos Git image
Select the repo SampleProject image
Review the Yaml and click on Save and Run the pipeline image
Save and Run image
It will start running the pipeline image
Create web app in azure portal. Go resource group if already cretaed if not need to create new resourceGroup.
Click on create to create new web app image
Search for web app in market place and select the web app. image
Click on create image
Click on review and create image
Review the template and click on create image
It will take few seconds to deploy the newly created webapp image
After deployment web app i ready to use image
Now click on releases in DEvops to create release and select the repo for the creating the Release image
Click on Tasks and select the Azure subscription and select the newly created web app image
Click on save and create the release image
Here's a summarized version of the entire process, from setting up the repository and creating an MVC application to deploying it using Azure DevOps pipelines