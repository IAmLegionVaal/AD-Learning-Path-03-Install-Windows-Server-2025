# AD Learning Path 03 — Install Windows Server 2025

> **Level:** Beginner  
> **Series:** Activity 3 of 64  
> **Scope:** One standalone Active Directory lab activity.

## Objective

Create the `DC01` virtual machine and install Windows Server 2025 Desktop Experience as the clean base for the first domain controller.

## Lab safety and evidence rules

Run this activity only in an isolated lab. Expected results below are reference points, not claims that the activity has already succeeded in your environment. Record actual output, screenshots, timestamps, failures, and corrective actions under `evidence/`.

Never commit passwords, product keys, tokens, private keys, customer information, production hostnames, or unrelated personal data.

## Prerequisites

- Activity 02 network
- Microsoft Windows Server 2025 ISO
- 2 vCPU, 4 GB RAM, and 60 GB SSD-backed storage
- Appropriate evaluation or licensed media

## Reference environment

| Component | Reference value |
|---|---|
| Forest/domain | `corp.lab` |
| NetBIOS name | `CORP` |
| First DC/DNS | `DC01` — `10.10.10.10` |
| Second DC/DNS | `DC02` — `10.10.10.11` |
| Member server | `SRV01` — `10.10.10.20` |
| Client | `CL01` — DHCP or `10.10.10.101` |
| Lab subnet | `10.10.10.0/24` |
| Gateway | `10.10.10.1` |

Adapt values consistently if your lab plan differs.

## Procedure

1. Create a Generation 2 VM with Secure Boot, 2 vCPU, 4 GB memory, a 60 GB dynamically expanding VHDX, and the `AD-LAB-NAT` switch.
2. Disable automatic checkpoints because they are not a supported Active Directory backup mechanism.
3. Boot from the ISO and select Windows Server 2025 Standard or Datacenter **Desktop Experience** for this beginner path.
4. Install to the unallocated virtual disk, set a unique local Administrator password, and do not install AD DS yet.
5. Set the time zone to `South Africa Standard Time`, install integration updates, and create a clean pre-role checkpoint.

## Implementation commands

```powershell
$VMName = 'DC01'
$IsoPath = 'C:\ISO\WindowsServer2025.iso'
$VhdPath = "C:\Hyper-V\Virtual Hard Disks\$VMName.vhdx"

New-VM -Name $VMName -Generation 2 -MemoryStartupBytes 4GB `
    -NewVHDPath $VhdPath -NewVHDSizeBytes 60GB -SwitchName 'AD-LAB-NAT'
Set-VMProcessor -VMName $VMName -Count 2
Set-VM -Name $VMName -AutomaticCheckpointsEnabled $false
Set-VMFirmware -VMName $VMName -EnableSecureBoot On
Add-VMDvdDrive -VMName $VMName -Path $IsoPath
$Dvd = Get-VMDvdDrive -VMName $VMName
Set-VMFirmware -VMName $VMName -FirstBootDevice $Dvd
Start-VM -Name $VMName
```

## Validation

```powershell
Get-VM -Name DC01 | Select-Object Name,State,Generation,ProcessorCount,MemoryAssigned
Get-VMNetworkAdapter -VMName DC01 | Select-Object SwitchName,Status,MacAddress
Get-CimInstance Win32_OperatingSystem | Select-Object Caption,Version,BuildNumber,OSArchitecture
Confirm-SecureBootUEFI
Get-TimeZone
```

## Evidence to collect

- VM hardware configuration
- Windows edition and build
- Disk layout
- Secure Boot state
- Checkpoint name and timestamp
- Actual validation output, deviations, errors, remediation, and final pass/fail result

## Troubleshooting

- ISO does not boot: set the virtual DVD as first boot device.
- Secure Boot error: use the Microsoft Windows template and valid media.
- Poor performance: confirm SSD storage and that the host is not memory constrained.

## Security considerations

- Verify media provenance and checksums when available.
- Do not expose RDP directly to the Internet.
- Use a unique local Administrator password and store it in a password manager.

## Cleanup or rollback

Delete the VM and VHDX only if rebuilding from scratch; keep ISO and licensing data outside Git.

## Authoritative references

- Microsoft Learn: Install Windows Server
- Microsoft Learn: Hyper-V Generation 2 virtual machines

## Next activity

`AD-Learning-Path-04-Configure-a-Static-IPv4-Address`
