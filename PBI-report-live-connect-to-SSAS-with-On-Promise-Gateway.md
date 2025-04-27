PBI AAD account:admin@M365x68797834.onmicrosoft.com with Fabric Pro license


SSAS instance and Power BI On Promise Gateway running on machines as Domain member to Domain xuemeimo1.lab

SSAS named instance: AS\LULUSSAS, Database name:Adventure Works Internet Sales

SSAS admin user account:XUEMEIMO1\SSASAdmin, and effectiveusername=admin@xuemeimo1.lab


Firewall rule to allow inbound request for SSAS machine:
![image](https://github.com/user-attachments/assets/4b98ff6c-a887-4ede-8810-f0e53077d10d)


PBI Desktop run As XUEMEIMO1\SSASAdmin, and sign in with windows authentication type to SSAS:
![image](https://github.com/user-attachments/assets/3bd1bbc3-5586-489e-8330-7f2c243d86e6)

![image](https://github.com/user-attachments/assets/9b8a223d-f1b8-49f4-8c66-05938402bfb3)

![image](https://github.com/user-attachments/assets/7e9ac475-09d3-4d24-99c1-c3693c0a9ed0)

![image](https://github.com/user-attachments/assets/41a45996-7c01-43e8-978c-7c10f78ef096)


Create On Promise Gateway data source connection with windows User account XUEMEIMO1\SSASAdmin:
![image](https://github.com/user-attachments/assets/4ac53cfd-df82-4dd7-a9bd-f349e02e33ab)

Add an EffectiveUserName mapping rule by replacing M365x68797834.onmicrosoft.com with xuemeimo1.lab.

 
![image](https://github.com/user-attachments/assets/5c26eff2-985c-471d-b817-1e260aa33914)

Example for testing with a UPN mapping:

it will send a web request /v2.0/myorg/me/gatewayClusterDatasourcesMapUpn 

![image](https://github.com/user-attachments/assets/1e4940be-94cc-44e4-b281-bfc4e84668b0)

Update the PBI semantical model settings with the OPGW data source connection object just created above.

![image](https://github.com/user-attachments/assets/a0b00e7d-7609-425d-80fe-b66c83557ec6)


Query request handle details(open connection) from gateway logs:

![image](https://github.com/user-attachments/assets/8688efd0-6d8b-4cb9-9bb8-38c53d8ac41c)

PBI Visual render success from service side:
![image](https://github.com/user-attachments/assets/ed6206d2-4daa-4c58-ad1b-6ab3671ebf68)




