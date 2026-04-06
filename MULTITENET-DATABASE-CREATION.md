# How to install a pluggable database and a container database.

# Creating a database using multitenant architecture

Step 1: Check if ASM is running or not. Set up the environment.

code: ps -ef|grep pmon

code: .oraenv

code: prod

<img width="752" height="148" alt="image" src="https://github.com/user-attachments/assets/5bb45ea8-a0f1-4d3c-a99f-2f9d870e6841" />

Step 2: Lets start the creation of database using Database creation assistant.

code: . dbca

<img width="559" height="140" alt="image" src="https://github.com/user-attachments/assets/75b9a823-8faf-4686-9d44-cdfc4deae9f1" />

As the dbca opens select the first option and click on next.

<img width="1010" height="805" alt="image" src="https://github.com/user-attachments/assets/481381df-d222-4b22-897c-3e8ce6595e18" />

In creation mode select Advanced Configuration.

<img width="1006" height="797" alt="image" src="https://github.com/user-attachments/assets/b6ebea2c-45fb-4075-abf2-5a32425e819e" />

In deployment type don't change anything and click on Next.

<img width="1007" height="790" alt="image" src="https://github.com/user-attachments/assets/bbbf96f1-5841-4e99-a6d1-120a35b26c42" />

In Database Identification step give the database name i.e. Global database name and give the instance name i.e. SID. We will give it as test01. Here in Create a contianer database option you get to choose the number of PDBs (Plugable Databases) and its name. We are keeping it 1 and naming it as test01pdb.

<img width="1005" height="795" alt="image" src="https://github.com/user-attachments/assets/636aedbb-0e24-4d94-bc31-90e90ca8443a" />

In Storage Option select the database file location as "+DATA/{DB_UNIQUE_NAME}" and click on Next.

<img width="1003" height="790" alt="image" src="https://github.com/user-attachments/assets/743fc984-4017-4aff-b363-98fc5c954c93" />
 
In the Storage option, check the check boxes of Specify Fast Recovery Area and Enable Archiving, and click Next.

<img width="1000" height="796" alt="image" src="https://github.com/user-attachments/assets/ae33d5cf-3c46-4664-837a-dc9b7270d18d" />

In the network configuration, don't change anything and click Next.

<img width="1002" height="791" alt="image" src="https://github.com/user-attachments/assets/35f83dfb-9429-42ff-bea2-14afaf5b1bbe" />

Don't check on anything in the Data Vault Option and click Next.

<img width="997" height="791" alt="image" src="https://github.com/user-attachments/assets/851d028b-209f-435a-89fd-dfe66468d275" />

In Configuration Options you don't have to worry about the SGA size and PGA size in the Memory tab, because the system will set them automtically. In Sample Schemas tab check on the check box for adding sample schema.

**[Note: In production environment we don't add sample schema]**

<img width="1002" height="784" alt="image" src="https://github.com/user-attachments/assets/1d2ad8d8-b1e4-4db1-bad0-03f29d10ab78" />

In management options uncheck the **configuration Enterprise Manager (EM) database express** and click on Next button.

<img width="1006" height="798" alt="image" src="https://github.com/user-attachments/assets/2b9f3b75-5543-4480-9375-1685043f3919" />

In user credentials stage select the option of Use the same administritive password for all accounts and give the password as oracle and click Next.

<img width="1006" height="797" alt="image" src="https://github.com/user-attachments/assets/b836354b-642c-45e6-aab7-c4a28da1ed37" />

Don't change anything in the credentials option and click Next button.

<img width="1003" height="792" alt="image" src="https://github.com/user-attachments/assets/e2048e2c-9eaa-4233-aa9f-7e4ee1c76ba4" />

In summary page click Finish.

<img width="1001" height="790" alt="image" src="https://github.com/user-attachments/assets/67fdb07b-abe3-40c2-abc3-cd6e9b355b0c" />

Click on Finish.

<img width="1005" height="800" alt="image" src="https://github.com/user-attachments/assets/9f4bfe52-ac4a-4e8b-a66c-1026d520a0f7" />

