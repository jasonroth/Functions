# CLAUDE.md — AI Assistant Reference for jasonroth/Functions

This file documents the structure, conventions, and workflows for this repository so AI assistants can contribute effectively.

---

## Repository Overview

A collection of PowerShell functions and scripts for **Windows Server and Active Directory administration**. All scripts are authored by Jason Roth and live in the root directory. There is no build system, package manager, or test framework—scripts are executed directly in a Windows PowerShell environment.

---

## Directory Structure

```
Functions/
├── CLAUDE.md                        # This file
├── README.md                        # Minimal project description
├── .gitignore                       # Ignores .vscode/ only
├── Build_Chef_Workstation.ps1       # Installs ChefDK and Chocolatey
├── ConvertFrom-HTMLTable.ps1        # Parses HTML tables via Invoke-WebRequest
├── Find-EmptyFolders.ps1            # Locates empty directories recursively
├── Get-DnsServerSearchOrder.ps1     # Queries DNS client config via WMI
├── Get-GlobalCatalogUser.ps1        # Searches AD Global Catalog by login name
├── New-ImmutableID.ps1              # Generates Azure AD ImmutableID from AD GUID
├── New-vServer.ps1                  # Provisions Hyper-V VMs from a parent VHDX
├── Search ServerInventory.ps1       # Inventories servers (OS, software, agents)
├── Set-CloudAttribute10.ps1         # Sets msDS-cloudExtensionAttribute10 on AD users
├── Set-DNSServerSearchOrder.ps1     # Modifies DNS server list on remote machines
├── Sync-ADGroup.ps1                 # Synchronizes AD group membership across domains
└── Test-NetworkDrive.ps1            # Tests network share accessibility via PSDrive
```

All `.ps1` files are in the root — there are no subdirectories for source code.

---

## Script Inventory

| Script | Type | Purpose | Required Modules |
|---|---|---|---|
| `Build_Chef_Workstation.ps1` | Script | Installs ChefDK + Chocolatey | None |
| `ConvertFrom-HTMLTable.ps1` | Function | Parse HTML tables from web pages | None |
| `Find-EmptyFolders.ps1` | Function | Find empty directories | None |
| `Get-DnsServerSearchOrder.ps1` | Function | Query DNS config via WMI | None (WMI) |
| `Get-GlobalCatalogUser.ps1` | Function | Search AD Global Catalog | ActiveDirectory |
| `New-ImmutableID.ps1` | Function | Generate Azure ImmutableID | ActiveDirectory |
| `New-vServer.ps1` | Function | Create Hyper-V VMs | Hyper-V |
| `Search ServerInventory.ps1` | Function | Inventory server software/agents | ActiveDirectory, PoshRSJob |
| `Set-CloudAttribute10.ps1` | Script | Set cloud extension attribute on AD users | ActiveDirectory |
| `Set-DNSServerSearchOrder.ps1` | Function | Set DNS servers on remote machines | None (WMI) |
| `Sync-ADGroup.ps1` | Function | Sync group membership across AD forests | ActiveDirectory |
| `Test-NetworkDrive.ps1` | Function | Test network share reachability | None |

---

## PowerShell Conventions

These conventions are used consistently throughout the codebase. Follow them exactly when adding or modifying scripts.

### Function Naming

Use the `Verb-Noun` format with approved PowerShell verbs. Examples from this repo:

```powershell
Get-GlobalCatalogUser    # retrieval
Set-DNSServerSearchOrder # configuration/mutation
New-vServer              # creation
Sync-ADGroup             # synchronization
Find-EmptyFolders        # search
Test-NetworkDrive        # validation
```

Run `Get-Verb` in PowerShell to confirm a verb is approved before using it.

### Advanced Function Template

All reusable functions follow this structure:

```powershell
function Verb-Noun {
    <#
        .SYNOPSIS
            One-line description.

        .DESCRIPTION
            Full description of what the function does.

        .PARAMETER ParameterName
            What this parameter controls.

        .EXAMPLE
            Verb-Noun -ParameterName Value

        .NOTES
            Name:        Verb-Noun.ps1
            Author:      Jason Roth
            DateCreated: M.DD.YYYY
    #>

    [CmdletBinding()]
    param (
        [Parameter(Mandatory = $true,
        Position = 0,
        ValueFromPipeline = $true,
        ValueFromPipelineByPropertyName = $true)]
        [ValidateNotNullOrEmpty()]
        [alias('AliasName')]
        [type]
        $ParameterName
    )

    Begin {
        # One-time initialization
    }

    Process {
        # Per-pipeline-object logic
        foreach ($Item in $ParameterName) {
            try {
                # Main logic
            }
            catch {
                $Message = (Get-Date -Format HH:mm:ss).ToString() + " : Error description: $_"
                Write-Verbose $Message
                $Message | Out-File $LogPath\$LogFile -Append
            }
        }
    }

    End {}
}
```

### Key Coding Patterns

**CmdletBinding** — Every function uses `[CmdletBinding()]` to enable `-Verbose`, `-WhatIf`, and common parameters.

**Parameter attributes** — Always include `Mandatory`, `Position` (for the first parameter), `ValueFromPipeline`, and `ValueFromPipelineByPropertyName`. Use `[ValidateNotNullOrEmpty()]` and `[ValidateSet(...)]` where applicable.

**Splatting** — Use hashtable splatting for cmdlets with multiple parameters instead of long inline argument lists:
```powershell
$Params = @{
    Identity    = $Group
    Server      = $ADServer.HostName
    Recursive   = $true
    ErrorAction = 'Stop'
}
Get-ADGroupMember @Params
```

**Error handling** — Wrap all external operations in `try/catch`. Log failures to a file and emit them via `Write-Verbose`:
```powershell
try {
    Some-Cmdlet -ErrorAction Stop
}
catch {
    $Message = (Get-Date -Format HH:mm:ss).ToString() + " : Failed because: $_"
    Write-Verbose $Message
    $Message | Out-File $LogPath\$LogFile -Append
}
```

**File-based logging** — Scripts that run unattended write logs to `$env:SystemDrive\logs\<ScriptName>\`:
```powershell
$LogPath = "$env:SystemDrive\logs\Sync-ADGroup"
$LogFile = (Get-Date -Format yyyy_MM_dd) + "_Sync-ADGroup.log"
if (-not (Test-Path $LogPath)) {
    New-Item -ItemType Directory -Path $LogPath -Force | Out-Null
}
```

**Output objects** — Use `[PSCustomObject]` for structured output; do not write raw strings to the pipeline for data:
```powershell
$Object = [PSCustomObject] @{
    UserPrincipalName = $User.UserPrincipalName
    OldValue          = $User.OldAttribute
    NewValue          = $NewValue
    Created           = $User.Created
}
```

**Variable naming** — PascalCase for all variables: `$ComputerName`, `$ReferenceGroup`, `$LogPath`, `$ADServer`.

**Section comments** — Use `# Comment` lines (without a leading blank line) before each logical block to describe intent:
```powershell
# Discover domain controller in ReferenceGroupDomain
```

**Suppress unwanted output** — Pipe to `Out-Null` when a cmdlet's return value is not needed:
```powershell
New-Item -ItemType Directory -Path $LogPath -Force | Out-Null
```

**Variable cleanup** — In loop bodies, remove variables after use to prevent stale state:
```powershell
if ($Object) { Remove-Variable Object }
```

---

## Required PowerShell Modules

Scripts assume the following modules are installed and available on the executing host:

| Module | Used By |
|---|---|
| `ActiveDirectory` | `Get-GlobalCatalogUser`, `New-ImmutableID`, `Sync-ADGroup`, `Set-CloudAttribute10`, `Search ServerInventory` |
| `Hyper-V` | `New-vServer` |
| `PoshRSJob` | `Search ServerInventory` |

Declare module requirements at the top of a script with `#Requires`:
```powershell
#Requires -Modules ActiveDirectory, PoshRSJob
```

---

## No Build, Test, or CI/CD System

- There is **no build step** — `.ps1` files are executed directly.
- There are **no automated tests** — scripts are validated manually against a live AD/Windows environment.
- There is **no CI/CD pipeline** — no GitHub Actions, Azure Pipelines, or similar configuration.

Do not add a test framework or build pipeline unless explicitly requested.

---

## Running Scripts

Scripts are dot-sourced or executed directly in a Windows PowerShell 5.1+ session with appropriate permissions:

```powershell
# Load a function into the current session
. .\Sync-ADGroup.ps1

# Then call it
Sync-ADGroup -ReferenceGroup 'GroupA' -DifferenceGroup 'GroupB' `
             -ReferenceGroupDomain 'corp.example.com' `
             -DifferenceGroupDomain 'corp2.example.com' `
             -SyncMethod Mirror
```

Scripts that are not wrapped in a `function` block (e.g., `Set-CloudAttribute10.ps1`) run top-to-bottom when executed.

---

## Git Workflow

- **Default branch**: `master`
- **Feature branches**: `claude/<description>-<id>` pattern used for AI-assisted changes
- Commit messages are short and descriptive (e.g., `adding chef workstation`, `cleanup`)
- Remote: proxied through `http://local_proxy@127.0.0.1:62782/git/jasonroth/Functions`

When contributing:
1. Work on the designated feature branch.
2. Commit with a clear message describing what changed and why.
3. Push with `git push -u origin <branch-name>`.

---

## File Encoding Note

Some scripts (e.g., `Get-DnsServerSearchOrder.ps1`, `Get-GlobalCatalogUser.ps1`) are saved in **UTF-16 LE** encoding. When editing these files, preserve their original encoding to avoid corruption. In VS Code, check the encoding in the status bar before saving.
