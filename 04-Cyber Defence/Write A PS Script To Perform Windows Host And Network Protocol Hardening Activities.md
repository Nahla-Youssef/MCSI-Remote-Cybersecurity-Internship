# Cyber Defence: Write A PS Script To Perform Windows Host And Network Protocol Hardening Activities

---

## Objective

- Disable Windows Script Host (WSH).
- Block untrusted fonts.
- Detect and count local administrators.
- Disable WPAD.
- Disable NetBIOS over TCP/IP.
- Disable LLMNR.
- Configure Lanman authentication to a secure setting.
- Disable WDigest credential caching.
- Remove SMBv1 support.

---

## Tools and Technologies

- **Operating System:** Windows 10 Pro
- **Virtualization:** Oracle VirtualBox
- **Scripting Language:** Windows PowerShell
- **Remote Administration:** PowerShell Remoting (WinRM)
- **Network Configuration:** VirtualBox Internal Network
- **Network Protocol:** TCP/5985 (WinRM HTTP)
- **Security Configuration:** Windows Registry
- **Firewall Management:** Windows Defender Firewall
- **Windows Features:** SMBv1 Optional Feature

### Lab Environment

| Configuration | VM1 – Controller | VM2 – Remote Target |
|---|---|---|
| Operating System | Windows 10 Pro | Windows 10 Pro |
| IP Address | 10.10.10.7 | 10.10.10.9 |
| Subnet Mask | 255.255.255.0 | 255.255.255.0 |
| Network | HardeningLabNet | HardeningLabNet |
| Username | nahla | nahla |

Both virtual machines were configured on the same subnet:

`10.10.10.0/24`

VM1 `10.10.10.7`

VM2 `10.10.10.9`

---

## Steps

### Step 1: Verify Network Connectivity

The first step was to verify connectivity between the two Windows virtual machines.

From VM1, execute:

```powershell
Test-Connection 10.10.10.9
```

Test the WinRM TCP port:

```powershell
Test-NetConnection 10.10.10.9 -Port 5985
```

Expected result:

```text
TcpTestSucceeded : True
```

### Step 2: Configure PowerShell Remoting

Configure the remote machine to accept PowerShell Remoting connections.

The inbound firewall rule on VM2 allows WinRM traffic from VM1:

```powershell
New-NetFirewallRule `
    -Name "Allow-WinRM-From-VM1" `
    -DisplayName "Allow WinRM from VM1" `
    -Direction Inbound `
    -Protocol TCP `
    -LocalPort 5985 `
    -RemoteAddress 10.10.10.7 `
    -Action Allow `
    -Profile Any
```

On VM1, configure TrustedHosts:

```powershell
Set-Item WSMan:\localhost\Client\TrustedHosts `
    -Value "10.10.10.9" -Force
```

Verify the remote WinRM listener:

```powershell
Test-WSMan 10.10.10.9
```

Test remote PowerShell execution:

```powershell
$Credential = Get-Credential

Invoke-Command -ComputerName 10.10.10.9 `
    -Credential $Credential `
    -ScriptBlock {
        hostname
        whoami
        Get-Service WinRM | Select-Object Name, Status
    }
```

Successful execution confirms that VM1 can remotely manage VM2.

### Step 3: Prepare the PowerShell Script

The PowerShell script was developed on VM1:

```text
C:\Windows-Hardening-Lab\Windows-Hardening.ps1
```

```powershell
<#
Windows Host and Network Hardening
Cyber Defense Training Lab
VM 1 -> 10.10.10.7
VM 2 -> 10.10.10.9
#>

[CmdletBinding()]
param(
    [string]$ComputerIP,

    [switch]$DisableWSH,
    [switch]$BlockUntrustedFonts,
    [switch]$CountLocalAdmins,
    [switch]$DisableWPAD,
    [switch]$DisableNetBIOS,
    [switch]$DisableLLMNR,
    [switch]$SecureLanman,
    [switch]$DisableWDigest,
    [switch]$RemoveSMBv1,

    [switch]$All,
    [switch]$Validate,
    [switch]$Help
)

# --------------------------------------------------
# BLOCK 1: Help menu
# Displays usage information and available switches.
# --------------------------------------------------

if ($Help) {
    Write-Host "`nWINDOWS HARDENING SCRIPT" -ForegroundColor Cyan
    Write-Host "Usage:"
    Write-Host ".\Windows-Hardening.ps1 -All"
    Write-Host ".\Windows-Hardening.ps1 -All -ComputerIP 192.168.1.11"
    Write-Host "`nIndividual switches:"
    Write-Host "-DisableWSH"
    Write-Host "-BlockUntrustedFonts"
    Write-Host "-CountLocalAdmins"
    Write-Host "-DisableWPAD"
    Write-Host "-DisableNetBIOS"
    Write-Host "-DisableLLMNR"
    Write-Host "-SecureLanman"
    Write-Host "-DisableWDigest"
    Write-Host "-RemoveSMBv1"
    Write-Host "`nOther switches:"
    Write-Host "-All"
    Write-Host "-Validate"
    Write-Host "-ComputerIP <IP>"
    Write-Host "-Help"
    return
}

# --------------------------------------------------
# BLOCK 2: Select requested hardening operations.
# -All enables every operation.
# --------------------------------------------------

if ($All) {
    $DisableWSH = $true
    $BlockUntrustedFonts = $true
    $CountLocalAdmins = $true
    $DisableWPAD = $true
    $DisableNetBIOS = $true
    $DisableLLMNR = $true
    $SecureLanman = $true
    $DisableWDigest = $true
    $RemoveSMBv1 = $true
    $Validate = $true
}

$Options = @{
    DisableWSH          = [bool]$DisableWSH
    BlockUntrustedFonts = [bool]$BlockUntrustedFonts
    CountLocalAdmins    = [bool]$CountLocalAdmins
    DisableWPAD         = [bool]$DisableWPAD
    DisableNetBIOS      = [bool]$DisableNetBIOS
    DisableLLMNR        = [bool]$DisableLLMNR
    SecureLanman        = [bool]$SecureLanman
    DisableWDigest      = [bool]$DisableWDigest
    RemoveSMBv1         = [bool]$RemoveSMBv1
    Validate            = [bool]$Validate
}

if (-not ($Options.Values -contains $true)) {
    Write-Host "No operation selected. Use -Help for instructions." -ForegroundColor Yellow
    return
}

# --------------------------------------------------
# BLOCK 3: Main hardening function.
# This block runs locally or through Invoke-Command.
# --------------------------------------------------

$HardeningBlock = {

    param(
        [bool]$DisableWSH,
        [bool]$BlockUntrustedFonts,
        [bool]$CountLocalAdmins,
        [bool]$DisableWPAD,
        [bool]$DisableNetBIOS,
        [bool]$DisableLLMNR,
        [bool]$SecureLanman,
        [bool]$DisableWDigest,
        [bool]$RemoveSMBv1,
        [bool]$Validate
    )

    # Require administrator privileges.
    $identity = [Security.Principal.WindowsIdentity]::GetCurrent()
    $principal = New-Object Security.Principal.WindowsPrincipal($identity)

    if (-not $principal.IsInRole(
        [Security.Principal.WindowsBuiltInRole]::Administrator
    )) {
        throw "Administrator privileges are required."
    }

    $LogDirectory = "C:\Windows-Hardening-Lab-Logs"

    New-Item -ItemType Directory -Path $LogDirectory -Force |
        Out-Null

    $LogFile = Join-Path $LogDirectory "Hardening-Results.txt"

    function Write-Result {
        param(
            [string]$Name,
            [string]$Status,
            [string]$Details
        )

        $Message = "$(Get-Date -Format 'yyyy-MM-dd HH:mm:ss') | $Name | $Status | $Details"

        Write-Host $Message

        Add-Content -Path $LogFile -Value $Message
    }

    function Set-RegistryDWORD {
        param(
            [string]$Path,
            [string]$Name,
            [int]$Value
        )

        if (-not (Test-Path $Path)) {
            New-Item -Path $Path -Force | Out-Null
        }

        New-ItemProperty `
            -Path $Path `
            -Name $Name `
            -Value $Value `
            -PropertyType DWord `
            -Force | Out-Null
    }

    Write-Host "`nStarting Windows Hardening..." -ForegroundColor Cyan

    Write-Result "HOST" "INFO" $env:COMPUTERNAME

    # --------------------------------------------------
    # BLOCK 4: Disable Windows Script Host.
    # Prevents Windows Script Host scripts from running.
    # --------------------------------------------------

    if ($DisableWSH) {
        try {
            $Path = "HKLM:\SOFTWARE\Microsoft\Windows Script Host\Settings"

            Set-RegistryDWORD -Path $Path -Name "Enabled" -Value 0

            $Value = (Get-ItemProperty -Path $Path).Enabled

            if ($Value -eq 0) {
                Write-Result "Windows Script Host" "PASS" "Disabled"
            }
            else {
                Write-Result "Windows Script Host" "FAIL" "Unexpected registry value"
            }
        }
        catch {
            Write-Result "Windows Script Host" "ERROR" $_.Exception.Message
        }
    }

    # --------------------------------------------------
    # BLOCK 5: Block untrusted fonts.
    # Preserve existing mitigation bits and enable
    # the documented system-wide font-blocking bit.
    # --------------------------------------------------

    if ($BlockUntrustedFonts) {
        try {
            $Path = "HKLM:\SYSTEM\CurrentControlSet\Control\Session Manager\Kernel"

            if (-not (Test-Path $Path)) {
                New-Item -Path $Path -Force | Out-Null
            }

            $Existing = (Get-ItemProperty -Path $Path `
                -Name MitigationOptions -ErrorAction SilentlyContinue).MitigationOptions

            [uint64]$Current = 0

            if ($null -ne $Existing) {
                $Current = [uint64]$Existing
            }

            [uint64]$FontBlockBit = [Convert]::ToUInt64(
                "1000000000000", 16
            )

            [uint64]$NewValue = $Current -bor $FontBlockBit

            New-ItemProperty `
                -Path $Path `
                -Name MitigationOptions `
                -Value $NewValue `
                -PropertyType QWord `
                -Force | Out-Null

            Write-Result "Untrusted Fonts" "PASS" "Blocking mitigation enabled; reboot required"
        }
        catch {
            Write-Result "Untrusted Fonts" "ERROR" $_.Exception.Message
        }
    }

    # --------------------------------------------------
    # BLOCK 6: Detect local administrators.
    # Uses the built-in Administrators group SID.
    # --------------------------------------------------

    if ($CountLocalAdmins) {
        try {
            $AdminGroup = Get-LocalGroup -SID "S-1-5-32-544"

            $Members = @(Get-LocalGroupMember -Group $AdminGroup.Name)

            $Count = $Members.Count

            Write-Result "Local Administrators" "INFO" "Count: $Count"

            $Members | ForEach-Object {
                Write-Result "Administrator Member" "INFO" $_.Name
            }
        }
        catch {
            Write-Result "Local Administrators" "ERROR" $_.Exception.Message
        }
    }

    # --------------------------------------------------
    # BLOCK 7: Disable WPAD.
    # Prevents WinHTTP automatic proxy discovery.
    # --------------------------------------------------

    if ($DisableWPAD) {
        try {
            $Path = "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Internet Settings\WinHttp"

            Set-RegistryDWORD -Path $Path -Name "DisableWpad" -Value 1

            $Value = (Get-ItemProperty -Path $Path).DisableWpad

            if ($Value -eq 1) {
                Write-Result "WPAD" "PASS" "Disabled"
            }
            else {
                Write-Result "WPAD" "FAIL" "Validation failed"
            }
        }
        catch {
            Write-Result "WPAD" "ERROR" $_.Exception.Message
        }
    }

    # --------------------------------------------------
    # BLOCK 8: Disable NetBIOS over TCP/IP.
    # Applies to all IP-enabled network adapters.
    # --------------------------------------------------

    if ($DisableNetBIOS) {
        try {
            $Adapters = Get-CimInstance Win32_NetworkAdapterConfiguration |
                Where-Object { $_.IPEnabled -eq $true }

            foreach ($Adapter in $Adapters) {
                $Result = Invoke-CimMethod `
                    -InputObject $Adapter `
                    -MethodName SetTcpipNetbios `
                    -Arguments @{ TcpipNetbiosOptions = 2 }

                if ($Result.ReturnValue -eq 0 -or
                    $Result.ReturnValue -eq 1) {

                    Write-Result "NetBIOS" "PASS" "Disabled on $($Adapter.Description); return code $($Result.ReturnValue)"
                }
                else {
                    Write-Result "NetBIOS" "FAIL" "Adapter $($Adapter.Description); return code $($Result.ReturnValue)"
                }
            }
        }
        catch {
            Write-Result "NetBIOS" "ERROR" $_.Exception.Message
        }
    }

    # --------------------------------------------------
    # BLOCK 9: Disable LLMNR.
    # EnableMulticast = 0 disables multicast name resolution.
    # --------------------------------------------------

    if ($DisableLLMNR) {
        try {
            $Path = "HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient"

            Set-RegistryDWORD -Path $Path -Name "EnableMulticast" -Value 0

            $Value = (Get-ItemProperty -Path $Path).EnableMulticast

            if ($Value -eq 0) {
                Write-Result "LLMNR" "PASS" "Disabled"
            }
            else {
                Write-Result "LLMNR" "FAIL" "Validation failed"
            }
        }
        catch {
            Write-Result "LLMNR" "ERROR" $_.Exception.Message
        }
    }

    # --------------------------------------------------
    # BLOCK 10: Configure secure Lanman authentication.
    # Level 5: Send NTLMv2 response only; refuse LM and NTLM.
    # --------------------------------------------------

    if ($SecureLanman) {
        try {
            $Path = "HKLM:\SYSTEM\CurrentControlSet\Control\Lsa"

            Set-RegistryDWORD -Path $Path `
                -Name "LmCompatibilityLevel" `
                -Value 5

            $Value = (Get-ItemProperty -Path $Path).LmCompatibilityLevel

            if ($Value -eq 5) {
                Write-Result "Lanman Authentication" "PASS" "Level 5 configured"
            }
            else {
                Write-Result "Lanman Authentication" "FAIL" "Validation failed"
            }
        }
        catch {
            Write-Result "Lanman Authentication" "ERROR" $_.Exception.Message
        }
    }

    # --------------------------------------------------
    # BLOCK 11: Disable WDigest credential caching.
    # UseLogonCredential = 0.
    # --------------------------------------------------

    if ($DisableWDigest) {
        try {
            $Path = "HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\WDigest"

            Set-RegistryDWORD -Path $Path `
                -Name "UseLogonCredential" `
                -Value 0

            $Value = (Get-ItemProperty -Path $Path).UseLogonCredential

            if ($Value -eq 0) {
                Write-Result "WDigest" "PASS" "Credential caching disabled"
            }
            else {
                Write-Result "WDigest" "FAIL" "Validation failed"
            }
        }
        catch {
            Write-Result "WDigest" "ERROR" $_.Exception.Message
        }
    }

    # --------------------------------------------------
    # BLOCK 12: Remove SMBv1 optional feature.
    # No immediate restart is forced.
    # --------------------------------------------------

    if ($RemoveSMBv1) {
        try {
            $Feature = Get-WindowsOptionalFeature `
                -Online `
                -FeatureName SMB1Protocol `
                -ErrorAction Stop

            if ($Feature.State -ne "Disabled") {
                Disable-WindowsOptionalFeature `
                    -Online `
                    -FeatureName SMB1Protocol `
                    -NoRestart `
                    -ErrorAction Stop | Out-Null
            }

            $Check = Get-WindowsOptionalFeature `
                -Online `
                -FeatureName SMB1Protocol

            if ($Check.State -eq "Disabled") {
                Write-Result "SMBv1" "PASS" "Optional feature disabled; reboot may be required"
            }
            else {
                Write-Result "SMBv1" "FAIL" "Current state: $($Check.State)"
            }
        }
        catch {
            Write-Result "SMBv1" "ERROR" $_.Exception.Message
        }
    }

    # --------------------------------------------------
    # BLOCK 13: Validation summary.
    # Reports current values of important settings.
    # --------------------------------------------------

    if ($Validate) {
        Write-Host "`nVALIDATION SUMMARY" -ForegroundColor Cyan

        $Checks = @(
            @{
                Name = "Windows Script Host"
                Path = "HKLM:\SOFTWARE\Microsoft\Windows Script Host\Settings"
                Property = "Enabled"
                Expected = 0
            },
            @{
                Name = "WPAD"
                Path = "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Internet Settings\WinHttp"
                Property = "DisableWpad"
                Expected = 1
            },
            @{
                Name = "LLMNR"
                Path = "HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient"
                Property = "EnableMulticast"
                Expected = 0
            },
            @{
                Name = "Lanman"
                Path = "HKLM:\SYSTEM\CurrentControlSet\Control\Lsa"
                Property = "LmCompatibilityLevel"
                Expected = 5
            },
            @{
                Name = "WDigest"
                Path = "HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\WDigest"
                Property = "UseLogonCredential"
                Expected = 0
            }
        )

        foreach ($Check in $Checks) {
            try {
                $Actual = (Get-ItemProperty `
                    -Path $Check.Path `
                    -Name $Check.Property `
                    -ErrorAction Stop).$($Check.Property)

                if ($Actual -eq $Check.Expected) {
                    Write-Result $Check.Name "PASS" "Expected value confirmed"
                }
                else {
                    Write-Result $Check.Name "FAIL" "Actual value: $Actual"
                }
            }
            catch {
                Write-Result $Check.Name "FAIL" "Setting missing or unreadable"
            }
        }

        try {
            $FontValue = (Get-ItemProperty `
                -Path "HKLM:\SYSTEM\CurrentControlSet\Control\Session Manager\Kernel" `
                -Name MitigationOptions `
                -ErrorAction Stop).MitigationOptions

            [uint64]$FontBlockBit = [Convert]::ToUInt64(
                "1000000000000", 16
            )

            if (([uint64]$FontValue -band $FontBlockBit) -ne 0) {
                Write-Result "Untrusted Fonts" "PASS" "Blocking bit confirmed"
            }
            else {
                Write-Result "Untrusted Fonts" "FAIL" "Blocking bit not set"
            }
        }
        catch {
            Write-Result "Untrusted Fonts" "FAIL" "Unable to verify"
        }

        try {
            $SmbCheck = Get-WindowsOptionalFeature `
                -Online -FeatureName SMB1Protocol

            if ($SmbCheck.State -eq "Disabled") {
                Write-Result "SMBv1" "PASS" "Feature disabled"
            }
            else {
                Write-Result "SMBv1" "FAIL" "State: $($SmbCheck.State)"
            }
        }
        catch {
            Write-Result "SMBv1" "ERROR" $_.Exception.Message
        }

        try {
            $NetBIOSCheck = Get-CimInstance Win32_NetworkAdapterConfiguration |
                Where-Object { $_.IPEnabled -eq $true }

            foreach ($Adapter in $NetBIOSCheck) {
                if ($Adapter.TcpipNetbiosOptions -eq 2) {
                    Write-Result "NetBIOS" "PASS" $Adapter.Description
                }
                else {
                    Write-Result "NetBIOS" "FAIL" "$($Adapter.Description): $($Adapter.TcpipNetbiosOptions)"
                }
            }
        }
        catch {
            Write-Result "NetBIOS" "ERROR" $_.Exception.Message
        }
    }

    Write-Host "`nHardening execution completed." -ForegroundColor Green
    Write-Host "Results: $LogFile" -ForegroundColor Cyan
}

# --------------------------------------------------
# BLOCK 14: Execute locally or remotely.
# Remote execution uses the supplied IP and credentials.
# --------------------------------------------------

if ($ComputerIP) {

    Write-Host "Remote target: $ComputerIP" -ForegroundColor Cyan

    $Credential = Get-Credential -Message "Enter administrator credentials for the remote Windows machine"

    Invoke-Command `
        -ComputerName $ComputerIP `
        -Credential $Credential `
        -ScriptBlock $HardeningBlock `
        -ArgumentList @(
            $Options.DisableWSH,
            $Options.BlockUntrustedFonts,
            $Options.CountLocalAdmins,
            $Options.DisableWPAD,
            $Options.DisableNetBIOS,
            $Options.DisableLLMNR,
            $Options.SecureLanman,
            $Options.DisableWDigest,
            $Options.RemoveSMBv1,
            $Options.Validate
        )
}
else {

    Write-Host "Local target: $env:COMPUTERNAME" -ForegroundColor Cyan

    & $HardeningBlock @Options
}
```

Navigate to the project directory:

```powershell
cd C:\Windows-Hardening-Lab
```

Allow script execution for the current PowerShell process:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass -Force
```

The script provides the following command switches:

| Switch | Description |
|---|---|
| `-DisableWSH` | Disable Windows Script Host |
| `-BlockUntrustedFonts` | Block untrusted fonts |
| `-CountLocalAdmins` | Count local administrators |
| `-DisableWPAD` | Disable WPAD |
| `-DisableNetBIOS` | Disable NetBIOS |
| `-DisableLLMNR` | Disable LLMNR |
| `-SecureLanman` | Configure secure Lanman authentication |
| `-DisableWDigest` | Disable WDigest |
| `-RemoveSMBv1` | Disable SMBv1 support |
| `-All` | Execute all hardening activities |
| `-Validate` | Validate hardening configurations |
| `-Help` | Display the help menu |
| `-ComputerIP` | Specify a remote machine IP address |

### Step 4: Display the Help Menu

Display the script's help menu:

```powershell
.\Windows-Hardening.ps1 -Help
```

The help menu displays the available command switches and execution options.

### Step 5: Execute Hardening on the Local Machine (VM1)

Execute all hardening activities on VM1:

```powershell
.\Windows-Hardening.ps1 -All
```

The script performs the required host and network hardening activities and executes its validation functionality.

The local execution results are stored in:

```text
C:\Windows-Hardening-Lab-Logs\Hardening-Results.txt
```

### Step 6: Execute Hardening on the Remote Machine (VM2)

From VM1, execute the script against VM2 by specifying its IP address:

```powershell
.\Windows-Hardening.ps1 -All -ComputerIP 10.10.10.9
```

When prompted, provide the remote Windows credentials:

```text
Username: DESKTOP-OG0BHKD\nahla
Password: [Remote account password]
```

The script uses PowerShell Remoting to execute all hardening activities on VM2.

The remote execution results are stored on VM2:

```text
C:\Windows-Hardening-Lab-Logs\Hardening-Results.txt
```

### Step 7: Audit and Clean Up Local Administrators on VM2

Audit the local Administrators group remotely:

```powershell
Invoke-Command -ComputerName 10.10.10.9 `
    -Credential $Credential `
    -ScriptBlock {

    $AdminGroup = Get-LocalGroup -SID "S-1-5-32-544"

    Get-LocalGroupMember -Group $AdminGroup.Name |
        Format-Table Name, ObjectClass
}
```

The initial audit identified test accounts and groups in the Administrators group.

The unauthorized test accounts and groups were removed from the Administrators group, and the test accounts were disabled.

The cleanup was performed remotely:

```powershell
Invoke-Command -ComputerName 10.10.10.9 `
    -Credential $Credential `
    -ScriptBlock {

    $AdminGroup = Get-LocalGroup -SID "S-1-5-32-544"

    Remove-LocalGroupMember `
        -Group $AdminGroup.Name `
        -Member @("backdoor","hacker","TestGroup1","TestGroup2") `
        -ErrorAction Stop

    $TestAccounts = @(
        "backdoor",
        "hacker",
        "LabBackdoorDemo",
        "tempadmin1",
        "tempadmin2"
    )

    foreach ($Account in $TestAccounts) {
        Disable-LocalUser -Name $Account -ErrorAction Stop
    }

    Write-Host "`n===== ADMINISTRATORS AFTER CLEANUP ====="

    Get-LocalGroupMember -Group $AdminGroup.Name |
        Format-Table Name, ObjectClass

    Write-Host "`n===== TEST ACCOUNTS STATUS ====="

    Get-LocalUser |
        Where-Object { $_.Name -in $TestAccounts } |
        Format-Table Name, Enabled
}
```

The final Administrators group contained:

- `DESKTOP-OG0BHKD\Administrator`
- `DESKTOP-OG0BHKD\nahla`
- `NT SERVICE\MSSQL$SQLEXPRESS`

The built-in Administrator account was disabled, and the test accounts were confirmed disabled.

### Step 8: Verify WPAD Configuration on VM2

Verify the WPAD registry configuration remotely:

```powershell
Invoke-Command -ComputerName 10.10.10.9 `
    -Credential $Credential `
    -ScriptBlock {

    $Path = "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Internet Settings\WinHttp"

    $Value = (Get-ItemProperty -Path $Path -Name DisableWpad).DisableWpad

    Write-Host "DisableWpad = $Value"
}
```

Expected result:

```text
DisableWpad = 1
WPAD: PASS - Disabled
```

### Step 9: Restart the Remote Machine

VM2 was restarted to ensure that hardening changes requiring a reboot were applied.

No additional hardening execution was required after the restart.

### Step 10: Final Remote Hardening Check

After VM2 restarted, the final validation was performed from VM1.

```powershell
Invoke-Command -ComputerName 10.10.10.9 `
    -Credential $Credential `
    -ScriptBlock {

    Write-Host "`n===== FINAL HARDENING CHECK ====="

    Get-ItemProperty `
        "HKLM:\Software\Microsoft\Windows Script Host\Settings" `
        -Name Enabled

    Get-ItemProperty `
        "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Internet Settings\WinHttp" `
        -Name DisableWpad

    Get-ItemProperty `
        "HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient" `
        -Name EnableMulticast

    Get-ItemProperty `
        "HKLM:\SYSTEM\CurrentControlSet\Control\Lsa" `
        -Name LmCompatibilityLevel

    Get-ItemProperty `
        "HKLM:\SYSTEM\CurrentControlSet\Control\SecurityProviders\WDigest" `
        -Name UseLogonCredential

    Get-WindowsOptionalFeature -Online -FeatureName SMB1Protocol |
        Select-Object FeatureName, State

    Write-Host "`n===== ADMINISTRATORS ====="

    Get-LocalGroupMember -Group (
        Get-LocalGroup -SID "S-1-5-32-544"
    ).Name
}
```

---

## My Solution:

[View My Solution:](https://youtu.be/NohY7kNXfcA)

---
