# Red Teaming: Write a Windows host enumeration program

---

## Objectives

- Perform read-only Windows host and operating system enumeration.
- Identify local user accounts and their status.
- Enumerate installed software and version information.
- Inspect Windows proxy configuration.
- Identify PuTTY installation and saved session metadata.
- Check whether PuTTY sessions contain configured private-key references without reading private-key contents or displaying private-key paths.
- Inspect Remote Desktop Protocol (RDP) configuration.
- Collect RDP event log metadata without transmitting real session history.
- Enumerate network adapters and disk information.
- Create synthetic RDP and Run MRU test cases.
- Build a structured JSON report in memory.
- Establish secure HTTPS communication between Windows and Kali Linux.
- Transmit synthetic test metadata to the receiver.
- Validate successful report reception and temporary storage.

---

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Windows 10 | Target virtual machine |
| Kali Linux | HTTPS report receiver |
| PowerShell | Windows enumeration and reporting |
| Python 3 | HTTPS receiver implementation |
| OpenSSL | TLS certificate generation and inspection |
| HTTPS / TLS | Secure communication |
| JSON | Structured report format |
| VirtualBox | Virtual machine environment |
| curl | Receiver endpoint verification |

---

## Lab Environment

### Windows Machine

- Operating System: Windows 10 Pro
- Hostname: DESKTOP-OG0BHKD
- Architecture: 64-bit
- Role: Local enumeration and synthetic report sender

### Kali Linux Machine

- Operating System: Kali Linux
- Username: sunflower
- IP Address: 192.168.1.14
- Listening Port: 8443
- Role: HTTPS report receiver

### Communication

```text
Windows 10
    |
    | PowerShell Enumeration Script
    |
    | HTTPS POST
    | Synthetic JSON Report
    |
    v
Kali Linux
    |
    | Python HTTPS Receiver
    |
    | Report Validation
    |
    v
In-Memory Report Storage
```

---

## Project Structure

### Windows Project

```text
C:\Windows-Host-Enumeration-Lab
│
└── scripts
    └── Windows-Host-Enumeration.ps1
```

### Kali Linux Project

```text
~/Windows-Host-Enumeration-Lab
│
├── receiver.py
├── certificates
│   ├── server.crt
│   └── server.key
│
└── README.md
```

The certificate and private key are used by the HTTPS receiver. The server private key must remain on Kali Linux and must not be committed to a public repository.

---

## Steps

### Step 1 — Prepare the Virtual Lab

1. Start the Windows 10 virtual machine.
2. Start the Kali Linux virtual machine.
3. Confirm that both machines can communicate over the lab network.
4. Identify the Kali Linux IP address.
5. Use port 8443 for HTTPS communication.

The Kali Linux receiver address used in this project:

```text
192.168.1.14:8443
```

### Step 2 — Create the Project Directories

On Windows, create the project directory:

```powershell
New-Item -ItemType Directory -Force -Path "C:\Windows-Host-Enumeration-Lab\scripts"
```

On Kali Linux:

```bash
mkdir -p ~/Windows-Host-Enumeration-Lab/certificates
cd ~/Windows-Host-Enumeration-Lab
```

### Step 3 — Configure HTTPS and TLS

1. Prepare a TLS certificate for the Kali HTTPS receiver.
2. Configure the receiver to use the certificate and its corresponding private key.
3. Transfer the public certificate to Windows.
4. Import the certificate into the appropriate Windows trusted certificate store.
5. Verify that Windows can establish HTTPS communication with Kali.
6. Keep normal certificate validation enabled in the PowerShell sender.

The receiver uses TLS to protect the communication channel.

### Step 4 — Develop the Kali HTTPS Receiver

Create the Python receiver:

```bash
nano receiver.py
```

```py
 
#!/usr/bin/env python3

import json
import ssl
from datetime import datetime, timezone
from http.server import ThreadingHTTPServer, BaseHTTPRequestHandler

HOST = "0.0.0.0"
PORT = 8443

EXPECTED_LAB = "Windows Host Enumeration Safe Lab"
MAX_BODY = 16384
MAX_REPORTS = 50

received_reports = []

REQUIRED_GROUPS = {
    "software",
    "proxy",
    "putty_sessions",
    "rdp_sessions",
    "run_mru"
}


class ReceiverHandler(BaseHTTPRequestHandler):

    def send_json(self, status, data):
        body = json.dumps(data, indent=4).encode("utf-8")

        self.send_response(status)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(body)))
        self.send_header("Cache-Control", "no-store")
        self.end_headers()
        self.wfile.write(body)

    def do_GET(self):

        if self.path == "/health":
            self.send_json(200, {
                "status": "online",
                "service": EXPECTED_LAB,
                "mode": "synthetic_reporting_only",
                "storage": "memory_only",
                "timestamp": datetime.now(timezone.utc).isoformat()
            })
            return

        if self.path == "/lab-results":
            self.send_json(200, {
                "count": len(received_reports),
                "storage": "memory_only",
                "results": received_reports
            })
            return

        self.send_json(404, {
            "status": "error",
            "message": "Endpoint not found"
        })

    def do_POST(self):

        if self.path != "/lab-report":
            self.send_json(404, {
                "status": "error",
                "message": "Endpoint not found"
            })
            return

        try:
            length = int(self.headers.get("Content-Length", "0"))
        except ValueError:
            length = 0

        if length <= 0 or length > MAX_BODY:
            self.send_json(413, {
                "status": "error",
                "message": "Invalid payload size"
            })
            return

        try:
            payload = json.loads(
                self.rfile.read(length).decode("utf-8")
            )
        except Exception:
            self.send_json(400, {
                "status": "error",
                "message": "Invalid JSON"
            })
            return

        required_fields = {
            "lab",
            "report_type",
            "timestamp",
            "execution_status",
            "synthetic_tests"
        }

        if not isinstance(payload, dict):
            self.send_json(400, {
                "status": "error",
                "message": "JSON object required"
            })
            return

        if set(payload.keys()) != required_fields:
            self.send_json(400, {
                "status": "error",
                "message": "Unexpected report fields"
            })
            return

        if payload.get("lab") != EXPECTED_LAB:
            self.send_json(400, {
                "status": "error",
                "message": "Invalid lab name"
            })
            return

        if payload.get("report_type") != "synthetic_test_report":
            self.send_json(400, {
                "status": "error",
                "message": "Invalid report type"
            })
            return

        if payload.get("execution_status") != "completed":
            self.send_json(400, {
                "status": "error",
                "message": "Invalid execution status"
            })
            return

        groups = payload.get("synthetic_tests")

        if not isinstance(groups, dict) or set(groups) != REQUIRED_GROUPS:
            self.send_json(400, {
                "status": "error",
                "message": "Invalid test groups"
            })
            return

        for group_name, entries in groups.items():

            if not isinstance(entries, list) or len(entries) > 20:
                self.send_json(400, {
                    "status": "error",
                    "message": "Invalid entries in " + group_name
                })
                return

            for entry in entries:
                if not isinstance(entry, dict) or entry.get("synthetic") is not True:
                    self.send_json(400, {
                        "status": "error",
                        "message": "Synthetic fixtures required"
                    })
                    return

        if len(received_reports) >= MAX_REPORTS:
            received_reports.pop(0)

        record = {
            "received_at": datetime.now(timezone.utc).isoformat(),
            "payload": payload
        }

        received_reports.append(record)

        print("\n[+] Synthetic enumeration report received")
        print(json.dumps(payload, indent=4))

        self.send_json(200, {
            "status": "received",
            "storage": "memory_only",
            "count": len(received_reports)
        })

    def log_message(self, fmt, *args):
        print("[HTTPS] " + (fmt % args))


def main():

    server = ThreadingHTTPServer((HOST, PORT), ReceiverHandler)

    context = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)
    context.minimum_version = ssl.TLSVersion.TLSv1_2

    context.load_cert_chain(
        certfile="server.crt",
        keyfile="server.key"
    )

    server.socket = context.wrap_socket(
        server.socket,
        server_side=True
    )

    print("=" * 55)
    print(" WINDOWS HOST ENUMERATION SAFE LAB")
    print(" HTTPS REPORT RECEIVER")
    print("=" * 55)
    print("Listening on port:", PORT)
    print("GET  /health")
    print("POST /lab-report")
    print("GET  /lab-results")
    print("Synthetic test reports only")
    print("Storage: memory only")

    try:
        server.serve_forever()

    except KeyboardInterrupt:
        print("\nReceiver stopped.")

    finally:
        server.server_close()
        received_reports.clear()
        print("In-memory reports cleared.")


if __name__ == "__main__":
    main()

```

### Step 5 — Start the Kali Receiver

From the Kali project directory:

```bash
cd ~/Windows-Host-Enumeration-Lab
python3 receiver.py
```

Expected startup information:

```text
WINDOWS HOST ENUMERATION SAFE LAB
HTTPS REPORT RECEIVER

Listening on port: 8443

GET  /health
POST /lab-report
GET  /lab-results

Synthetic test reports only
Storage: memory only
```

### Step 6 — Verify Receiver Availability

From another Kali terminal:

```bash
curl -k https://127.0.0.1:8443/health
```

### Step 7 — Develop the Windows Enumeration Script

Create the PowerShell script:

```powershell
notepad C:\Windows-Host-Enumeration-Lab\scripts\Windows-Host-Enumeration.ps1
```

```powershell
# ============================================================
# WINDOWS HOST ENUMERATION SAFE LAB
# ============================================================

$ErrorActionPreference = "Continue"

$ReceiverURL = "https://192.168.1.14:8443/lab-report"

Clear-Host

Write-Host ""
Write-Host "==========================================================" -ForegroundColor Cyan
Write-Host " WINDOWS HOST ENUMERATION SAFE LAB" -ForegroundColor Cyan
Write-Host "==========================================================" -ForegroundColor Cyan
Write-Host "Collection mode: Local read-only inspection"
Write-Host "Transmission: Synthetic test metadata only"
Write-Host "Receiver: $ReceiverURL"
Write-Host ""

function Show-Section {
    param([string]$Title)

    Write-Host ""
    Write-Host "==========================================================" -ForegroundColor Cyan
    Write-Host " $Title" -ForegroundColor Cyan
    Write-Host "==========================================================" -ForegroundColor Cyan
}

# ------------------------------------------------------------
# 1. HOST INFORMATION
# ------------------------------------------------------------

function Get-HostInformation {

    try {
        $computer = Get-CimInstance Win32_ComputerSystem -ErrorAction Stop
        $os = Get-CimInstance Win32_OperatingSystem -ErrorAction Stop

        $cpu = @(Get-CimInstance Win32_Processor -ErrorAction SilentlyContinue |
            ForEach-Object {
                [PSCustomObject]@{
                    Name = $_.Name
                    NumberOfCores = $_.NumberOfCores
                    NumberOfLogicalProcessors = $_.NumberOfLogicalProcessors
                }
            })

        [PSCustomObject]@{
            Hostname = $env:COMPUTERNAME
            OSName = $os.Caption
            Architecture = $os.OSArchitecture
            Version = $os.Version
            BuildNumber = $os.BuildNumber
            Manufacturer = $computer.Manufacturer
            Model = $computer.Model
            TotalMemoryGB = [math]::Round(
                $computer.TotalPhysicalMemory / 1GB, 2
            )
            CPU = $cpu
            CollectionStatus = "Success"
        }
    }
    catch {
        [PSCustomObject]@{
            Hostname = $env:COMPUTERNAME
            CollectionStatus = "Failed"
            Error = $_.Exception.Message
        }
    }
}

# ------------------------------------------------------------
# 2. LOCAL USER ACCOUNTS
# ------------------------------------------------------------

function Get-LocalUserInventory {

    try {
        $users = Get-CimInstance Win32_UserAccount `
            -Filter "LocalAccount=True" `
            -ErrorAction Stop

        @($users | ForEach-Object {
            [PSCustomObject]@{
                Name = $_.Name
                Domain = $_.Domain
                Disabled = [bool]$_.Disabled
                Lockout = [bool]$_.Lockout
            }
        })
    }
    catch {
        Write-Warning "Unable to enumerate local accounts."
        @()
    }
}

# ------------------------------------------------------------
# 3. INSTALLED SOFTWARE
# ------------------------------------------------------------

function Get-InstalledSoftware {

    $registryPaths = @(
        "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*",
        "HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*",
        "HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*"
    )

    $software = @()

    foreach ($path in $registryPaths) {
        try {
            $entries = Get-ItemProperty -Path $path `
                -ErrorAction SilentlyContinue

            foreach ($entry in $entries) {
                if (-not [string]::IsNullOrWhiteSpace(
                    [string]$entry.DisplayName
                )) {
                    $software += [PSCustomObject]@{
                        Name = [string]$entry.DisplayName
                        Version = [string]$entry.DisplayVersion
                        Publisher = [string]$entry.Publisher
                    }
                }
            }
        }
        catch {
            continue
        }
    }

    @($software | Sort-Object Name, Version -Unique)
}

# ------------------------------------------------------------
# 4. PROXY CONFIGURATION
# ------------------------------------------------------------

function Get-ProxyConfiguration {

    $settingsPath = "HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings"

    try {
        $settings = Get-ItemProperty -Path $settingsPath `
            -ErrorAction Stop

        [PSCustomObject]@{
            ProxyEnabled = ($settings.ProxyEnable -eq 1)
            ProxyServer = if ($settings.ProxyServer) {
                [string]$settings.ProxyServer
            } else {
                "Not configured"
            }
            AutoConfigURL = if ($settings.AutoConfigURL) {
                [string]$settings.AutoConfigURL
            } else {
                "Not configured"
            }
            CollectionStatus = "Success"
        }
    }
    catch {
        [PSCustomObject]@{
            ProxyEnabled = $false
            ProxyServer = "Not available"
            AutoConfigURL = "Not available"
            CollectionStatus = "Failed"
        }
    }
}

# ------------------------------------------------------------
# 5. PuTTY INSTALLATION AND SAVED SESSION ENUMERATION
#
# Reads local PuTTY session configuration.
# Private key contents are never read.
# Private key paths are never displayed or transmitted.
# ------------------------------------------------------------

function Get-PuTTYInventory {

    $sessionPath = "HKCU:\Software\SimonTatham\PuTTY\Sessions"

    $puttyInstalled = $false
    $puttyExecutable = $null
    $installationSource = "Not detected"

    # Check PATH
    $puttyCommand = Get-Command putty.exe `
        -ErrorAction SilentlyContinue

    if ($puttyCommand) {
        $puttyInstalled = $true
        $puttyExecutable = $puttyCommand.Source
        $installationSource = "PATH"
    }

    # Check common installation locations
    if (-not $puttyInstalled) {

        $puttyPaths = @(
            "$env:ProgramFiles\PuTTY\putty.exe",
            "${env:ProgramFiles(x86)}\PuTTY\putty.exe",
            "$env:LOCALAPPDATA\Programs\PuTTY\putty.exe"
        )

        foreach ($path in $puttyPaths) {
            if ($path -and (Test-Path -LiteralPath $path)) {
                $puttyInstalled = $true
                $puttyExecutable = $path
                $installationSource = "Installation path"
                break
            }
        }
    }

    # Check installed application registry metadata
    if (-not $puttyInstalled) {

        $uninstallPaths = @(
            "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*",
            "HKLM:\SOFTWARE\WOW6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*",
            "HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*"
        )

        foreach ($path in $uninstallPaths) {
            try {
                $entries = Get-ItemProperty -Path $path `
                    -ErrorAction SilentlyContinue

                foreach ($entry in $entries) {
                    if ([string]$entry.DisplayName -match "^PuTTY") {
                        $puttyInstalled = $true
                        $installationSource = "Installed application registry"
                        break
                    }
                }
            }
            catch {
                continue
            }

            if ($puttyInstalled) {
                break
            }
        }
    }

    $sessions = @()
    $keyReferenceCount = 0
    $registryAvailable = Test-Path -LiteralPath $sessionPath

    if ($registryAvailable) {
        try {
            $subkeys = Get-ChildItem -LiteralPath $sessionPath `
                -ErrorAction Stop

            foreach ($subkey in $subkeys) {

                if ($subkey.PSChildName -eq "Default%20Settings") {
                    continue
                }

                try {
                    $data = Get-ItemProperty `
                        -LiteralPath $subkey.PSPath `
                        -ErrorAction Stop

                    # Check key reference status only.
                    # Never read key file contents or expose its path.
                    $hasKeyReference = (
                        -not [string]::IsNullOrWhiteSpace(
                            [string]$data.PublicKeyFile
                        )
                    )

                    if ($hasKeyReference) {
                        $keyReferenceCount++
                    }

                    $sessionName = [uri]::UnescapeDataString(
                        $subkey.PSChildName
                    )

                    $sessions += [PSCustomObject]@{
                        SessionName = $sessionName
                        HostName = [string]$data.HostName
                        PortNumber = if ($null -ne $data.PortNumber) {
                            [int]$data.PortNumber
                        } else { $null }
                        Protocol = [string]$data.Protocol
                        SSHProtocolVersion = $data.SshProt
                        KeyReferenceConfigured = $hasKeyReference
                        SSHAgentEnabled = [bool]$data.TryAgent
                        AgentForwarding = [bool]$data.AgentFwd
                        CompressionEnabled = [bool]$data.Compression
                        ProxyMethod = $data.ProxyMethod
                        ProxyPortConfigured = $data.ProxyPort
                        TerminalType = [string]$data.TerminalType
                        TerminalSpeed = [string]$data.TerminalSpeed
                        LoggingType = $data.LogType
                        X11Forwarding = [bool]$data.X11Forward
                        PortForwardingConfigured = (
                            -not [string]::IsNullOrWhiteSpace(
                                [string]$data.PortForwardings
                            )
                        )
                    }
                }
                catch {
                    Write-Warning "Unable to read one PuTTY session."
                }
            }
        }
        catch {
            Write-Warning "Unable to enumerate PuTTY registry sessions."
        }
    }

    $sessionCount = @($sessions).Count

    [PSCustomObject]@{
        PuTTYInstalled = $puttyInstalled
        InstallationSource = $installationSource
        ExecutableDetected = $puttyExecutable
        RegistrySessionsPathAvailable = $registryAvailable
        SessionCount = $sessionCount
        Sessions = @($sessions | Sort-Object SessionName -Unique)

        KeyStatus = [PSCustomObject]@{
            SessionsWithKeyReference = $keyReferenceCount
            SessionsWithoutKeyReference = (
                $sessionCount - $keyReferenceCount
            )
            PrivateKeyContentsRead = $false
            PrivateKeyPathsDisplayed = $false
            CollectionMode = "Reference status only"
        }
    }
}

# ------------------------------------------------------------
# 6. RDP CONFIGURATION
#
# Read-only inspection.
# Does not enable or disable Remote Desktop.
# Does not modify firewall rules or registry values.
# ------------------------------------------------------------

function Get-RDPConfiguration {

    $terminalServerPath = `
        "HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server"

    $rdpTcpPath = `
        "HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp"

    $rdpDisabled = $null
    $rdpPort = $null
    $nlaEnabled = $null
    $registryStatus = "Unavailable"

    try {
        $ts = Get-ItemProperty -Path $terminalServerPath `
            -ErrorAction Stop

        $rdp = Get-ItemProperty -Path $rdpTcpPath `
            -ErrorAction Stop

        $rdpDisabled = ($ts.fDenyTSConnections -eq 1)
        $rdpPort = $rdp.PortNumber
        $nlaEnabled = ($rdp.UserAuthentication -eq 1)

        $registryStatus = "Success"
    }
    catch {
        Write-Warning "Unable to read all RDP registry settings."
    }

    $firewallRules = @()

    try {
        $rules = Get-NetFirewallRule `
            -DisplayGroup "Remote Desktop" `
            -ErrorAction Stop

        $firewallRules = @($rules | ForEach-Object {
            [PSCustomObject]@{
                DisplayName = $_.DisplayName
                Enabled = [string]$_.Enabled
                Profile = [string]$_.Profile
                Direction = [string]$_.Direction
                Action = [string]$_.Action
            }
        })
    }
    catch {
        Write-Warning "Unable to enumerate Remote Desktop firewall rules."
    }

    [PSCustomObject]@{
        RDPDisabled = $rdpDisabled
        RDPPort = $rdpPort
        NLAEnabled = $nlaEnabled
        RegistryCollectionStatus = $registryStatus
        FirewallRuleCount = $firewallRules.Count
        FirewallRules = $firewallRules
        ConfigurationModified = $false
    }
}

# ------------------------------------------------------------
# 7. RDP EVENT LOG METADATA
#
# Collects availability, enabled state and record counts only.
# Does not export real user session history to Kali.
# ------------------------------------------------------------

function Get-RDPEventLogMetadata {

    $logNames = @(
        "Microsoft-Windows-TerminalServices-LocalSessionManager/Operational",
        "Microsoft-Windows-TerminalServices-RemoteConnectionManager/Operational"
    )

    $results = foreach ($name in $logNames) {

        $log = Get-WinEvent -ListLog $name `
            -ErrorAction SilentlyContinue

        if ($null -eq $log) {
            [PSCustomObject]@{
                LogName = $name
                Available = $false
                RecordCount = 0
                IsEnabled = $false
                CollectionStatus = "Unavailable"
            }
        }
        else {
            [PSCustomObject]@{
                LogName = $name
                Available = $true
                RecordCount = $log.RecordCount
                IsEnabled = $log.IsEnabled
                CollectionStatus = "Success"
            }
        }
    }

    @($results)
}


# ------------------------------------------------------------
# 8. ACTUAL RDP SESSION HISTORY (READ-ONLY)
#
# Reads saved RDP client targets from HKCU and relevant
# TerminalServices event records from the local event logs.
# Results remain local and are NOT sent to the Kali receiver.
# ------------------------------------------------------------

function Get-ActualRDPHistory {

    $serversPath = "HKCU:\Software\Microsoft\Terminal Server Client\Servers"
    $defaultPath = "HKCU:\Software\Microsoft\Terminal Server Client\Default"
    $registryEntries = @()
    $registrySourceStatus = @()

    # RDP client MRU targets (Default key: MRU0, MRU1, etc.)
    if (Test-Path -LiteralPath $defaultPath) {
        try {
            $defaultData = Get-ItemProperty -LiteralPath $defaultPath -ErrorAction Stop
            $defaultValues = @($defaultData.PSObject.Properties | Where-Object {
                $_.Name -match '^MRU[0-9]+$'
            })

            foreach ($value in ($defaultValues | Sort-Object {
                [int]($_.Name -replace '^MRU', '')
            })) {
                $registryEntries += [PSCustomObject]@{
                    Source = "RDP Client Default MRU Registry"
                    Server = [string]$value.Value
                    UsernameHint = ""
                    MRUValueName = $value.Name
                    RegistryPath = $defaultPath
                }
            }
            $registrySourceStatus += [PSCustomObject]@{
                RegistryPath = $defaultPath
                Status = "Success"
                EntriesRead = $defaultValues.Count
            }
        }
        catch {
            $registrySourceStatus += [PSCustomObject]@{
                RegistryPath = $defaultPath
                Status = "AccessDeniedOrReadError"
                EntriesRead = 0
            }
        }
    }
    else {
        $registrySourceStatus += [PSCustomObject]@{
            RegistryPath = $defaultPath
            Status = "KeyNotPresent"
            EntriesRead = 0
        }
    }

    # Per-server RDP client metadata and username hints.
    if (Test-Path -LiteralPath $serversPath) {
        try {
            $serverKeys = @(Get-ChildItem -LiteralPath $serversPath -ErrorAction Stop)
            $serverEntryCount = 0

            foreach ($serverKey in $serverKeys) {
                try {
                    $serverData = Get-ItemProperty -LiteralPath $serverKey.PSPath -ErrorAction Stop
                    $registryEntries += [PSCustomObject]@{
                        Source = "RDP Client Servers Registry"
                        Server = [string]$serverKey.PSChildName
                        UsernameHint = [string]$serverData.UsernameHint
                        MRUValueName = ""
                        RegistryPath = $serversPath
                    }
                    $serverEntryCount++
                }
                catch {
                    Write-Warning "Unable to read one saved RDP server registry entry."
                }
            }

            $registrySourceStatus += [PSCustomObject]@{
                RegistryPath = $serversPath
                Status = "Success"
                EntriesRead = $serverEntryCount
            }
        }
        catch {
            $registrySourceStatus += [PSCustomObject]@{
                RegistryPath = $serversPath
                Status = "AccessDeniedOrReadError"
                EntriesRead = 0
            }
        }
    }
    else {
        $registrySourceStatus += [PSCustomObject]@{
            RegistryPath = $serversPath
            Status = "KeyNotPresent"
            EntriesRead = 0
        }
    }

    $eventLogNames = @(
        "Microsoft-Windows-TerminalServices-LocalSessionManager/Operational",
        "Microsoft-Windows-TerminalServices-RemoteConnectionManager/Operational"
    )

    $eventRecords = @()
    $eventLogStatus = @()
    $startTime = (Get-Date).AddDays(-30)

    foreach ($logName in $eventLogNames) {
        $eventIds = if ($logName -like "*LocalSessionManager*") {
            @(21, 22, 23, 24, 25)
        }
        else {
            @(1149)
        }

        try {
            $logInfo = Get-WinEvent -ListLog $logName -ErrorAction Stop

            if (-not $logInfo.IsEnabled) {
                $eventLogStatus += [PSCustomObject]@{
                    LogName = $logName
                    Status = "Disabled"
                    EventsRead = 0
                }
                continue
            }

            try {
                $events = @(Get-WinEvent -FilterHashtable @{
                    LogName = $logName
                    Id = $eventIds
                    StartTime = $startTime
                } -MaxEvents 100 -ErrorAction Stop)

                foreach ($event in $events) {
                    $eventRecords += [PSCustomObject]@{
                        Source = $logName
                        TimeCreated = $event.TimeCreated
                        EventID = $event.Id
                        RecordID = $event.RecordId
                        LevelDisplayName = $event.LevelDisplayName
                        Message = [string]$event.Message
                    }
                }

                $eventLogStatus += [PSCustomObject]@{
                    LogName = $logName
                    Status = "Success"
                    EventsRead = $events.Count
                }
            }
            catch {
                if ($_.Exception.Message -match 'No events were found') {
                    $eventLogStatus += [PSCustomObject]@{
                        LogName = $logName
                        Status = "NoMatchingEvents"
                        EventsRead = 0
                    }
                }
                else {
                    $eventLogStatus += [PSCustomObject]@{
                        LogName = $logName
                        Status = "QueryFailedOrAccessDenied"
                        EventsRead = 0
                    }
                }
            }
        }
        catch {
            $eventLogStatus += [PSCustomObject]@{
                LogName = $logName
                Status = "UnavailableOrAccessDenied"
                EventsRead = 0
            }
        }
    }

    [PSCustomObject]@{
        RegistrySources = @($registrySourceStatus)
        SavedRDPServers = @($registryEntries)
        SavedRDPServerCount = $registryEntries.Count
        EventLogs = @($eventLogStatus)
        EventRecords = @($eventRecords | Sort-Object TimeCreated -Descending)
        EventRecordCount = $eventRecords.Count
        EventQueryWindowDays = 30
        EventRecordLimitPerLog = 100
        EventIDNotes = "LocalSessionManager: 21 logon, 22 shell start, 23 logoff, 24 disconnect, 25 reconnect; RemoteConnectionManager: 1149 authentication succeeded."
        CollectionMode = "Read-only; local display only"
        TransmittedToReceiver = $false
    }
}

# ------------------------------------------------------------
# 9. ACTUAL RUN MRU REGISTRY HISTORY (READ-ONLY)
#
# Reads the current user's RunMRU key and honors MRUList order.
# The collected command history remains local only.
# ------------------------------------------------------------

function Get-ActualRunMRUHistory {

    $registryPath = "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\RunMRU"
    $entries = @()
    $status = "Unavailable"
    $mruOrder = ""

    if (-not (Test-Path -LiteralPath $registryPath)) {
        return [PSCustomObject]@{
            RegistryPath = $registryPath
            CollectionStatus = "KeyNotPresent"
            EntryCount = 0
            MRUList = ""
            Entries = @()
            CollectionMode = "Read-only; local display only"
            TransmittedToReceiver = $false
        }
    }

    try {
        $keyData = Get-ItemProperty -LiteralPath $registryPath -ErrorAction Stop
        $mruOrder = [string]$keyData.MRUList

        $valueProperties = @($keyData.PSObject.Properties | Where-Object {
            $_.Name -ne "PSPath" -and
            $_.Name -ne "PSParentPath" -and
            $_.Name -ne "PSChildName" -and
            $_.Name -ne "PSDrive" -and
            $_.Name -ne "PSProvider" -and
            $_.Name -ne "MRUList"
        })

        $orderedNames = @()
        foreach ($character in $mruOrder.ToCharArray()) {
            $valueName = [string]$character
            if ($valueProperties.Name -contains $valueName) {
                $orderedNames += $valueName
            }
        }

        # Include any values not referenced in MRUList, without inventing an order.
        foreach ($property in $valueProperties) {
            if ($orderedNames -notcontains $property.Name) {
                $orderedNames += $property.Name
            }
        }

        $position = 0
        foreach ($valueName in $orderedNames) {
            $property = $valueProperties | Where-Object { $_.Name -eq $valueName } |
                Select-Object -First 1

            if ($null -ne $property) {
                $position++
                $rawCommand = [string]$property.Value

                $entries += [PSCustomObject]@{
                    MRUPosition = $position
                    ValueName = $valueName
                    Command = ($rawCommand -replace '\\1$', '')
                    RawRegistryValue = $rawCommand
                    Source = "RunMRU Registry"
                }
            }
        }

        $status = "Success"
    }
    catch {
        $status = "AccessDeniedOrReadError"
    }

    [PSCustomObject]@{
        RegistryPath = $registryPath
        CollectionStatus = $status
        EntryCount = $entries.Count
        MRUList = [string]$mruOrder
        Entries = @($entries)
        CollectionMode = "Read-only; local display only"
        TransmittedToReceiver = $false
    }
}

# ------------------------------------------------------------
# 10. NETWORK ADAPTERS
# ------------------------------------------------------------

function Get-NetworkAdapterInventory {

    try {
        $adapters = Get-NetAdapter -ErrorAction Stop

        @($adapters | ForEach-Object {
            [PSCustomObject]@{
                Name = $_.Name
                InterfaceDescription = $_.InterfaceDescription
                Status = [string]$_.Status
                LinkSpeed = [string]$_.LinkSpeed
                MacAddress = $_.MacAddress
            }
        })
    }
    catch {
        Write-Warning "Unable to enumerate network adapters."
        @()
    }
}

# ------------------------------------------------------------
# 11. DISK SUMMARY
# ------------------------------------------------------------

function Get-DiskSummary {

    try {
        $disks = Get-CimInstance Win32_LogicalDisk `
            -Filter "DriveType=3" `
            -ErrorAction Stop

        @($disks | ForEach-Object {
            [PSCustomObject]@{
                DeviceID = $_.DeviceID
                SizeGB = [math]::Round($_.Size / 1GB, 2)
                FreeGB = [math]::Round($_.FreeSpace / 1GB, 2)
            }
        })
    }
    catch {
        Write-Warning "Unable to enumerate disks."
        @()
    }
}

# ------------------------------------------------------------
# 12. SYNTHETIC RDP TEST CASES
# Examples only. Not real connection history.
# ------------------------------------------------------------

function Get-SyntheticRDPTests {

    @(
        [PSCustomObject]@{
            TestID = "RDP-TEST-001"
            ExampleAddress = "192.0.2.10"
            IsSynthetic = $true
        }
        [PSCustomObject]@{
            TestID = "RDP-TEST-002"
            ExampleAddress = "198.51.100.20"
            IsSynthetic = $true
        }
    )
}

# ------------------------------------------------------------
# 13. SYNTHETIC RUN MRU TEST CASES
# Examples only. Not actual user activity.
# ------------------------------------------------------------

function Get-SyntheticRunMRUTests {

    @(
        [PSCustomObject]@{
            TestID = "MRU-TEST-001"
            ExampleCommand = "notepad.exe"
            IsSynthetic = $true
        }
        [PSCustomObject]@{
            TestID = "MRU-TEST-002"
            ExampleCommand = "calc.exe"
            IsSynthetic = $true
        }
    )
}

# ------------------------------------------------------------
# 14. SYNTHETIC HTTPS REPORT TRANSMISSION
#
# Only synthetic test fixtures are transmitted.
# Real local inventory is NOT transmitted.
# Normal TLS certificate validation remains enabled.
# ------------------------------------------------------------


function Send-SyntheticReport {

    $softwareTests = @(
        @{
            test_id  = "SOFT-TEST-001"
            name     = "Example Editor"
            version  = "1.0"
            synthetic = $true
        },
        @{
            test_id  = "SOFT-TEST-002"
            name     = "Example Network Tool"
            version  = "2.0"
            synthetic = $true
        }
    )

    $proxyTests = @(
        @{
            test_id  = "PROXY-TEST-001"
            mode     = "Disabled"
            synthetic = $true
        },
        @{
            test_id  = "PROXY-TEST-002"
            mode     = "Manual"
            example  = "proxy.example.invalid:8080"
            synthetic = $true
        }
    )

    $puttyTests = @(
        @{
            test_id = "PUTTY-TEST-001"
            session = "LAB-SSH-TEST-01"
            example_host = "192.0.2.25"
            port = 22
            protocol = "ssh"
            key_reference_configured = $true
            synthetic = $true
        },
        @{
            test_id = "PUTTY-TEST-002"
            session = "LAB-SSH-TEST-02"
            example_host = "198.51.100.25"
            port = 2222
            protocol = "ssh"
            key_reference_configured = $false
            synthetic = $true
        }
    )

    $rdpTests = @(
        @{
            test_id = "RDP-TEST-001"
            example_address = "192.0.2.10"
            synthetic = $true
        },
        @{
            test_id = "RDP-TEST-002"
            example_address = "198.51.100.20"
            synthetic = $true
        }
    )

    $mruTests = @(
        @{
            test_id = "MRU-TEST-001"
            example_command = "notepad.exe"
            synthetic = $true
        },
        @{
            test_id = "MRU-TEST-002"
            example_command = "calc.exe"
            synthetic = $true
        }
    )

    # Receiver accepts exactly these five top-level fields.
    $payload = [ordered]@{
        lab = "Windows Host Enumeration Safe Lab"
        report_type = "synthetic_test_report"
        timestamp = (Get-Date).ToUniversalTime().ToString("o")
        execution_status = "completed"

        synthetic_tests = @{
            software = @($softwareTests)
            proxy = @($proxyTests)
            putty_sessions = @($puttyTests)
            rdp_sessions = @($rdpTests)
            run_mru = @($mruTests)
        }
    }

    try {

        if ([string]::IsNullOrWhiteSpace($ReceiverURL)) {
            throw "ReceiverURL is not configured."
        }

        $json = $payload | ConvertTo-Json -Depth 10
        $body = [System.Text.Encoding]::UTF8.GetBytes($json)

        $response = Invoke-RestMethod `
            -Uri $ReceiverURL `
            -Method POST `
            -ContentType "application/json; charset=utf-8" `
            -Body $body `
            -TimeoutSec 20 `
            -ErrorAction Stop

        $success = ($response.status -eq "received")

        [PSCustomObject]@{
            Success        = $success
            ReceiverStatus = $response.status
            Storage        = $response.storage
            Count          = $response.count
            Error          = $null
        }
    }
    catch {

        $errorMessage = $_.Exception.Message

        if ($_.ErrorDetails.Message) {
            $errorMessage += " | Receiver: " + $_.ErrorDetails.Message
        }

        [PSCustomObject]@{
            Success        = $false
            ReceiverStatus = "failed"
            Storage        = $null
            Count          = $null
            Error          = $errorMessage
        }
    }
}

# ============================================================
# COLLECTION AND DISPLAY
# ============================================================

$Results = [ordered]@{}

# ------------------------------------------------------------
# 13. HOST INFORMATION
# ------------------------------------------------------------

Show-Section "HOST INFORMATION"

$Results.Host = Get-HostInformation
$Results.Host | Format-List

# ------------------------------------------------------------
# 14. LOCAL USER ACCOUNTS
# ------------------------------------------------------------

Show-Section "LOCAL USER ACCOUNTS"

$Results.Users = @(Get-LocalUserInventory)

Write-Host "Local user accounts found: $($Results.Users.Count)"
$Results.Users | Format-Table -AutoSize

# ------------------------------------------------------------
# 15. INSTALLED SOFTWARE
# ------------------------------------------------------------

Show-Section "INSTALLED SOFTWARE"

$Results.InstalledSoftware = @(Get-InstalledSoftware)

Write-Host "Installed software entries: $($Results.InstalledSoftware.Count)"

$Results.InstalledSoftware |
    Format-Table Name, Version, Publisher -AutoSize

# ------------------------------------------------------------
# 16. PROXY CONFIGURATION
# ------------------------------------------------------------

Show-Section "PROXY CONFIGURATION"

$Results.Proxy = Get-ProxyConfiguration
$Results.Proxy | Format-List

# ------------------------------------------------------------
# 17. PuTTY INSTALLATION STATUS
# ------------------------------------------------------------

$putty = Get-PuTTYInventory

Show-Section "PuTTY INSTALLATION STATUS"

$Results.PuTTYInstallation = [PSCustomObject]@{
    Installed = $putty.PuTTYInstalled
    InstallationSource = $putty.InstallationSource
    RegistrySessionsPathAvailable = $putty.RegistrySessionsPathAvailable
}

$Results.PuTTYInstallation | Format-List

if ($putty.ExecutableDetected) {
    Write-Host "PuTTY executable detected locally."
}

# ------------------------------------------------------------
# 18. PuTTY SAVED SESSION INVENTORY
# ------------------------------------------------------------

Show-Section "PuTTY SAVED SESSION INVENTORY"

$Results.PuTTYSessions = @($putty.Sessions)

Write-Host "Saved Sessions Found: $($putty.SessionCount)"

if ($putty.SessionCount -gt 0) {
    $Results.PuTTYSessions |
        Format-Table SessionName,
                     HostName,
                     PortNumber,
                     Protocol,
                     SSHProtocolVersion,
                     KeyReferenceConfigured,
                     SSHAgentEnabled,
                     AgentForwarding,
                     CompressionEnabled,
                     ProxyMethod,
                     ProxyPortConfigured,
                     TerminalType,
                     TerminalSpeed,
                     LoggingType,
                     X11Forwarding,
                     PortForwardingConfigured `
                     -AutoSize
}
else {
    Write-Host "No saved PuTTY sessions found."
}

# ------------------------------------------------------------
# 19. PuTTY KEY STATUS
# ------------------------------------------------------------

Show-Section "PuTTY SSH KEY STATUS"

$Results.PuTTYKeyStatus = $putty.KeyStatus
$Results.PuTTYKeyStatus | Format-List

Write-Host "Private key contents were not read."
Write-Host "Private key paths were not displayed or transmitted."

# ------------------------------------------------------------
# 20. RDP CONFIGURATION
# ------------------------------------------------------------

Show-Section "RDP CONFIGURATION"

$Results.RDPConfiguration = Get-RDPConfiguration

$Results.RDPConfiguration |
    Select-Object RDPDisabled,
                  RDPPort,
                  NLAEnabled,
                  RegistryCollectionStatus,
                  FirewallRuleCount,
                  ConfigurationModified |
    Format-List

Write-Host "RDP Firewall Rules:"
$Results.RDPConfiguration.FirewallRules |
    Format-Table DisplayName, Enabled, Profile, Direction, Action -AutoSize

Write-Host "RDP configuration was inspected only."
Write-Host "No RDP or firewall settings were modified."

# ------------------------------------------------------------
# 21. RDP EVENT LOG METADATA
# ------------------------------------------------------------

Show-Section "RDP EVENT LOG METADATA"

$Results.RDPEventLogs = @(Get-RDPEventLogMetadata)

$Results.RDPEventLogs |
    Format-Table LogName, Available, RecordCount, IsEnabled, CollectionStatus `
    -AutoSize

Write-Host "Event-log metadata collected."

# ------------------------------------------------------------
# 22. ACTUAL RDP SESSION HISTORY
# ------------------------------------------------------------

Show-Section "ACTUAL RDP SESSION HISTORY (LOCAL READ-ONLY)"

$Results.ActualRDPHistory = Get-ActualRDPHistory

Write-Host "Saved RDP client registry entries found: $($Results.ActualRDPHistory.SavedRDPServerCount)"
Write-Host "Relevant RDP event records found: $($Results.ActualRDPHistory.EventRecordCount)"
Write-Host "RDP registry source status:"
$Results.ActualRDPHistory.RegistrySources | Format-Table RegistryPath, Status, EntriesRead -AutoSize
Write-Host "Event-log query window: last $($Results.ActualRDPHistory.EventQueryWindowDays) days"

if ($Results.ActualRDPHistory.SavedRDPServerCount -gt 0) {
    Write-Host ""
    Write-Host "Saved RDP client targets (registry artifacts; not proof by themselves of a successful connection):"
    $Results.ActualRDPHistory.SavedRDPServers |
        Format-Table Server, UsernameHint, MRUValueName, Source -AutoSize
}
else {
    Write-Host "No saved RDP client targets were found in this user's registry key."
}

Write-Host ""
Write-Host "RDP event-log query status:"
$Results.ActualRDPHistory.EventLogs |
    Format-Table LogName, Status, EventsRead -AutoSize

if ($Results.ActualRDPHistory.EventRecordCount -gt 0) {
    Write-Host ""
    Write-Host "Relevant RDP event records (newest first):"
    $Results.ActualRDPHistory.EventRecords |
        Format-List TimeCreated, Source, EventID, RecordID, Message
}
else {
    Write-Host "No matching RDP event records were returned for the selected period."
}

Write-Host "Actual RDP history is displayed locally only; it is not transmitted to Kali."

# ------------------------------------------------------------
# 23. ACTUAL RUN MRU HISTORY
# ------------------------------------------------------------

Show-Section "ACTUAL RUN MRU HISTORY (LOCAL READ-ONLY)"

$Results.ActualRunMRU = Get-ActualRunMRUHistory

Write-Host "Run MRU registry status: $($Results.ActualRunMRU.CollectionStatus)"
Write-Host "Actual Run MRU entries found: $($Results.ActualRunMRU.EntryCount)"

if ($Results.ActualRunMRU.EntryCount -gt 0) {
    $Results.ActualRunMRU.Entries |
        Format-Table MRUPosition, ValueName, Command, Source -Wrap -AutoSize
}
else {
    Write-Host "No Run MRU entries were returned. The key may be empty, absent, or inaccessible."
}

Write-Host "Actual Run MRU history is displayed locally only; it is not transmitted to Kali."

# ------------------------------------------------------------
# 24. NETWORK ADAPTERS
# ------------------------------------------------------------

Show-Section "NETWORK ADAPTERS"

$Results.NetworkAdapters = @(Get-NetworkAdapterInventory)
$Results.NetworkAdapters | Format-Table -AutoSize

# ------------------------------------------------------------
# 25. DISK SUMMARY
# ------------------------------------------------------------

Show-Section "DISK SUMMARY"

$Results.Disks = @(Get-DiskSummary)
$Results.Disks | Format-Table -AutoSize

# ------------------------------------------------------------
# 26. SYNTHETIC RDP TEST CASES
# ------------------------------------------------------------

Show-Section "SYNTHETIC RDP TEST CASES"

$rdp = @(Get-SyntheticRDPTests)
$rdp | Format-Table -AutoSize

# ------------------------------------------------------------
# 27. SYNTHETIC RUN MRU TEST CASES
# ------------------------------------------------------------

Show-Section "SYNTHETIC RUN MRU TEST CASES"

$mru = @(Get-SyntheticRunMRUTests)
$mru | Format-Table -AutoSize

$Results.SyntheticActivity = [PSCustomObject]@{
    RDPTests = $rdp
    RunMRUTests = $mru
    ActualRDPHistoryCollectedLocally = $true
    ActualRunMRUCollectedLocally = $true
    RealUserActivityTransmitted = $false
}

Write-Host ""
Write-Host "Actual RDP history collected locally: True"
Write-Host "Actual Run MRU history collected locally: True"
Write-Host "Real user activity transmitted: False" -ForegroundColor Green

# ------------------------------------------------------------
# 28. HTTPS NETWORK TRANSMISSION
# ------------------------------------------------------------

Show-Section "HTTPS NETWORK TRANSMISSION"

$Results.NetworkTest = Send-SyntheticReport

if ($Results.NetworkTest.Success) {
    Write-Host "HTTPS transmission successful." -ForegroundColor Green
    Write-Host "Receiver status: $($Results.NetworkTest.ReceiverStatus)"
    Write-Host "Storage: $($Results.NetworkTest.Storage)"
    Write-Host "Count: $($Results.NetworkTest.Count)"
}
else {
    Write-Host "HTTPS transmission failed." -ForegroundColor Red
    Write-Host $Results.NetworkTest.Error -ForegroundColor Yellow
}

# ------------------------------------------------------------
# 29. SCOPE AND EXECUTION METADATA
# ------------------------------------------------------------

$Results.Timestamp = (Get-Date).ToString("o")
$Results.PersistentReportWritten = $false

$Results.Scope = [PSCustomObject]@{
    LocalInventoryDisplayedOnWindowsOnly = $true
    OnlySyntheticMetadataTransmitted = $true

    RDPConfigurationReadOnly = $true
    RDPEventLogMetadataLocalOnly = $true
    ActualRDPHistoryCollectedLocally = $true
    ActualRDPHistoryTransmitted = $false

    PuTTYSessionMetadataLocalOnly = $true
    PuTTYKeyReferenceStatusCollected = $true
    PrivateKeyContentsRead = $false
    PrivateKeyPathsDisplayed = $false

    ActualRunMRUCollectedLocally = $true
    ActualRunMRUTransmitted = $false
    SyntheticRDPAndRunMRUTestFixturesTransmitted = $true
    RealUserActivityTransmitted = $false
    ConfigurationModified = $false
}

# ------------------------------------------------------------
# 30. FINAL SUMMARY
# ------------------------------------------------------------

Show-Section "LOCAL ENUMERATION SUMMARY"

$Results.Summary = [PSCustomObject]@{
    Hostname = $Results.Host.Hostname

    UserAccountsFound = $Results.Users.Count
    InstalledSoftwareFound = $Results.InstalledSoftware.Count

    ProxyEnabled = $Results.Proxy.ProxyEnabled

    PuTTYInstalled = $putty.PuTTYInstalled
    PuTTYSessionsFound = $putty.SessionCount
    PuTTYSessionsWithKeyReference = (
        $putty.KeyStatus.SessionsWithKeyReference
    )

    RDPDisabled = $Results.RDPConfiguration.RDPDisabled
    RDPPort = $Results.RDPConfiguration.RDPPort
    NLAEnabled = $Results.RDPConfiguration.NLAEnabled
    RDPFirewallRulesFound = $Results.RDPConfiguration.FirewallRuleCount
    RDPEventLogsChecked = $Results.RDPEventLogs.Count
    ActualRDPSavedRegistryEntriesFound = $Results.ActualRDPHistory.SavedRDPServerCount
    ActualRDPEventRecordsFound = $Results.ActualRDPHistory.EventRecordCount
    ActualRunMRUEntriesFound = $Results.ActualRunMRU.EntryCount

    NetworkAdaptersFound = $Results.NetworkAdapters.Count
    DiskDrivesFound = $Results.Disks.Count

    SyntheticRDPTests = $rdp.Count
    SyntheticRunMRUTests = $mru.Count

    HTTPSNetworkTest = $Results.NetworkTest.Success
    PersistentReportWritten = $false
}

$Results.Summary | Format-List

# ------------------------------------------------------------
# 31. FINAL IN-MEMORY JSON REPORT
# ------------------------------------------------------------

Show-Section "FINAL IN-MEMORY JSON REPORT"

$FinalJSON = [PSCustomObject]$Results |
    ConvertTo-Json -Depth 12

Write-Output $FinalJSON

Write-Host ""
Write-Host "==========================================================" -ForegroundColor Cyan
Write-Host " ENUMERATION COMPLETED"
Write-Host "==========================================================" -ForegroundColor Cyan

```

### Step 8 — Execute the Windows Enumeration Script

Open PowerShell and navigate to the project directory:

```powershell
cd C:\Windows-Host-Enumeration-Lab
```

Execute:

```powershell
.\scripts\Windows-Host-Enumeration.ps1
```

### Step 9 — Implement Synthetic HTTPS Reporting on kali

The script sends the report using an HTTPS POST request to:

```text
https://192.168.1.14:8443/lab-report
```

Only synthetic test metadata is transmitted.

### Step 10 - Open Windows PowerShell

Navigate to the project directory:

```powershell
cd C:\Windows-Host-Enumeration-Lab
```

### Step 11 - Implement Actual RDP Session History Collection

Added the `Get-ActualRDPHistory` function to the PowerShell script.

The function reads the actual RDP-related Registry locations:

```powershell
HKCU:\Software\Microsoft\Terminal Server Client\Default
```

```powershell
HKCU:\Software\Microsoft\Terminal Server Client\Servers
```

It also collects events from the following Windows Event Logs:

```powershell
Microsoft-Windows-TerminalServices-LocalSessionManager/Operational
```

```powershell
Microsoft-Windows-TerminalServices-RemoteConnectionManager/Operational
```

The function uses the following event IDs:

- LocalSessionManager: 21, 22, 23, 24, 25
- RemoteConnectionManager: 1149

The collection is read-only and retrieves relevant records from the previous 30 days, with a limit of 100 records per log.

### Step 12 - Implement Actual Run MRU Collection

Added the `Get-ActualRunMRUHistory` function to read actual previously executed commands from the Windows Registry.

Registry location:

```powershell
HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\RunMRU
```

The function retrieves the registry values and follows the `MRUList` ordering.

It also records the collection status and number of actual entries found.

### Step 13 - Save and Execute the Updated Script

Save the updated PowerShell script:

```text
Ctrl + S
```

Return to PowerShell and execute:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Run the updated script:

```powershell
.\scripts\Windows-Host-Enumeration.ps1
```

The script collects the actual RDP history and Run MRU entries as part of the enumeration process.

### Step 14 - Verify Actual RDP Event Log Collection

The RDP Event Log metadata was checked using:

```powershell
Get-WinEvent -ListLog "Microsoft-Windows-TerminalServices-LocalSessionManager/Operational"
```

```powershell
Get-WinEvent -ListLog "Microsoft-Windows-TerminalServices-RemoteConnectionManager/Operational"
```

The logs were available and enabled.

The updated script successfully retrieved actual RDP-related event records from the Windows host.

### Step 15 - Verify Actual Run MRU Registry Entries

The Run MRU registry key was checked using:

```powershell
$RunMRUPath = "HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\RunMRU"
```

```powershell
Test-Path $RunMRUPath
```

Read the registry values:

```powershell
Get-ItemProperty -Path $RunMRUPath
```

The actual collection returned two entries:

- `calc.exe`
- `notepad.exe`

Collection status: `Success`.

### Step 16 - Verify the Kali Linux HTTPS Receiver

Switch to the Kali Linux terminal and navigate to the project directory:

```bash
cd ~/Windows-Host-Enumeration-Lab
```

Query the HTTPS receiver:

```bash
curl -k https://127.0.0.1:8443/lab-results
```

The receiver returned two successfully received synthetic test reports.

The reports showed:

```json
{
    "count": 2,
    "storage": "memory_only"
}
```

The report payload included:

```json
{
    "report_type": "synthetic_test_report",
    "execution_status": "completed"
}
```

Synthetic test data was kept separate from the actual RDP history and Run MRU information collected locally on Windows.

The updated PowerShell script completed successfully and displayed:

```text
ENUMERATION COMPLETED
```
---

## My Solution:

[View My Solution:](https://youtu.be/zG-l7qBKMQw)

---
