---
lab:
    title: 'Lab: Install and manage an App Attach package (Entra ID only)'
    module: 'Module: Custom App Attach lab'
---


# Lab - Lab: Install and manage an App Attach package (Entra ID only). This is a QA lab and may be removed or replaced when this course is updated
# Student lab manual

## Lab dependencies

- An Azure subscription you will be using in this lab.
- A Microsoft Entra user account with the Owner role in the Azure subscription you will be using in this lab and with the permissions sufficient to join devices to the Entra tenant associated with that Azure subscription.

## Estimated Time

45 minutes

## Lab scenario

You need to create a file share in Azure to use with App Attach VHDx Files .

## Objectives
  
After completing this lab:

You have a Microsoft Azure subscription. Setup with a file share and App Attach.

## Lab files

msixmgr.zip

## Instructions

### Exercise 1: Implement App Attach for Azure Virtual Desktop
  
The main tasks for this exercise are as follows:

1. Create a VHDx file for Firefox
1. Test the App Attach for Desktop and Standalone apps.


#### Task 1: Start Host VM ready for App Attach.

1. From the lab computer, start a web browser, navigate to the Azure portal at [https://portal.azure.com](https://portal.azure.com) and sign in by providing the credentials of a user account with the Owner role in the subscription you will be using in this lab.

  
1. In the Azure portal, start a PowerShell session in the Azure Cloud Shell.

    > **Note**: If prompted, in the **Getting started** pane, in the **Subscription** drop-down list, select the name of the Azure subscription you are using in this lab and then select **Apply**.

1. In the **Cloud Shell** run the following to start Azure Virtual desktop session host Azure VMs you will be using in this lab:

  ```powershell
    Get-AzVM -ResourceGroup 'az140-21-RG' | Start-AzVM
  ```
#### Task 2: Create storage account and a file share.

1. In the Azure portal, search for and select Storage accounts and, on the Storage accounts blade, select + Create.

1. On the Basics tab of the Create storage account blade, specify the following settings (leave others with their default values):

    |Settings|Value|
    |---|---|
    |Subscription|the name of the Azure subscription you are using in this lab|
    |Resource group|create a new resource group called **az140-23-RG**|
    |Storage account name|any globally unique name between 3 and 15 in length consisting of lower case letters and digits, starting with a letter|
    |Region|the name of an Azure region hosting the Azure Virtual Desktop lab environment|
    |Preferred storage type|Azure Blob Files|
    |Media Teir|SSD|
    |Redundancy|Locally redundant storage (LRS)|
    

 1. On the Basics tab of the Create storage account blade, select Review + Create, wait for the validation process to complete, and then select Create.

 1. Once the storage account is deployed click go to resource.

 1. Under the Data storage section select Classic file shares.

 1. On the file share page click the + Classic file share button, on the basic tab enter the name **appattach**

 1. On the backup tab clear the Enable backup tick up.

> **Note**: In a working environment you would backup the share for training purposes we will leave this off.

13.  Select Review + Create, wait for the validation process to complete, and then select Create.


#### Task 3: Setting permissions for AVD

1. In the storage account select Access Control (IAM)

    > **Note**: This is at the storage account level not the share level.

1. Select +Add and then Add role assignment.

1. From the job function role section, select 'Storage Account Contributor'

1. Click next, on the members tab select members then Type 'Azure Virtual Desktop', select the Azure Virtual Desktop and then select.

1. Press Review + assign twice to complete the task.
  
1 Repeat the task this time selecting 'Storage File Data SMB Share Contributor' and assigning it to all of the host PCs. ( Remember you will need to change the 'Assign access to' to  Managed identity before pressing select members)




#### Task 4: Download the MSIX for Firefox.

1.  From the lab computer, start a web browser, navigate to the [Firefox MSIX Download](https://download-installer.cdn.mozilla.net/pub/firefox/releases/147.0.3/win64/multi/Firefox%20Setup%20147.0.3.msix). 

1. Save to file to the App Attach Lab folder in the AllFiles folder.

#### Task 5: Extract the msixmgr files.

1. In the C:\Allfiles\Labs\App Attach Lab folder locate and then use the file explorer the extract the files for the msixmgr.zip file. This will create a msixmgr folder with a x64 and x86 folder.

2. Once the files are extracted open a command prompt with admin privileges.

3. Change to the directory C:\AllFiles\Labs\App Attach Lab\msixmgr\x64 by using the CD command.

   > **Note**: Alter the paths as needed if you have not stored the course files in the AllFiles folder on the root of the C drive.

     ```commandline
       CD\
     ```

   
    ```commandline
       CD AllFiles\Labs\App Attach Lab\msixmgr\x64
     ```
4.Run the following command the create a VHDx file from the MSIX.
 
    ```commandline
       msixmgr.exe -Unpack -packagePath "C:\Allfiles\Labs\App Attach Lab\Firefox Setup 147.0.3.msix" -destination "C:\Allfiles\Labs\App Attach Lab\Firefox.vhdx" -applyACLs -create -fileType vhdx -rootDirectory apps
     ```
     
    

5. Upload the newly created VHDx file to the AppAttach folder in the storage account.

    > **Note**: The file is over 650 MB and will take a few minutes to upload.

#### Task 6: Add the App Attach package to the AVD environment.

 1. In the Azure port navigate to Azure Virtual Desktop, in the manage section select App Attach.

 1. In the App Attach section select the +Create, in the tab that opens in the Resource Group section select az140-21-RG and in the host pool select  az140-21-hp1, press next.

1. In the storage account section select and choose the storage account that has the App Attach file share.

1. In the file share choose the Firefox.vhdx file.

1. In the MSIX Package section choose the default name from the dropdown menu.

1. Enter a display name of 'Firefox'

1. Change the radio buttons as follows then press next.

   |Registration type|Register at login|
   |State|Active|
   |Health check status on failure|Need Assitance|

1. On the assignments tab select +User and User Groups, pick both the AVD-DAG and the AVD-Remoteapp groups and press select.

1. Press review and create and then create.

> **Note**: This will automatically add the app to the desktop group you need to add the app to the App group to see it as a standalone app.

1. In the Azure port navigate to Azure Virtual Desktop, in the manage section select Application Groups.

1. Select the az140-21-hp1-Office365-RAG group, under the manage section select applications, then select the +Add button.

1. On the Basic tab for application fill in the following items and then click review+add and add.

|Application source|App Attach|
|Package|Firefox|
|Application|App|
|Application identifier|MozillaFirefox|
|Display name|MozillaFirefox|

  #### Task 7:Test the app.

1. Access the remote desktop and the remote apps for User1 and User2, you should see Firefox as an installed app for User1 on the desktop and a standalone item for the Firefox app for User 2 like the Word and Excel.


> **Note** If you are not going straight onto the next lab run the following command to stop and deallocate the Azure VMs

   ```powershell
    Get-AzVM -ResourceGroup 'az140-21-RG' | Stop-AzVM -NoWait -Force
   ```


  
