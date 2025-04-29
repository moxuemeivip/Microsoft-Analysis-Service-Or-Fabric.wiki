SSAS administrative operations: backup/restore, synchronize, attach/detach, switch between modes ReadOnly/ReadWrite.

# backup/restore

[Backup and Restore of Analysis Services Databases](https://learn.microsoft.com/en-us/analysis-services/multidimensional-models/backup-and-restore-of-analysis-services-databases?view=asallproducts-allversions)

## --Scenarios

you can **recover **a database and its objects **from a particular point in time**. Backup and restore is also a valid technique for **migrating databases to upgraded servers**, **moving databases between servers**, or **deploying a database to a production server**. For the purposes of data recovery, if you do not already have a backup plan and your **data is valuable**, you should design and implement a plan as soon as possible.

## --Invovled resources

For a full backup that includes **source data**, you have to back up the database which contains detail data. Specifically, if you are using ROLAP or DirectQuery database storage, detail data is stored in an external SQL Server relational database that is distinct from the Analysis Services database. Otherwise, if all objects are tabular or multidimensional, the Analysis Services backup will include **both the metadata and source data**.

## --Prerequisites

You must have **administrative permissions on the Analysis Services instance** or **Full Control (Administrator) permissions on the database** you are backing up.

Restore location must be an Analysis Services instance that is the **same version, or a newer version**, as the instance from which the backup was taken. 

Restore location must be the **same server type**. Tabular databases can only be restored to Analysis Services running in tabular mode. Multidimensional databases require an instance running in multidimensional mode.

## --Step by step instructions

[How to Backup Analysis Services Database in SSMS](https://www.mytechmantra.com/sql-server-analysis-services/how-to-backup-analysis-services-database-in-sql-server-using-sql-server-management-studio/)

![image](https://github.com/user-attachments/assets/ea768582-0347-44f8-853c-e342f42f8882)

![image](https://github.com/user-attachments/assets/e986aa53-bef7-4c4e-a078-3bea1d5190dd)

[How to Automate Backup of Analysis Services Database Using SQL Server Agent Job](https://www.mytechmantra.com/sql-server-analysis-services/how-to-automate-backup-of-analysis-services-database-using-sql-server-agent-job/)

![image](https://github.com/user-attachments/assets/b4cb69a1-e581-4eec-9874-3f77bed95996)

![image](https://github.com/user-attachments/assets/3a2c34b0-b3eb-4259-8170-b7beec1b2523)




