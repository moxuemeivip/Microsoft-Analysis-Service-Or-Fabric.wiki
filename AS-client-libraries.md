[Analysis Services client libraries](https://learn.microsoft.com/en-us/analysis-services/client-libraries?view=azure-analysis-services-current&preserve-view=true)

Analysis Services utilizes **three client libraries**. **ADOMD.NET** and **Analysis Services Management Objects (AMO) **are **managed client libraries**. And Analysis Services OLE DB Provider (**MSOLAP **DLL) is a **native client library**. Typically, all three are installed at the same time.

Microsoft client applications like Power BI Desktop and Excel install all three client libraries and update them when new versions are available. Depending on the version or frequency of updates, some client libraries may not be the latest versions required by Azure Analysis Services and Power BI. The same applies to custom applications or other interfaces such as AsCmd, TOM, ADOMD.NET. These applications require manually or programmatically installing the libraries.

### [Client library types](https://learn.microsoft.com/en-us/analysis-services/client-libraries?view=azure-analysis-services-current&preserve-view=true#client-library-types)

**MSOLAP**

Analysis Services OLE DB Provider (MSOLAP) is the **native client library** for Analysis Services database connections. It's used indirectly by both ADOMD.NET and AMO, delegating connection requests to the data provider. It must be installed on computers used to access Analysis Services data.OLE DB providers are often specified in connection strings. refer to the OLE DB Provider: MSOLAP.<version>.dll.

**AMO**

AMO is a **managed client library** used **for server administration and data definition.** It's installed and used by tools and client applications. For example, SQL Server Management Studio (SSMS) uses AMO to connect to Analysis Services. Both Visual Studio and SSMS use AMO to connect to an Analysis Services instance.

**ADOMD**

ADOMD.NET is a **managed data client library** used **for querying Analysis Services data**. It's installed and used by tools and client applications.


### Check installed versions

Right-click xxx.dll > Properties > Details. Check the Product version property. 

**OLEDDB (MSOLAP)**

-->C:\Program Files\Microsoft Analysis Services\AS OLEDB\msolap.dll

**AMO**

-->C:\Windows\Microsoft.NET\assembly\GAC_MSIL\Microsoft.AnalysisServices\Microsoft.AnalysisServices.dll

**ADOMD**

-->C:\Windows\Microsoft.NET\assembly\GAC_MSIL\Microsoft.AnalysisServices.AdomdClient\Microsoft.AnalysisServices.AdomdClient.dll

[To download and update](https://learn.microsoft.com/en-us/analysis-services/client-libraries?view=azure-analysis-services-current&preserve-view=true#to-download-and-update)
