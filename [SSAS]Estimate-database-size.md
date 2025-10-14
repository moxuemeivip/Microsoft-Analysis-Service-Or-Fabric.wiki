Named SSAS instance AS\LULUSSAS, from SSMS we can get this instance running with two databases:

![image](https://github.com/user-attachments/assets/7fc08929-3c1f-4d94-a61f-31a3358e140b)

![image](https://github.com/user-attachments/assets/a7173eeb-9095-4415-ad65-caa8960eb12e)

SSMS Estimated Size:

![image](https://github.com/user-attachments/assets/7283d044-6c51-42f9-adfd-b78c5275e8a8)

We can find the db file from this directory:

C:\Program Files\Microsoft SQL Server\MSAS16.LULUSSAS\OLAP\Data

![image](https://github.com/user-attachments/assets/72e23470-3ddf-4574-8ce3-35b8335416ae)

C:\Program Files\Microsoft SQL Server\MSAS16.LULUSSAS\OLAP\Data\Adventure Works Internet Sales Model.2.db

File Size on disk:

![image](https://github.com/user-attachments/assets/a972b697-2fdf-4958-b0a4-7302488515ec)

Run following windows command to get detailed file sturcture and export the result to a file with name olap_data_202504.txt:
1. Run command prompt as admin
1. Go to the db folder by cd C:\Program Files\Microsoft SQL Server\MSAS16.LULUSSAS\OLAP\Data\Adventure Works Internet Sales Model.2.db
1. run dir /s >olap_data_202504.txt
![image](https://github.com/user-attachments/assets/dc11ab86-e7ed-46a5-9463-f63e975596a2)

![image](https://github.com/user-attachments/assets/2d680e7e-08fa-4465-ae29-97f73bc07166)

![image](https://github.com/user-attachments/assets/b1125c0b-7e25-40a9-85d5-c7120201012a)










