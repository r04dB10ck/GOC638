# LAB - Always On Availability Groups

**Heslo**: Pa$$w0rd

## DC
- globální bezpečnostní skupina `SQLAGNodes` pro servery SQL; členy jsou `SQLAG1` a `SQLAG2`
```
new-adgroup -groupcategory security -groupscope global -name SQLAGNodes
```
- účet gMSA pro běh SQL Serveru
```
new-adserviceaccount -name gMSASQL02 -samaccountname gMSASQL02 -dnshostname gMSASQL02.gopas.virtual -managedpasswordintervalindays 30 -PrincipalsAllowedToRetrieveManagedPassword SQLAGNodes
```
- účet počítače pro cluster WSFC **WSFC-SQL-AG-01**: zakázat a pro **db-admin** nastavit oprávnění **Full Control**
- účet počítače pro AG listener **SQLAG-LIS-01**: zakázat a nastavit oprávnění pro výše vytvořený účet WSFC

[Prestage cluster Objects](https://learn.microsoft.com/en-us/windows-server/failover-clustering/prestage-cluster-adds)

## SQLAG1
- nainstalovat WSFC a RSAT
```
$servers = ('SQLAG1','SQLAG2')
foreach ($server in $servers) {install-windowsFeature -name RSAT-AD-PowerShell, Failover-Clustering, RSAT-Clustering -computername $server}
```
- vytvořit cluster pomocí clusterové konzole (bez sdíleného úložiště, pouze diskový witness pro quorum nebo file share witness)
- nainstalovat gMSA
```
Install-AdServiceAccount -identity gMSASQL02
Test-AdServiceAccount -identity gMSASQL02
```
- nainstalovat SQL Server jako samostatnou instanci (bez sdíleného úložiště)
```
setup.exe /action=Install /updateenabled=true /updatesource="[path]"
```
- povolit funkci Always On Availability Groups v SQL Server Configuration Manageru nebo PowerShellu
```
Enable-SqlAlwaysOn -ServerInstance SQLAG1 -Force
```
- vytvořit endpoint pro Database Mirroring
```sql
CREATE ENDPOINT [Hadr_endpoint]
    AS TCP (LISTENER_PORT = 5022)
    FOR DATA_MIRRORING (ROLE = ALL, ENCRYPTION = REQUIRED ALGORITHM AES);

ALTER ENDPOINT [Hadr_endpoint] STATE = STARTED;
```
- vytvořit testovací databázi a zazálohovat ji (úplná záloha a záloha logu)
```sql
CREATE DATABASE AGTestDB;
ALTER DATABASE AGTestDB SET RECOVERY FULL;
BACKUP DATABASE AGTestDB TO DISK = 'C:\Backup\AGTestDB.bak' WITH FORMAT;
BACKUP LOG AGTestDB TO DISK = 'C:\Backup\AGTestDB_log.bak';
```

## SQLAG2
- nainstalovat WSFC a RSAT (viz SQLAG1)
- připojit uzel do existujícího clusteru
- nainstalovat gMSA
```
Install-AdServiceAccount -identity gMSASQL02
Test-AdServiceAccount -identity gMSASQL02
```
- nainstalovat SQL Server jako samostatnou instanci
```
setup.exe /action=Install /updateenabled=true /updatesource="[path]"
```
- povolit funkci Always On Availability Groups
```
Enable-SqlAlwaysOn -ServerInstance SQLAG2 -Force
```
- vytvořit endpoint pro Database Mirroring
```sql
CREATE ENDPOINT [Hadr_endpoint]
    AS TCP (LISTENER_PORT = 5022)
    FOR DATA_MIRRORING (ROLE = ALL, ENCRYPTION = REQUIRED ALGORITHM AES);

ALTER ENDPOINT [Hadr_endpoint] STATE = STARTED;
```
- obnovit databázi ze zálohy (NORECOVERY)
```sql
RESTORE DATABASE AGTestDB FROM DISK = 'C:\Backup\AGTestDB.bak' WITH NORECOVERY;
RESTORE LOG AGTestDB FROM DISK = 'C:\Backup\AGTestDB_log.bak' WITH NORECOVERY;
```

## SQL AG konfigurace (na SQLAG1)
- vytvořit Availability Group
```sql
CREATE AVAILABILITY GROUP [AG01]
    WITH (AUTOMATED_BACKUP_PREFERENCE = SECONDARY)
    FOR DATABASE [AGTestDB]
    REPLICA ON
        N'SQLAG1' WITH (
            ENDPOINT_URL = N'TCP://SQLAG1.gopas.virtual:5022',
            FAILOVER_MODE = AUTOMATIC,
            AVAILABILITY_MODE = SYNCHRONOUS_COMMIT,
            BACKUP_PRIORITY = 50,
            SECONDARY_ROLE (ALLOW_CONNECTIONS = NO)),
        N'SQLAG2' WITH (
            ENDPOINT_URL = N'TCP://SQLAG2.gopas.virtual:5022',
            FAILOVER_MODE = AUTOMATIC,
            AVAILABILITY_MODE = SYNCHRONOUS_COMMIT,
            BACKUP_PRIORITY = 50,
            SECONDARY_ROLE (ALLOW_CONNECTIONS = NO));
```
- připojit sekundární repliku na SQLAG2
```sql
ALTER AVAILABILITY GROUP [AG01] JOIN;
ALTER DATABASE [AGTestDB] SET HADR AVAILABILITY GROUP = [AG01];
```
- přidat listener
```sql
ALTER AVAILABILITY GROUP [AG01]
    ADD LISTENER N'SQLAG-LIS-01' (
        WITH IP ((N'[IP adresa]', N'[Maska]')),
        PORT = 1433);
```
- otestovat failover
```sql
-- na primární replice
ALTER AVAILABILITY GROUP [AG01] FAILOVER;
```

[Always On Availability Groups Overview](https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/overview-of-always-on-availability-groups-sql-server?view=sql-server-ver16)

[Create Availability Group](https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/creation-and-configuration-of-availability-groups-sql-server?view=sql-server-ver16)
