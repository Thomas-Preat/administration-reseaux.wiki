Girboux Thomas, Préat Thomas, Sabaceag Denis

# Prerequisite

In this lab we will aboard different FSMO subjects and learn more about the Active Directory service by trying to break it ! 
First we need to read the 3 articles related to FSMO and then we also need to check that TP3 was well finalized .

## The first issue getting started 

I can ping the Domain Controller (we will call it DC for short) from the user vm , but when I do a nslookup of its domain name "labo.lab" (10.23.0.69 check TP3 for ip configurations) we can see that the server name is unkown so the DNS is not doing its job from the DC part .

<img width="698" height="758" alt="image" src="https://github.com/user-attachments/assets/b1954db8-7997-4f1b-a59a-72891d51c4ba" />

So to fix , we went into the DC and checked the DNS manager to see if everything is ok , and in the forward lookup zone we can see our 'labo.lab' and 
in the reverse lookup zone we cant see anything so we added the network id '10.23.0' . This ensures the good route , and when we check again on the AC (active directory DC) its still server unknown and the error for wrong name of domain : 

<img width="509" height="238" alt="image" src="https://github.com/user-attachments/assets/9d6b688f-2222-40ab-a192-19a6de0f2a83" />

But after reinstalling the DC and choosing more coherent domain name like dom23 and computer names we finally got it , the client windows finally got accepted into the domain by logging into a user we had created on the dc 

<img width="322" height="183" alt="image" src="https://github.com/user-attachments/assets/2f48b1ed-d3a4-40c7-a6cc-57018df22821" />


# FSMO 
## Schema Master 
### Scenario : The domain controller that holds the Schema Master role is turned off

In order to see whats going on we have to shut down the DC that holds the Schema Master role , and try to add a new attribute to the Active Directory schema using ADSI EDIT .

We then encounter this error when trying to do any changes to the AD schema using ADSI edit : 

<img width="351" height="126" alt="image" src="https://github.com/user-attachments/assets/b89f83d8-7acf-4ef9-bb66-107d72a46be3" />

We can see here that only the schema master DC can process updates to the schema in the entire forest , and since it is offline the AD block any attempt to change the schema to prevent conflicts or corruption , which means too that other DC will refuse schema modifications until the schema master is on again.

## Domain Naming Master

### Scenario : The domain controller that holds the Domain Naming Master role is turned off

We will now turn off the domain controller that holds the Domain Naming Master role (turn off the DC): 
When trying to add a new domain to the forest using Active Directory Domains and Trusts tool we get this error

<img width="358" height="134" alt="image" src="https://github.com/user-attachments/assets/ca4862f3-948f-4183-af62-35fa6a50b0b2" />

Since its DC that processes the changes to domain namaspace for the forest the AD will block it to prevent conflicts or duplicate domain names ,everything is halted until the role holder is online, and no changes took efect. 

## RID Master
### Scenario The domain controller that holds the role of RID Master is turned of

We turn off the DC with the RID Master FSMO role , (we can use netdom query fsmo to identify it)

<img width="411" height="169" alt="image" src="https://github.com/user-attachments/assets/88d4eae0-b07a-4d0e-a073-4532310e16ea" />


We turn our client into a DC aswell and try to create new users in "Active Directory Users and Computers" (ADUC).
We can add new users because there is a local pool of relative identifiers (RID) by default , 
So if we keep adding users the local pool of RID s runs out and we cannout create anymore users and we will get the error 
"Windows cannot create the object because the directory service was unable to allocate a relative identifier "
Reasons it fails : 
-Each user/group in AD needs a unique SID (security identifier)
-the last portion of that SID is the RID which is allocated by the RID Master FSMO that manages the pool
-Each DC gets a portion of RIDS but when it runs out it asks for more from the RID Master (so if its turned off no more RIDS to give) and means that DC cant get a new pool of RIDs and new creations will fail .

## PDC Emulator
### Scenario : The domain controller that holds the PDC Emulator role is turned off

We will use the same command again netdom query fsmo to see which one to turn off, 

<img width="411" height="169" alt="image" src="https://github.com/user-attachments/assets/5b0e3941-d43d-4c32-8242-beef3cdf8d68" />

Once we turned it off we go on the client vm and try to acces ADUC but we get this error : 

<img width="432" height="242" alt="image" src="https://github.com/user-attachments/assets/414515ba-f5aa-493a-ad8a-b48b6f23f7e6" />

This is because we need to log into the user account from the domain . We proceed and conenct to a user we created on the DC named Benis and now have access to ADUC from it, but another issue encountered was the fact that when we shut down the DC then we cant access anything anymore and thats because the user we connected on for the second vm is not A DC aswell so we need to promote it

<img width="801" height="607" alt="image" src="https://github.com/user-attachments/assets/f1fb6dfc-8aed-45c4-bcae-59e9e1c0bf46" />

In the image here we are finishing setting up the DC on our second VM .

# Display and Transfer FSMO Roles

## FSMO Roles

In an Active Directory forest, five FSMO roles are distributed among domain controllers. The schema master manages all schema changes, and there is only one per forest. The domain name operations master controls the addition and removal of domains, also limited to one per forest. The infrastructure master updates cross-domain references, with one per domain. The relative ID (RID) master manages RID pools, present once per domain. The PDC emulator acts as the primary domain controller for older systems and manages password inconsistencies, also one per domain.

## Transfer Methods

For normal transfer, use the MMC graphical tools when the former holder is accessible. For capture, use Ntdsutil.exe when the former holder is inaccessible.

## View FSMO Roles

To view the current location of the roles, run the command: netdom query fsmo

## Transfer the Schema Controller Role

Start by registering the DLL by running regsvr32 schmmgmt.dll. Then open MMC and add the “Active Directory Schema” component. Right-click on “Active Directory Schema” and select “Change Domain Controller.” Specify the new domain controller, then right-click on “Active Directory Schema” again and choose “Operations Master.” Click “Change” and confirm the operation.

## Transfer the Domain Name Master Role

Open “Active Directory Domains and Trusts.” Right-click and select “Connect to Domain Controller.” Choose the new domain controller, then right-click again and select “Operations Master.” Click “Change” and confirm the transfer. Transfer the RID, PDC, and Infrastructure Roles Open “Active Directory Users and Computers.” Right-click and choose “Connect to Domain Controller.” Select the new domain controller, then right-click, go to “All Tasks,” and select “Operations Master.” Choose the appropriate tab corresponding to the role to be transferred (RID, PDC, or Infrastructure), click “Modify,” and confirm the operation. Important Points: The transfer is a planned operation that requires both domain controllers to be available. Entering Ntdsutil is only necessary if the current holder fails. It is essential to always verify the success of the transfer using the netdom query fsmo command after the operation.

