[useful blog](https://gigxp.com/report-server-to-server-migration-path/)  

<img width="1118" height="574" alt="image" src="https://github.com/user-attachments/assets/e5e7f1f0-c8a3-49eb-824b-187eae3a7f51" /><br>


<img width="1386" height="621" alt="image" src="https://github.com/user-attachments/assets/63831671-0536-47a7-b88e-ecac5c2bdac4" /><br>

<img width="684" height="575" alt="image" src="https://github.com/user-attachments/assets/6c7ed942-ce47-40ad-9780-c1bc570b9937" /><br>
<img width="1352" height="444" alt="image" src="https://github.com/user-attachments/assets/6f0b7277-9203-4482-8112-9ecf1acf47a5" /><br>
<img width="1372" height="571" alt="image" src="https://github.com/user-attachments/assets/8752a947-b975-435e-be4e-29e947677a3a" /><br>
Troubleshooting Common Migration Issues  

<img width="604" height="205" alt="image" src="https://github.com/user-attachments/assets/c0cafe14-104b-411c-bf85-b6668604a137" /><br>

<img width="518" height="179" alt="image" src="https://github.com/user-attachments/assets/0c68e8e7-fc8d-4dd9-9e7d-3dc72dcd34ce" /><br>

<img width="558" height="184" alt="image" src="https://github.com/user-attachments/assets/00c8e335-2bbd-4728-99ac-e73e3c644b78" /><br>

<img width="582" height="161" alt="image" src="https://github.com/user-attachments/assets/c71aad46-936f-4081-8a51-71790d0e1d1d" /><br>
<img width="681" height="229" alt="image" src="https://github.com/user-attachments/assets/9b7b1c3a-485c-4699-8176-b7e761dca36b" /><br>

[Useful Scripts](https://gigxp.com/report-server-to-server-migration-path/)  

Use these PowerShell and T-SQL scripts to help with your inventory and auditing process.  

PowerShell: Inventory All Reports & Data Sources  
```PowerShell
# Requires ReportingServicesTools module: Install-Module -Name ReportingServicesTools
$ReportServerUri = "http://YourOldServer/ReportServer"
$OutFile = "C:MigrationPBIRS_Inventory.csv"

$session = New-RsRestSession -ReportPortalUri $ReportServerUri
$catalogItems = Get-RsFolderContent -ReportServerUri $ReportServerUri -RsFolder "/" -Recurse

$reportInventory = @()
foreach ($item in $catalogItems) {
    $itemType = $item.TypeName
    $details = ""
    if ($itemType -in @("PowerBIReport", "Report")) {
        try {
            $dataSources = Get-RsDataSource -ReportServerUri $ReportServerUri -RsItem $item.Path
            $dsNames = ($dataSources.DataSource.Name | ForEach-Object { $_ -replace ';', ',' }) -join "; "
            $details = $dsNames
        } catch { $details = "Error fetching data sources" }
    }
    $reportInventory += @{
        Name         = $item.Name
        Path         = $item.Path
        Type         = $itemType
        CreatedBy    = $item.CreatedBy
        CreationDate = $item.CreationDate
        ModifiedBy   = $item.ModifiedBy
        ModifiedDate = $item.ModifiedDate
        DataSources  = $details
    }
}
$reportInventory | Export-Csv -Path $OutFile -NoTypeInformation
Write-Host "Inventory exported to $OutFile"
```

PowerShell: Inventory Power BI Refresh Schedules  
```PowerShell
# Requires ReportingServicesTools module
$ReportServerUri = "http://YourOldServer/ReportServer"
$OutFile = "C:MigrationPBIRS_RefreshSchedules.csv"

$session = New-RsRestSession -ReportPortalUri $ReportServerUri
$pbiReports = Get-RsFolderContent -ReportServerUri $ReportServerUri -RsFolder "/" -Recurse | Where-Object { $_.TypeName -eq "PowerBIReport" }

$refreshPlans = @()
foreach ($report in $pbiReports) {
    try {
        $plans = Get-RsRestCacheRefreshPlan -ReportServerUri $ReportServerUri -Path $report.Path
        if ($null -ne $plans) {
            foreach ($plan in $plans.value) {
                $refreshPlans += @{
                    ReportName   = $report.Name
                    ReportPath   = $report.Path
                    PlanID       = $plan.Id
                    Owner        = $plan.Owner
                    ScheduleDesc = $plan.Description
                    LastRunTime  = $plan.LastRunTime
                    LastStatus   = $plan.LastStatus
                }
            }
        }
    } catch { Write-Warning "Could not get refresh plan for $($report.Path)" }
}
$refreshPlans | Export-Csv -Path $OutFile -NoTypeInformation
Write-Host "Refresh schedule inventory exported to $OutFile"
```

T-SQL: Audit Folder and Item Security  
```T-SQL
-- Run against the ReportServer database
SELECT
    c.Path,
    c.Name AS ItemName,
    CASE c.Type
        WHEN 1 THEN 'Folder'
        WHEN 2 THEN 'Paginated Report'
        WHEN 5 THEN 'Data Source'
        WHEN 7 THEN 'Shared Dataset'
        WHEN 13 THEN 'Power BI Report'
        ELSE 'Other'
    END AS ItemType,
    u.UserName,
    r.RoleName,
    r.Description AS RoleDescription
FROM
    dbo.Catalog c
JOIN
    dbo.PolicyUserRole pur ON c.PolicyID = pur.PolicyID
JOIN
    dbo.Users u ON pur.UserID = u.UserID
JOIN
    dbo.Roles r ON pur.RoleID = r.RoleID
ORDER BY
    c.Path, u.UserName;
```

T-SQL: Audit Paginated Report Subscriptions  
```T-SQL
-- Run against the ReportServer database
SELECT
    c.Name AS ReportName,
    c.Path AS ReportPath,
    s.Description AS SubscriptionDescription,
    s.EventType,
    s.DeliveryExtension,
    u.UserName AS Owner,
    s.LastStatus,
    s.LastRunTime,
    s.Parameters,
    CASE s.DataChanged
        WHEN 1 THEN 'Data-Driven'
        ELSE 'Standard'
    END AS SubscriptionType
FROM
    dbo.Subscriptions s
JOIN
    dbo.Catalog c ON s.Report_OID = c.ItemID
JOIN
    dbo.Users u ON s.OwnerID = u.UserID
ORDER BY
    c.Path, c.Name;
```
