# 🧱 LAB - Always On Failover Cluster Instance

> **Cil:** sestavit dvouuzlovou SQL Server Failover Cluster Instance (FCI), overit WSFC, sdilene uloziste, quorum, pripojeni klienta a planovany failover.

> **Heslo pro lab:** `Pa$$w0rd`

## 🗺️ Topologie a konvence

| Nazev | Ucel | Ukazkova hodnota |
|---|---|---|
| `DC` | DC, DNS, emulace iSCSI SAN a file share witness | doplni instruktor |
| `DATA` | emulace iSCSI SAN a file share witness | doplni instruktor |
| `SQLFCI1` | prvni uzel WSFC a SQL FCI | doplni instruktor |
| `SQLFCI2` | druhy uzel WSFC a SQL FCI | doplni instruktor |
| `WSFC-SQL-FCI` | cluster name object (CNO) | `10.0.0.40` |
| `SQLFCI` | virtualni jmeno SQL instance (VCO) | `10.0.0.41` |
| `gMSASQL01$` | ucet sluzeb SQL Serveru | `GOPAS\gMSASQL01$` |
| `SQLNodes` | skupina opravnenych pocitacu pro ziskani gMSA hesla | `SQLFCI1`, `SQLFCI2` |

Pred zahajenim laboratore zkontrolujte a zapiste vsechny skutecne adresy, DNS sufix, domain NetBIOS name a verzi SQL Serveru. Hodnoty v prikladech nejsou rezervovane IP adresy pro vsechny ucty labu - podle potreby je nahradte.

### Navrh uloziste

| Disk | Velikost | Pismeno | Format | Pouziti |
|---|---:|---:|---|---|
| `SQLFCI-Data.vhdx` | 100 GB | `S:` | NTFS, 64 KB allocation unit | databazove soubory |
| `SQLFCI-Log.vhdx` | 40 GB | `T:` | NTFS, 64 KB allocation unit | transakcni logy |

TempDB ulozte lokalne na oba uzly do shodneho adresare, napr. `C:\SQLTemp`. Vysledny FCI bude vlastnit sdilene disky `S:` a `T:` vzdy jen na jednom aktivnim uzlu. Witness disk zde nepouzivejte; pro dvouuzlovy lab je pripraven file share witness.

> **Dulezite:** iSCSI target na domemovem radici je pouze zjednoduseni pro lab. V produkci se DC, storage a cluster nepropojuji timto zpusobem.

## 🔐 1. Priprava Active Directory

Pracujte na `DC` v zvysenem PowerShellu a upravte `GOPAS` na skutecnou domenu.

1. Vytvorte globalni security group `SQLNodes` a pridejte oba uzly:
```powershell
New-ADGroup -Name 'SQLNodes' -GroupCategory Security -GroupScope Global
Add-ADGroupMember -Identity 'SQLNodes' -Members 'SQLFCI1$', 'SQLFCI2$'
```

2. Vytvorte gMSA pro sluzbu SQL Serveru. Ucet `gMSASQL01$` muze ziskat oba cleny skupiny `SQLNodes`:
```powershell
New-ADServiceAccount `
    -Name 'gMSASQL01' `
    -SamAccountName 'gMSASQL01' `
    -DNSHostName 'gMSASQL01.gopas.virtual' `
    -ManagedPasswordIntervalInDays 30 `
    -PrincipalsAllowedToRetrieveManagedPassword 'SQLNodes'
```

Pokud domena jeste nema KDS root key, vytvori ho spravce domenu podle pravidel sveho laboratoriho prostredi. Zmena se nemusi projevit okamzite. Ve zcela nove domene je treba pouzit dokumentovany postup a pockat na jeho replikaci; `-EffectiveImmediately` pouzivejte jen v izolovanem labu.

3. Prestazte computer object `WSFC-SQL-FCI` (disabled) a udelejte ucet instalatora `db-admin` jeho spravcem ve smyslu prav, ktera si vytvori CNO.

4. Prestazte computer object `SQLFCI` (disabled). Nastavte na nem ucet clusteru `WSFC-SQL-FCI$` s opravnenim spravovat SQL virtualni computer object.

5. Osetrete DNS rezervace a zachovejte jedinecnost obou virtualnich IP adres. IP adresu CNO pouzije WSFC a IP adresu VCO ziska virtualni SQL cluster role.

Overeni:
```powershell
Get-ADGroupMember -Identity 'SQLNodes'
Get-ADServiceAccount -Identity 'gMSASQL01'
Get-ADComputer -Identity 'WSFC-SQL-FCI'
Get-ADComputer -Identity 'SQLFCI'
```

Postup a vysvetleni cluster objektu najdete v dokumentu [Prestage cluster Objects](https://learn.microsoft.com/en-us/windows-server/failover-clustering/prestage-cluster-adds). Ucty SQL Serveru popisuje [SQL Account Overview](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-windows-service-accounts-and-permissions?view=sql-server-ver16).

## 💾 2. Priprava iSCSI SAN na DATA

### 2.1 Instalace iSCSI Target role

```powershell
Install-WindowsFeature FS-iSCSITarget-Server -IncludeManagementTools
```

Vytvorte samostatny adresar mimo systemove volume:
```powershell
New-Item -ItemType Directory -Path 'D:\iSCSIDisks'
```

V **Server Manager -> File and Storage Services -> iSCSI** lze vytvorit virtualni disky pomoci **Tasks -> New iSCSI Virtual Disk**. V PowerShellu vytvorte dva disky a jeden target:
```powershell
New-IscsiVirtualDisk `
    -Path 'D:\iSCSIDisks\SQLFCI-Data.vhdx' `
    -SizeBytes 100GB -UseFixed

New-IscsiVirtualDisk `
    -Path 'D:\iSCSIDisks\SQLFCI-Log.vhdx' `
    -SizeBytes 40GB -UseFixed

New-IscsiServerTarget -TargetName 'SQLFCI-Target' `
    -InitiatorIds @(
        'IPAddress:<IP_SQLFCI1>',
        'IPAddress:<IP_SQLFCI2>'
    )

Add-IscsiVirtualDiskTargetMapping `
    -TargetName 'SQLFCI-Target' `
    -Path 'D:\iSCSIDisks\SQLFCI-Data.vhdx' `
    -Lun 0

Add-IscsiVirtualDiskTargetMapping `
    -TargetName 'SQLFCI-Target' `
    -Path 'D:\iSCSIDisks\SQLFCI-Log.vhdx' `
    -Lun 1
```

Pokud chcete omezit target pomoci IQN misto zdrojove IP, nejdriv spustte kroky pro iniciatory nize, zjistete jejich IQN prikazem `Get-InitiatorPort` a pridejte hodnoty `IQN:<iqn>` do targetu. Nepovolujte pristup `Any` iniciatorum.

Overeni:
```powershell
Get-IscsiVirtualDisk
Get-IscsiServerTarget -TargetName 'SQLFCI-Target' | Format-List *
Get-NetFirewallRule -DisplayGroup 'iSCSI*' |
    Select-Object DisplayName, Enabled, Direction, Action
```

Soubory VHDX nesmite na `DATA` pripojit pomoci Disk Management nebo `Mount-VHD`; spravuje je vyhradne iSCSI Target Server. Porty 3260/TCP pro iSCSI a prislusne pravidla firewallu musi byt dostupne z obou uzlu.

## 🧩 3. Priprava obou uzlu

Na serverech `SQLFCI1` i `SQLFCI2` spustte:
```powershell
Install-WindowsFeature `
    Failover-Clustering, `
    Multipath-IO, `
    RSAT-Clustering, `
    RSAT-Clustering-PowerShell, `
    RSAT-AD-PowerShell `
    -IncludeManagementTools

Set-Service -Name 'MSiSCSI' -StartupType Automatic
Start-Service -Name 'MSiSCSI'
```

Restartujte oba uzly po instalaci roli, pak pred dalsimi kroky overte cas, DNS a vzajemnou komunikaci:
```powershell
Get-Service -Name 'MSiSCSI'
Resolve-DnsName 'DATA'
Test-NetConnection -ComputerName 'DATA' -Port 3260
```

### 3.1 Pripojeni iniciatoru k targetu

Na kazdem uzlu vytvorte persistentni pripojeni. Pro jednu cestu k SAN:
```powershell
$portal = New-IscsiTargetPortal -TargetPortalAddress 'DATA'
$target = Get-IscsiTarget |
    Where-Object NodeAddress -Match 'SQLFCI-Target'

Connect-IscsiTarget `
    -NodeAddress $target.NodeAddress `
    -IsPersistent $true `
    -TargetPortalAddress 'DATA'
```

Pri jednom fyzickem sitiovem propojeni nelze overovat MPIO redundanci. Pokud ma lab druhou nezavislou storage sit a druhy target portal, povolte v Server Manageru **MPIO -> Discover Multi-Paths -> Add support for iSCSI devices**, restartujte uzly a pri pripojeni pouzijte kazdou cestu s `-IsMultipathEnabled $true`. Pro kazdy LUN overte v `mpclaim -s -d` vice cest.

Na obou uzlech musi byt viditelne stejne LUNy:
```powershell
Get-IscsiSession
Get-InitiatorPort
Get-Disk | Where-Object BusType -eq 'iSCSI'
```

### 3.2 Inicializace disku

Nize uvedene kroky provedte **jen na `SQLFCI1`**, pouze jednou. Zaznamenejte cisla disku z `Get-Disk` a prekontrolujte, ze nejde o lokalni systemovy disk.

```powershell
Get-Disk | Sort-Object Number | Format-Table Number, FriendlyName, BusType, Size, PartitionStyle
```

Pro kazdy z obou iSCSI disku:
```powershell
Initialize-Disk -Number <DATA_DISK_NUMBER> -PartitionStyle GPT
New-Partition -DiskNumber <DATA_DISK_NUMBER> `
    -UseMaximumSize -DriveLetter S |
    Format-Volume `
        -FileSystem NTFS `
        -AllocationUnitSize 65536 `
        -NewFileSystemLabel 'SQLFCI-Data' `
        -Confirm:$false

Initialize-Disk -Number <LOG_DISK_NUMBER> -PartitionStyle GPT
New-Partition -DiskNumber <LOG_DISK_NUMBER> `
    -UseMaximumSize -DriveLetter T |
    Format-Volume `
        -FileSystem NTFS `
        -AllocationUnitSize 65536 `
        -NewFileSystemLabel 'SQLFCI-Log' `
        -Confirm:$false
```

Na `SQLFCI2` disk znovu neinicializujte ani neformatujte. Overte, ze se stejne LUNy zobrazuji, ale drive letters zde pristupte az po presunu cluster role, pokud si je Windows nepriradi automaticky. Drive letters `S:` a `T:` musi oznacit stejne fyzicke LUNy na obou uzlech.

## ✅ 4. Validace a vytvoreni WSFC

Pred vytvorenim clusteru spustte z `SQLFCI1` validaci cele konfigurace. U sdileneho uloziste je test storage povinny:
```powershell
New-Item -ItemType Directory -Path 'C:\ClusterReports' -Force
Test-Cluster -Node 'SQLFCI1', 'SQLFCI2' `
    -ReportName 'C:\ClusterReports\FCI-before'
```

Otevrete vytvoreny HTML report. Chyby odstrante; varovani rozumove vyhodnotte podle toho, jaka cast prostredi je laboratorni. Neuplne vynechani testu storage pri instalaci FCI neni vhodna alternativni cesta.

Vytvorte cluster bez automatickeho pridani disku:
```powershell
New-Cluster `
    -Name 'WSFC-SQL-FCI' `
    -Node 'SQLFCI1', 'SQLFCI2' `
    -StaticAddress '<WSFC_CLUSTER_IP>' `
    -NoStorage

Get-ClusterAvailableDisk | Add-ClusterDisk
Get-ClusterResource | Where-Object ResourceType -eq 'Physical Disk'
```

Disky musi byt po tomto kroku v clusteru jako `Physical Disk`, nikoli jako Cluster Shared Volume (CSV). CSV se pro klasickou SQL Server FCI v tomto labu nepouziva.

## ⚖️ 5. File share witness a quorum

Pro dvouuzlovy cluster je treti hlas potreba, aby uzly po ztrate spojeni nemohly kazdy prevzit vlastnictvi. V tomto labu pouzijte SMB file share witness na serveru `DATA`.

Na `DATA`:
```powershell
New-Item -ItemType Directory -Path 'C:\WSFCWitness'
New-SmbShare -Name 'WSFCWitness' -Path 'C:\WSFCWitness' `
    -FullAccess 'GOPAS\WSFC-SQL-FCI$'

icacls 'C:\WSFCWitness' /grant 'GOPAS\WSFC-SQL-FCI$:(OI)(CI)F'
```

Na aktivnim uzlu:
```powershell
Test-Path '\\DATA\WSFCWitness'
Set-ClusterQuorum `
    -Cluster 'WSFC-SQL-FCI' `
    -FileShareWitness '\\DATA\WSFCWitness'

Get-ClusterQuorum -Cluster 'WSFC-SQL-FCI'
Get-ClusterNode -Cluster 'WSFC-SQL-FCI' |
    Select-Object Name, State, NodeWeight, DynamicWeight
```

Ocekavany vysledek je `NodeAndFileShareMajority`. CNO musi mit pristup jak ke share, tak k NTFS pravum. Disk witness nepouzivejte soucasne s file share witness.

## 🛠️ 6. Instalace SQL Server FCI

### 6.1 Priprava gMSA na obou uzlech

Na `SQLFCI1` i `SQLFCI2`:
```powershell
Install-ADServiceAccount -Identity 'gMSASQL01'
Test-ADServiceAccount -Identity 'gMSASQL01'
```

Na kazdem uzlu vytvorte identickou lokalni cestu pro TempDB a opravneni pro `GOPAS\gMSASQL01$`:
```powershell
New-Item -ItemType Directory -Path 'C:\SQLTemp' -Force
icacls 'C:\SQLTemp' /grant 'GOPAS\gMSASQL01$:(OI)(CI)F'
```

Instalacni medium a aktualizace zkopirujte na oba uzly nebo je zajistete ze stejneho cileneho zdroje. Uvolnete volnou IP adresu a DNS jmeno pro VCO `SQLFCI`.

### 6.2 Prvni uzel

Na `SQLFCI1` spustte SQL Server Setup jako administrator a zvolte **New SQL Server failover cluster installation**. Nastavte:

- `gMSASQL01$` pro Database Engine,
- jeden vybrany cluster network name a rezervovanou VCO IP,
- `S:\Data` pro uzivatelske databaze,
- `T:\Log` pro logy,
- lokalni `C:\SQLTemp` pro data i log TempDB,
- shodne pismeno a lokalni cestu na vsech budoucich uzlech,
- oba sdilene `Physical Disk` prostredky v roli SQL Serveru,
- mixed mode pouze pokud jej lab vyzaduje; jinak preferujte Windows authentication.

Priklad prikazove radky vyzaduje doplneni parametru odpovidajicich verzi instalatoru a skutecne IP adrese:
```powershell
.\setup.exe /Action=InstallFailoverCluster `
    /IAcceptSQLServerLicenseTerms `
    /UpdateEnabled=True `
    /UpdateSource='C:\SQLSetup\Updates' `
    /InstanceName=MSSQLSERVER `
    /SQLSVCACCOUNT='GOPAS\gMSASQL01$' `
    /AGTSVCACCOUNT='GOPAS\gMSASQL01$' `
    /SQLSYSADMINACCOUNTS='GOPAS\db-admin' `
    /FAILOVERCLUSTERGROUP='SQL Server (MSSQLSERVER)' `
    /FAILOVERCLUSTERIPADDRESS='<SQL_FCI_IP>' `
    /FAILOVERCLUSTERNETWORKNAME='SQLFCI' `
    /FAILOVERCLUSTERDISKS='Cluster Disk 1;Cluster Disk 2' `
    /SQLUSERDBDIR='S:\Data' `
    /SQLUSERDBLOGDIR='T:\Log' `
    /SQLTEMPDBDIR='C:\SQLTemp' `
    /SQLTEMPDBLOGDIR='C:\SQLTemp'
```

Pred spustenim nahradte nazvy cluster disku skutecnymi hodnotami. Prikazovy radek nejde bez upravy pouzit v jinem prostredi; parametry pro SQL Server Agent a verzi instalatoru overte prave pro pouzity medii build.

### 6.3 Pridani druheho uzlu

Na `SQLFCI2` spustte **Add node to a SQL Server failover cluster** a vyberte existujici instanci z `SQLFCI1`. Je-li prikazova radka pozadovana, prilozte instalacnimu buildu odpovidajici parametry:
```powershell
.\setup.exe /Action=AddNode `
    /IAcceptSQLServerLicenseTerms `
    /UpdateEnabled=True `
    /UpdateSource='C:\SQLSetup\Updates' `
    /InstanceName=MSSQLSERVER `
    /SQLSVCACCOUNT='GOPAS\gMSASQL01$' `
    /AGTSVCACCOUNT='GOPAS\gMSASQL01$'
```

### 6.4 Pouziti lokalni TempDB

Pokud instalace zvolila jinou cestu TempDB, sjednotte ji na `C:\SQLTemp` pomoci system catalogu. TSQL meni metadata; soubory se po restartu SQL Serveru vytvori v novem umisteni:
```sql
SELECT name, physical_name
FROM sys.master_files
WHERE database_id = DB_ID('tempdb');

ALTER DATABASE tempdb
    MODIFY FILE (NAME = tempdev, FILENAME = 'C:\SQLTemp\tempdb.mdf');

ALTER DATABASE tempdb
    MODIFY FILE (NAME = templog, FILENAME = 'C:\SQLTemp\templog.ldf');
```

Adresar `C:\SQLTemp` musi mit stejnou cestu a opravneni na obou uzlech. Neumistujte TempDB na sdileny disk FCI.

[Presun systemovych databazi](https://learn.microsoft.com/en-us/sql/relational-databases/databases/move-system-databases?view=sql-server-ver16)

## 🔎 7. Overeni po instalaci

### 7.1 WSFC a SQL resource

```powershell
Get-Cluster -Name 'WSFC-SQL-FCI'
Get-ClusterNode -Cluster 'WSFC-SQL-FCI'
Get-ClusterGroup -Cluster 'WSFC-SQL-FCI'
Get-ClusterResource -Cluster 'WSFC-SQL-FCI' |
    Select-Object Name, ResourceType, State, OwnerGroup, OwnerNode
Get-ClusterResourceDependency -Resource 'SQL Server (MSSQLSERVER)'
Get-ClusterQuorum -Cluster 'WSFC-SQL-FCI'
Get-IscsiSession
```

Ocekavany stav:

- oba uzly jsou `Up`,
- vsechny SQL Server a Physical Disk resources jsou `Online`,
- SQL network name a SQL IP resource patri stejne roli jako SQL Server,
- sdilene diskove resources jsou zavislosti databazoveho stroje tam, kde je SQL pozaduje,
- `SQLFCI` se resolvuje na SQL FCI IP a pripojeni smeruje k aktivnimu uzlu.

### 7.2 Pripojeni a vlastnosti databaze

Z klienta pripojte vsechno zarizeni pres `SQLFCI`, nikoli pres `SQLFCI1` nebo `SQLFCI2`:
```powershell
Resolve-DnsName 'SQLFCI'
Test-NetConnection -ComputerName 'SQLFCI' -Port 1433
sqlcmd -S 'SQLFCI' -E -Q 'SELECT @@SERVERNAME, SERVERPROPERTY(''ComputerNamePhysicalNetBIOS'');'
```

Vytvorte databazi na sdilenem disku a overte umisteni:
```sql
CREATE DATABASE FciHealthCheck;
GO
SELECT name, physical_name
FROM FciHealthCheck.sys.database_files;
GO
```

### 7.3 Kerberos a restart testu

Overte SPN gMSA i skutecne pripojeni:
```powershell
setspn -L 'gMSASQL01'
```

Na session pripojenem pres `SQLFCI`:
```sql
SELECT auth_scheme
FROM sys.dm_exec_connections
WHERE session_id = @@SPID;
```

Overte, ze SQL Server Setup nebo Kerberos Configuration Manager vytvoril SPN pro DNS jmeno i FQDN VCO. Pro automatickou registraci SPN muze gMSA potrebovat opravneni `Validated write to service principal name` na svem vlastnim computer/service account objektu; konkretni delegaci nastavte podle pravidel domeny.

## 🔁 8. Planovany failover

Planovany failover je nutny soucasti zakladniho overeni instalace.

1. Zaznamenejte aktivni uzel:
```powershell
Get-ClusterGroup -Name 'SQL Server (MSSQLSERVER)' |
    Select-Object Name, OwnerNode, State
```

2. Presunte SQL roli na druhy uzel z administracni session:
```powershell
Move-ClusterGroup -Name 'SQL Server (MSSQLSERVER)' -Node 'SQLFCI2'
```

3. Pockejte na stav `Online`, pote z klienta znovu pripojte `SQLFCI` a zkontrolujte:
```sql
SELECT SERVERPROPERTY('ComputerNamePhysicalNetBIOS') AS ActiveNode;
SELECT name, state_desc
FROM sys.databases
WHERE name = 'FciHealthCheck';
```

4. Zkuste zapis a cteni testovaci tabulky. Overte, ze `@@SERVERNAME` zustava virtualni jmeno instance, zatimco fyzicky uzel se zmeni na `SQLFCI2`.

5. Presunte roli zpet a znovu zopakujte kontrolu:
```powershell
Move-ClusterGroup -Name 'SQL Server (MSSQLSERVER)' -Node 'SQLFCI1'
Get-ClusterGroup -Name 'SQL Server (MSSQLSERVER)'
```

6. Zaznamenejte dobu preruseni a udalosti z Windows Cluster, System a SQL Server error logu. Povolene chvili preruseni je pri FCI normalni; klient musi znovu otevrit spojeni a nesmi byt natrvalo napojen na fyzicky node.

## 🩺 9. Rolling update

- Patchujte vzdy pasivni uzel a az po restartu aktivni uzel.
- Pred presunem zkontrolujte `Get-ClusterGroup` a `Get-ClusterResource`.
- Presunte roli na aktualizovany uzel a zopakujte kontrolu pripojeni.
- Patchujte druhy uzel az po overeni dostupnosti SQL FCI.
- Po instalaci CU overte `SERVERPROPERTY('ProductVersion')` na aktivni instanci i stav obou cluster nodu.

Prakticka posloupnost je tedy: **patch pasivni -> restart pasivni -> otestovat uzel -> failover -> patch byvaly aktivni -> test -> pripadny failback**.

# LAB - Always On Availability Groups

**Heslo**: Pa$$w0rd

## DC
- skupina Global/Security pro SQL Servery SQLAGNodes, cleny jsou SQLAG1 a SQLAG2
```
new-adgroup -groupcategory security -groupscope global -name SQLAGNodes
```
- ucet pro beh SQL Serveru gMSA
```
new-adserviceaccount -name gMSASQL02 -samaccountname gMSASQL02 -dnshostname gMSASQL02.gopas.virtual -managedpasswordintervalindays 30 -PrincipalsAllowedToRetrieveManagedPassword SQLAGNodes
```
- computer account pro WSFC cluster **WSFC-SQL-AG-01**, opravneni pro **db-admin** nastavit na **full control**, disabled
- computer account pro AG listener **SQLAG-LIS-01**, opravneni pro vyse vytvoreny ucet WSFC, disabled

[Prestage cluster Objects](https://learn.microsoft.com/en-us/windows-server/failover-clustering/prestage-cluster-adds)

## SQLAG1
- install WSFC a RSAT
```
$servers = ('SQLAG1','SQLAG2')
foreach ($server in $servers) {install-windowsFeature -name RSAT-AD-PowerShell, Failover-Clustering, RSAT-Clustering -computername $server}
```
- vytvorit cluster pomoci cluster konzole (bez sdileneho uloziste, pouze quorum disk nebo file share witness)
- install gMSA
```
Install-AdServiceAccount -identity gMSASQL02
Test-AdServiceAccount -identity gMSASQL02
```
- instalace SQL Serveru jako standalone instance (zadna sdilena storage)
```
setup.exe /action=Install /updateenabled=true /updatesource="[path]"
```
- povolit funkci Always On Availability Groups v SQL Server Configuration Manager nebo PowerShell
```
Enable-SqlAlwaysOn -ServerInstance SQLAG1 -Force
```
- vytvorit endpoint pro Database Mirroring
```sql
CREATE ENDPOINT [Hadr_endpoint]
    AS TCP (LISTENER_PORT = 5022)
    FOR DATA_MIRRORING (ROLE = ALL, ENCRYPTION = REQUIRED ALGORITHM AES);

ALTER ENDPOINT [Hadr_endpoint] STATE = STARTED;
```
- vytvorit testovaci databazi a zazalohovat ji (plny backup + log backup)
```sql
CREATE DATABASE AGTestDB;
ALTER DATABASE AGTestDB SET RECOVERY FULL;
BACKUP DATABASE AGTestDB TO DISK = 'C:\Backup\AGTestDB.bak' WITH FORMAT;
BACKUP LOG AGTestDB TO DISK = 'C:\Backup\AGTestDB_log.bak';
```

## SQLAG2
- install WSFC a RSAT (viz SQLAG1)
- pripojit node do existujiciho clusteru
- install gMSA
```
Install-AdServiceAccount -identity gMSASQL02
Test-AdServiceAccount -identity gMSASQL02
```
- instalace SQL Serveru jako standalone instance
```
setup.exe /action=Install /updateenabled=true /updatesource="[path]"
```
- povolit funkci Always On Availability Groups
```
Enable-SqlAlwaysOn -ServerInstance SQLAG2 -Force
```
- vytvorit endpoint pro Database Mirroring
```sql
CREATE ENDPOINT [Hadr_endpoint]
    AS TCP (LISTENER_PORT = 5022)
    FOR DATA_MIRRORING (ROLE = ALL, ENCRYPTION = REQUIRED ALGORITHM AES);

ALTER ENDPOINT [Hadr_endpoint] STATE = STARTED;
```
- obnovit databazi ze zalohy (NORECOVERY)
```sql
RESTORE DATABASE AGTestDB FROM DISK = 'C:\Backup\AGTestDB.bak' WITH NORECOVERY;
RESTORE LOG AGTestDB FROM DISK = 'C:\Backup\AGTestDB_log.bak' WITH NORECOVERY;
```

## SQL AG konfigurace (na SQLAG1)
- vytvorit Availability Group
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
- pripojit sekundarni repliku na SQLAG2
```sql
ALTER AVAILABILITY GROUP [AG01] JOIN;
ALTER DATABASE [AGTestDB] SET HADR AVAILABILITY GROUP = [AG01];
```
- pridat listener
```sql
ALTER AVAILABILITY GROUP [AG01]
    ADD LISTENER N'SQLAG-LIS-01' (
        WITH IP ((N'[IP adresa]', N'[Maska]')),
        PORT = 1433);
```
- otestovat failover
```sql
-- na primarni replike
ALTER AVAILABILITY GROUP [AG01] FAILOVER;
```

[Always On Availability Groups Overview](https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/overview-of-always-on-availability-groups-sql-server?view=sql-server-ver16)

[Create Availability Group](https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/creation-and-configuration-of-availability-groups-sql-server?view=sql-server-ver16)
