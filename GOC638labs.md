# 🧱 LAB 01 - Always On Failover Cluster Instance

> **Cíl:** sestavit dvouuzlovou SQL Server Failover Cluster Instance (FCI), ověřit WSFC, sdílené úložiště, quorum, připojení klienta a plánovaný failover.

> **Heslo pro lab:** `Pa$$w0rd`

## 🗺️ Topologie a konvence

| Název | Účel | Ukázková hodnota |
|---|---|---|
| `DC` | DC, DNS, emulace iSCSI SAN a file share witness | doplní instruktor |
| `DATA` | emulace iSCSI SAN a file share witness | doplní instruktor |
| `SQLFCI1` | první uzel WSFC a SQL FCI | doplní instruktor |
| `SQLFCI2` | druhý uzel WSFC a SQL FCI | doplní instruktor |
| `WSFC-SQL-FCI` | cluster name object (CNO) | `10.0.0.40` |
| `SQLFCI` | virtuální jméno SQL instance (VCO) | `10.0.0.41` |
| `gMSASQL01$` | účet služeb SQL Serveru | `GOPAS\gMSASQL01$` |
| `SQLNodes` | skupina počítačů oprávněných získat heslo gMSA | `SQLFCI1`, `SQLFCI2` |

Před zahájením labu zkontrolujte a zapište všechny skutečné adresy, DNS příponu, název domény NetBIOS a verzi SQL Serveru. IP adresy v příkladech jsou pouze ukázkové a podle potřeby je nahraďte adresami vyhrazenými pro váš lab.

### Návrh úložiště

| Disk | Velikost | Písmeno | Formát | Použití |
|---|---:|---:|---|---|
| `SQLFCI-Data.vhdx` | 100 GB | `S:` | NTFS, alokační jednotka 64 KB | databázové soubory a počáteční umístění TempDB |
| `SQLFCI-Log.vhdx` | 40 GB | `T:` | NTFS, alokační jednotka 64 KB | transakční logy |

Při instalaci umístěte data i log TempDB do adresáře `S:\TempDB` na sdíleném datovém disku. Po sestavení FCI TempDB ručně přesuňte do stejného lokálního adresáře `C:\SQLTemp` na obou uzlech podle části 6.4. Sdílené disky `S:` a `T:` bude ve výsledné FCI vlastnit vždy jen jeden aktivní uzel. Diskový witness zde nepoužívejte; pro dvouuzlový lab je připraven file share witness.

> **Důležité:** iSCSI target na doménovém řadiči je pouze zjednodušení pro lab. V produkci se DC, úložiště a cluster tímto způsobem nepropojují.

## 🔐 1. Příprava Active Directory

Pracujte na serveru `DC` v PowerShellu spuštěném jako správce a nahraďte `GOPAS` skutečnou doménou.

1. Vytvořte globální bezpečnostní skupinu `SQLNodes` a přidejte oba uzly:
```powershell
New-ADGroup -Name 'SQLNodes' -GroupCategory Security -GroupScope Global
Add-ADGroupMember -Identity 'SQLNodes' -Members 'SQLFCI1$', 'SQLFCI2$'
```

2. Vytvořte gMSA pro službu SQL Serveru. Heslo účtu `gMSASQL01$` mohou získat oba uzly ve skupině `SQLNodes`:
```powershell
New-ADServiceAccount `
    -Name 'gMSASQL01' `
    -SamAccountName 'gMSASQL01' `
    -DNSHostName 'gMSASQL01.gopas.virtual' `
    -ManagedPasswordIntervalInDays 30 `
    -PrincipalsAllowedToRetrieveManagedPassword 'SQLNodes'
```

Pokud doména ještě nemá kořenový klíč KDS, vytvoří ho správce domény podle pravidel prostředí labu. Změna se nemusí projevit okamžitě. Ve zcela nové doméně použijte dokumentovaný postup a počkejte na replikaci klíče; `-EffectiveImmediately` používejte jen v izolovaném labu.

3. Předem vytvořte zakázaný objekt počítače `WSFC-SQL-FCI` a nastavte účtu instalačního správce `db-admin` oprávnění k jeho správě.

4. Předem vytvořte zakázaný objekt počítače `SQLFCI`. Účtu clusteru `WSFC-SQL-FCI$` udělte oprávnění ke správě tohoto virtuálního objektu počítače SQL.

5. Zajistěte potřebné DNS záznamy a jedinečnost obou virtuálních IP adres. IP adresu CNO použije WSFC a IP adresu VCO získá virtuální clusterová role SQL.

Ověření:
```powershell
Get-ADGroupMember -Identity 'SQLNodes'
Get-ADServiceAccount -Identity 'gMSASQL01'
Get-ADComputer -Identity 'WSFC-SQL-FCI'
Get-ADComputer -Identity 'SQLFCI'
```

Postup a vysvětlení clusterových objektů najdete v dokumentu [Prestage cluster Objects](https://learn.microsoft.com/en-us/windows-server/failover-clustering/prestage-cluster-adds). Účty SQL Serveru popisuje [SQL Account Overview](https://learn.microsoft.com/en-us/sql/database-engine/configure-windows/configure-windows-service-accounts-and-permissions?view=sql-server-ver16).

## 💾 2. Příprava iSCSI SAN na DATA

### 2.1 Instalace role iSCSI Target

```powershell
Install-WindowsFeature FS-iSCSITarget-Server -IncludeManagementTools
```

Vytvořte samostatný adresář mimo systémový svazek:
```powershell
New-Item -ItemType Directory -Path 'D:\iSCSIDisks'
```

V **Server Manager -> File and Storage Services -> iSCSI** lze vytvořit virtuální disky pomocí **Tasks -> New iSCSI Virtual Disk**. V PowerShellu vytvořte dva disky a jeden target:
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

Pokud chcete omezit přístup k targetu pomocí IQN místo zdrojové IP adresy, nejdříve proveďte níže uvedené kroky pro iniciátory, zjistěte jejich IQN příkazem `Get-InitiatorPort` a přidejte hodnoty `IQN:<iqn>` do targetu. Nepovolujte přístup libovolným iniciátorům (`Any`).

Ověření:
```powershell
Get-IscsiVirtualDisk
Get-IscsiServerTarget -TargetName 'SQLFCI-Target' | Format-List *
Get-NetFirewallRule -DisplayGroup 'iSCSI*' |
    Select-Object DisplayName, Enabled, Direction, Action
```

Soubory VHDX nesmíte na `DATA` připojit pomocí Disk Management nebo `Mount-VHD`; spravuje je výhradně iSCSI Target Server. Port 3260/TCP pro iSCSI musí být z obou uzlů dostupný a odpovídající pravidla firewallu musí připojení povolovat.

Na serveru `DATA` spusťte PowerShell jako správce a nahraďte zástupné hodnoty zdrojovými IP adresami uzlů `SQLFCI1` a `SQLFCI2`. Příkaz přidá příchozí pravidlo pro doménový profil:
```powershell
New-NetFirewallRule `
    -DisplayName 'Lab - iSCSI Target TCP 3260' `
    -Direction Inbound `
    -Action Allow `
    -Protocol TCP `
    -LocalPort 3260 `
    -RemoteAddress '<IP_SQLFCI1>', '<IP_SQLFCI2>' `
    -Profile Domain
```

Ověřte, že je na serveru `DATA` aktivní doménový profil a že pravidlo není blokováno zásadami organizace. Připojení z obou uzlů ověřte příkazem `Test-NetConnection` v následující části.

## 🧩 3. Příprava obou uzlů

Na serverech `SQLFCI1` i `SQLFCI2` spusťte:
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

Po instalaci rolí restartujte oba uzly a před dalšími kroky ověřte čas, DNS a vzájemnou komunikaci:
```powershell
Get-Service -Name 'MSiSCSI'
Resolve-DnsName 'DATA'
Test-NetConnection -ComputerName 'DATA' -Port 3260
```

### 3.1 Připojení iniciátorů k targetu

Na každém uzlu vytvořte trvalé připojení. Pro jednu cestu k SAN:
```powershell
$portal = New-IscsiTargetPortal -TargetPortalAddress 'DATA'
$target = Get-IscsiTarget |
    Where-Object NodeAddress -Match 'SQLFCI-Target'

Connect-IscsiTarget `
    -NodeAddress $target.NodeAddress `
    -IsPersistent $true `
    -TargetPortalAddress 'DATA'
```

Při jednom fyzickém síťovém propojení nelze ověřovat redundanci MPIO. Pokud má lab druhou nezávislou síť pro úložiště a druhý target portál, povolte v Server Manageru **MPIO -> Discover Multi-Paths -> Add support for iSCSI devices**, restartujte uzly a při připojení použijte pro každou cestu `-IsMultipathEnabled $true`. Příkazem `mpclaim -s -d` ověřte více cest pro každý LUN.

Na obou uzlech musí být viditelné stejné LUNy:
```powershell
Get-IscsiSession
Get-InitiatorPort
Get-Disk | Where-Object BusType -eq 'iSCSI'
```

### 3.2 Inicializace disku

Níže uvedené kroky proveďte **jen na `SQLFCI1`**, pouze jednou. Zaznamenejte čísla disků z `Get-Disk` a překontrolujte, že nejde o lokální systémový disk.

```powershell
Get-Disk | Sort-Object Number | Format-Table Number, FriendlyName, BusType, Size, PartitionStyle
```

Pro každý z obou iSCSI disků:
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

Na `SQLFCI2` disky znovu neinicializujte ani neformátujte. Ověřte, že se zobrazují stejné LUNy. K jednotkám přistupujte až po přesunu clusterové role, pokud jim Windows nepřiřadí písmena automaticky. Písmena jednotek `S:` a `T:` musí na obou uzlech označovat stejné fyzické LUNy.

## ✅ 4. Validace a vytvoření WSFC

Před vytvořením clusteru spusťte z `SQLFCI1` validaci celé konfigurace. U sdíleného úložiště je test úložiště povinný:
```powershell
New-Item -ItemType Directory -Path 'C:\ClusterReports' -Force
Test-Cluster -Node 'SQLFCI1', 'SQLFCI2' `
    -ReportName 'C:\ClusterReports\FCI-before'
```

Otevřete vytvořený report ve formátu HTML. Chyby odstraňte; varování vyhodnoťte s ohledem na to, že jde o prostředí labu. Vynechání testu úložiště při instalaci FCI není vhodnou alternativou.

Vytvořte cluster bez automatického přidání disků:
```powershell
New-Cluster `
    -Name 'WSFC-SQL-FCI' `
    -Node 'SQLFCI1', 'SQLFCI2' `
    -StaticAddress '<WSFC_CLUSTER_IP>' `
    -NoStorage

Get-ClusterAvailableDisk | Add-ClusterDisk
Get-ClusterResource | Where-Object ResourceType -eq 'Physical Disk'
```

Disky musí být po tomto kroku v clusteru jako `Physical Disk`, nikoli jako Cluster Shared Volume (CSV). CSV se pro klasickou SQL Server FCI v tomto labu nepoužívá.

## ⚖️ 5. File share witness a quorum

Pro dvouuzlový cluster je třetí hlas potřeba, aby uzly po ztrátě spojení nemohly každý převzít vlastnictví. V tomto labu použijte SMB file share witness na serveru `DATA`.

Na `DATA`:
```powershell
New-Item -ItemType Directory -Path 'C:\WSFCWitness'
New-SmbShare -Name 'WSFCWitness' -Path 'C:\WSFCWitness' `
    -FullAccess 'GOPAS\WSFC-SQL-FCI$'

icacls 'C:\WSFCWitness' /grant 'GOPAS\WSFC-SQL-FCI$:(OI)(CI)F'
```

Na aktivním uzlu:
```powershell
Test-Path '\\DATA\WSFCWitness'
Set-ClusterQuorum `
    -Cluster 'WSFC-SQL-FCI' `
    -FileShareWitness '\\DATA\WSFCWitness'

Get-ClusterQuorum -Cluster 'WSFC-SQL-FCI'
Get-ClusterNode -Cluster 'WSFC-SQL-FCI' |
    Select-Object Name, State, NodeWeight, DynamicWeight
```

Očekávaný výsledek je `NodeAndFileShareMajority`. CNO musí mít oprávnění jak ke sdílené složce, tak v systému NTFS. Disk witness nepoužívejte současně s file share witness.

## 🛠️ 6. Instalace SQL Server FCI

### 6.1 Příprava gMSA na obou uzlech

Na `SQLFCI1` i `SQLFCI2`:
```powershell
Install-ADServiceAccount -Identity 'gMSASQL01'
Test-ADServiceAccount -Identity 'gMSASQL01'
```

Instalační médium a aktualizace zkopírujte na oba uzly nebo je zajistěte ze stejného určeného zdroje. Vyhraďte volnou IP adresu a DNS jméno pro VCO `SQLFCI`.

### 6.2 První uzel

Ověřte, že sdílený datový disk `S:` je online a vlastní jej `SQLFCI1`. Na tomto uzlu vytvořte adresář pro počáteční umístění TempDB:
```powershell
New-Item -ItemType Directory -Path 'S:\TempDB' -Force
```

Na `SQLFCI1` spusťte SQL Server Setup jako správce a zvolte **New SQL Server failover cluster installation**. Nastavte:

- `gMSASQL01$` pro Database Engine,
- vybrané síťové jméno clusteru a vyhrazenou IP adresu VCO,
- `S:\Data` pro uživatelské databáze,
- `T:\Log` pro logy,
- `S:\TempDB` na sdíleném datovém disku pro data i log TempDB; po instalaci je přesunete podle části 6.4,
- stejná písmena sdílených jednotek na všech uzlech,
- oba sdílené prostředky `Physical Disk` v roli SQL Serveru,
- smíšený režim ověřování pouze tehdy, pokud jej lab vyžaduje; jinak preferujte ověřování Windows.

Příklad příkazového řádku vyžaduje doplnění parametrů odpovídajících verzi instalátoru a skutečné IP adrese:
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
    /SQLTEMPDBDIR='S:\TempDB' `
    /SQLTEMPDBLOGDIR='S:\TempDB'
```

Před spuštěním nahraďte názvy clusterových disků skutečnými hodnotami. Příkazový řádek nelze bez úprav použít v jiném prostředí; parametry pro SQL Server Agent a verzi instalátoru ověřte pro použitý build instalačního média.

### 6.3 Přidání druhého uzlu

Na `SQLFCI2` spusťte **Add node to a SQL Server failover cluster** a vyberte existující instanci z `SQLFCI1`. Pokud používáte příkazový řádek, doplňte parametry odpovídající použitému buildu instalátoru:
```powershell
.\setup.exe /Action=AddNode `
    /IAcceptSQLServerLicenseTerms `
    /UpdateEnabled=True `
    /UpdateSource='C:\SQLSetup\Updates' `
    /InstanceName=MSSQLSERVER `
    /SQLSVCACCOUNT='GOPAS\gMSASQL01$' `
    /AGTSVCACCOUNT='GOPAS\gMSASQL01$'
```

### 6.4 Přesun TempDB na lokální disk

Po dokončení instalace a přidání obou uzlů zajistěte na každém uzlu dostatek volného místa, vytvořte stejný lokální adresář a nastavte oprávnění pro službu SQL Serveru:
```powershell
New-Item -ItemType Directory -Path 'C:\SQLTemp' -Force
icacls 'C:\SQLTemp' /grant 'GOPAS\gMSASQL01$:(OI)(CI)F'
```

Připojte se k instanci přes `SQLFCI` a zjistěte logické názvy všech souborů TempDB:
```sql
SELECT name, physical_name
FROM sys.master_files
WHERE database_id = DB_ID('tempdb');
```

Změňte cílovou cestu pro **každý** datový soubor i log. Následující příkazy jsou příkladem pro výchozí logické názvy; pro další datové soubory přidejte příkaz `MODIFY FILE` s jejich skutečným logickým názvem a jedinečným názvem souboru v `C:\SQLTemp`:
```sql
ALTER DATABASE tempdb
    MODIFY FILE (NAME = tempdev, FILENAME = 'C:\SQLTemp\tempdb.mdf');

ALTER DATABASE tempdb
    MODIFY FILE (NAME = templog, FILENAME = 'C:\SQLTemp\templog.ldf');
```

Příkazy mění metadata, nikoli existující soubory. Po úpravě všech cest restartujte roli SQL Serveru ve Failover Cluster Manageru (v plánovaném okně; připojení klientů se přeruší). SQL Server vytvoří TempDB v novém umístění. Ověřte skutečné cesty a proveďte plánovaný failover podle části 8; po připojení na druhém uzlu ověření zopakujte:
```sql
USE tempdb;
SELECT name, physical_name FROM sys.database_files;
```

Všechny cesty musí ukazovat do `C:\SQLTemp`. Původní soubory na `S:\TempDB` nemažte, dokud neověříte přesun a fungování na obou uzlech.

[Přesun systémových databází](https://learn.microsoft.com/en-us/sql/relational-databases/databases/move-system-databases?view=sql-server-ver16)

## 🔎 7. Ověření po instalaci

### 7.1 WSFC a prostředky SQL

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

Očekávaný stav:

- oba uzly jsou ve stavu `Up`,
- všechny prostředky SQL Server a Physical Disk jsou ve stavu `Online`,
- prostředky síťového jména a IP adresy SQL patří ke stejné roli jako SQL Server,
- sdílené diskové prostředky jsou závislostmi databázového stroje tam, kde je SQL požaduje,
- `SQLFCI` se překládá na IP adresu SQL FCI a připojení směřuje k aktivnímu uzlu.

### 7.2 Připojení a vlastnosti databáze

Z klienta se připojujte přes `SQLFCI`, nikoli přes `SQLFCI1` nebo `SQLFCI2`:
```powershell
Resolve-DnsName 'SQLFCI'
Test-NetConnection -ComputerName 'SQLFCI' -Port 1433
sqlcmd -S 'SQLFCI' -E -Q 'SELECT @@SERVERNAME, SERVERPROPERTY(''ComputerNamePhysicalNetBIOS'');'
```

Vytvořte databázi na sdíleném disku a ověřte její umístění:
```sql
CREATE DATABASE FciHealthCheck;
GO
SELECT name, physical_name
FROM FciHealthCheck.sys.database_files;
GO
```

### 7.3 Kerberos

Ověřte SPN účtu gMSA i skutečné připojení:
```powershell
setspn -L 'gMSASQL01'
```

V relaci připojené přes `SQLFCI`:
```sql
SELECT auth_scheme
FROM sys.dm_exec_connections
WHERE session_id = @@SPID;
```

Ověřte, že SQL Server Setup nebo Kerberos Configuration Manager vytvořil SPN pro DNS jméno i FQDN objektu VCO. Pro automatickou registraci SPN může gMSA potřebovat oprávnění `Validated write to service principal name` na vlastním objektu účtu počítače nebo služby; konkrétní delegaci nastavte podle pravidel domény.

## 🔁 8. Plánovaný failover

Plánovaný failover je nutnou součástí základního ověření instalace.

1. Zaznamenejte aktivní uzel:
```powershell
Get-ClusterGroup -Name 'SQL Server (MSSQLSERVER)' |
    Select-Object Name, OwnerNode, State
```

2. Přesuňte roli SQL na druhý uzel z administrátorské relace:
```powershell
Move-ClusterGroup -Name 'SQL Server (MSSQLSERVER)' -Node 'SQLFCI2'
```

3. Počkejte na stav `Online`, poté se z klienta znovu připojte k `SQLFCI` a zkontrolujte:
```sql
SELECT SERVERPROPERTY('ComputerNamePhysicalNetBIOS') AS ActiveNode;
SELECT name, state_desc
FROM sys.databases
WHERE name = 'FciHealthCheck';
```

4. Zkuste zápis do testovací tabulky a její čtení. Ověřte, že `@@SERVERNAME` zůstává virtuálním jménem instance, zatímco fyzický uzel se změní na `SQLFCI2`.

5. Přesuňte roli zpět a zopakujte kontrolu:
```powershell
Move-ClusterGroup -Name 'SQL Server (MSSQLSERVER)' -Node 'SQLFCI1'
Get-ClusterGroup -Name 'SQL Server (MSSQLSERVER)'
```

6. Zaznamenejte dobu přerušení a události z protokolů Windows Cluster, System a SQL Server error log. Krátké přerušení je při failoveru FCI běžné; klient musí znovu otevřít spojení a nesmí být trvale připojen k fyzickému uzlu.

## 🩺 9. Rolling update

- Aktualizujte vždy pasivní uzel a aktivní uzel až po restartu pasivního uzlu.
- Před přesunem zkontrolujte `Get-ClusterGroup` a `Get-ClusterResource`.
- Přesuňte roli na aktualizovaný uzel a zopakujte kontrolu připojení.
- Druhý uzel aktualizujte až po ověření dostupnosti SQL FCI.
- Po instalaci CU ověřte `SERVERPROPERTY('ProductVersion')` na aktivní instanci i stav obou uzlů clusteru.

Praktická posloupnost je tedy: **aktualizace pasivního uzlu -> restart pasivního uzlu -> test uzlu -> failover -> aktualizace původně aktivního uzlu -> test -> případný failback**.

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
