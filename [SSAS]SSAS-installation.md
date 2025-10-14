[# download SQL Server for Developer](https://www.microsoft.com/en-us/sql-server/sql-server-downloads).

[# Install SQL Server Analysis Services](https://learn.microsoft.com/en-us/analysis-services/instances/install-windows/install-analysis-services?view=asallproducts-allversions)

Select the following features during the installation:

· Database Engine Services

· Analysis Services

· SQL Server Data Tools

· Management Tools


![image](https://github.com/user-attachments/assets/90a043d7-10ef-4cda-845b-3db83bcf37a3)


![image](https://github.com/user-attachments/assets/d33ad48c-e41f-4fc1-b2ed-d97b3369936e)


![image](https://github.com/user-attachments/assets/f863d125-beba-4cef-b3c4-4d5139777712)


[# Post-install Configuration (Analysis Services)](https://learn.microsoft.com/en-us/analysis-services/instances/post-install-configuration-analysis-services?view=asallproducts-allversions)

**How to check for a installed SSAS is default or named instance?**

Using SQL Server Configuration Manager:
1.	Open SQL Server Configuration Manager:
* Go to Start > All Programs > SQL Server > Configuration Tools > SQL Server Configuration Manager.
2.	Check the Instance Name:
* In the Configuration Manager, look for the SQL Server Analysis Services entry.
* If the entry has (MSSQLSERVER) after it, it is the default instance.
* If there is a different name in brackets, it is a named instance.
![image](https://github.com/user-attachments/assets/d03c876b-d763-4932-a72a-188e5cdd12a1)
 

Using SQL Server Management Studio (SSMS):
1.	Open SSMS:
* Connect to the Database Engine.
2.	Browse for Instances:
* In the Connect to Server dialog, click on the Server name dropdown and select "Browse for more".
* Under the Local Servers tab or Network Servers tab, you will see the list of SQL instances.
* If an instance does not have a backslash (\), it is the default instance. All others are named instances

**How to check the SSAS instance listening port?**

Open Command Prompt, Run the following command to find the port number:

`netstat -ano | findstr <PID>
`

Replace <PID> with the Process ID of your Analysis Services instance, which you can find in Task Manager or SQL Server Configuration Manager.
![image](https://github.com/user-attachments/assets/6661fe45-9bf5-4ffe-a4c3-e5a24069667c)

[Configure Windows Firewall access](https://learn.microsoft.com/en-us/analysis-services/instances/configure-the-windows-firewall-to-allow-analysis-services-access?view=asallproducts-allversions)

![image](https://github.com/user-attachments/assets/c77091ed-e4df-4897-9c2f-c651a7e6f4e7)




