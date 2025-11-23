# Prerequisite

In this lab we will aboard different FSMO subjects and learn more about the Active Directory service by trying to break it ! 
First we need to read the 3 articles related to FSMO and then we also need to check that TP3 was well finalized .

## The first issue getting started 

I can ping the Domain Controller (we will call it DC for short) from the user vm , but when I do a nslookup of its domain name "labo.lab" (10.23.0.69 check TP3 for ip configurations) we can see that the server name is unkown so the DNS is not doing its job from the DC part .

<img width="698" height="758" alt="image" src="https://github.com/user-attachments/assets/b1954db8-7997-4f1b-a59a-72891d51c4ba" />

So to fix , we went into the DC and checked the DNS manager to see if everything is ok , and in the forward lookup zone we can see our 'labo.lab' and 
in the reverse lookup zone we cant see anything so we added the network id '10.23.0' . This ensures the good route , and when we check again on the AC (active directory DC) its still server unknown and the error for wrong name of domain : 

<img width="509" height="238" alt="image" src="https://github.com/user-attachments/assets/9d6b688f-2222-40ab-a192-19a6de0f2a83" />


