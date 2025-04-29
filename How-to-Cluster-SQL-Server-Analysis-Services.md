# Two Types of High Availability
Windows Server Failover Cluster (**WSFC**) and the built-in Windows load balancing feature called Network Load Balancing (**NLB**)

An NLB cluster is essentially the front end to a number of SSAS instances and distributes incoming requests to those instances. 

In the event of a problem on the node that owns the Role, the Role and all of its resources will fail over to another node in the WSFC. Should failover occur, the connectivity information of the SSAS instance will remain the same regardless of the node it is running on. Since SSAS goes through a stop on the old node and a start on another – just like shutting down and restarting a standalone server – there will be an impact on the end user. 
![image](https://github.com/user-attachments/assets/7209ade5-7cad-4c2a-bd9e-df78efcc98a5)


**NLB: has load balance is the best practice**

**WSFC:no load balancing**




# How to Cluster SQL Server Analysis Services

Here's [Microsoft White Paper](https://learn.microsoft.com/en-us/previous-versions/sql/sql-server-2012/dn736073(v=msdn.10)) with a Word Document about how to install high availablility SSAS on Windows Server failover cluster (WSFC).

<img width="666" alt="image" src="https://github.com/user-attachments/assets/5cce7521-0660-452c-adf7-56562f18a9e8" />


## PowerShell commands to get Failover cluster info(WSFC)
Get-ClusterGroup 
Get-ClusterGroup “GroupName” | Get-Cluster Resource
![image](https://github.com/user-attachments/assets/df8d9607-1942-43df-b375-51fa68f05a7d)

## Connect to SSAS failover cluster
from another computer that will access the instance to ensure that it can be connected to from outside the cluster.

![image](https://github.com/user-attachments/assets/aa290f87-d00e-4f97-a6ac-0ee28d06baed)

!!!Remember to open TCP 2383 in the firewall before connecting from a remote computer.

![image](https://github.com/user-attachments/assets/4a0c6deb-b6d8-459c-afd4-e27385b0b49e)

## SSDT deploy
![image](https://github.com/user-attachments/assets/9066ee3c-7253-4ac0-87a1-d0490c31ac33)

## What can be change and what cannot
![image](https://github.com/user-attachments/assets/adb0499b-92b9-41e8-9457-ab1b50d1b6ba)















