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





