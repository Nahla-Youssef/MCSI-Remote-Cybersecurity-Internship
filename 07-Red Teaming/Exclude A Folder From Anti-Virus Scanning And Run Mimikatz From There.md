# Red Teaming: Exclude A Folder From Anti-Virus Scanning And Run Mimikatz From There

---

## Objectives

- Understand how antivirus folder exclusions work in Windows Defender.
- Configure a dedicated folder exclusion in a Windows 10 virtual machine.
- Observe how antivirus settings affect the handling of a security testing tool.
- Verify the configured exclusion and document the execution result.
- Understand the security risks associated with antivirus exclusions.

---

## Tools
- **Operating System:** Windows 10 Virtual Machine
- **Antivirus:** Microsoft Windows Defender
- **Security Tool:** Mimikatz
- **Windows Security:** Virus & threat protection
- **Documentation:** PowerShell and Windows Defender protection logs

---

## Steps

### 1. Prepare the Windows Environment

- Set up the Windows 10 virtual machine.
- Open Windows Security.
- Prepare a dedicated folder named `Excluded Folder`.

### 2. Prepare the Antivirus Exclusion

- Access the Windows Defender Virus & threat protection settings.
- Open the Exclusions section.
- Configure the dedicated folder as an excluded folder.
- Verify that the folder path appears in the exclusion list.

### 3. Prepare the Security Testing Tool

- Obtain the Mimikatz package for the lab exercise.
- Place the lab files in the designated working environment.
- Record the file location for documentation.

### 4. Execution Observation

- Perform the lab's documented execution test in the Windows virtual machine.
- Observe whether the application starts or whether Windows Defender reports a detection.
- Record the actual outcome without assuming that folder exclusion alone caused it.

### 5. Validation and Results

- Verify that the dedicated folder appears in Windows Defender's exclusion list.
- Record the observed application execution result.
- Review Windows Defender Protection History for relevant detection or quarantine events.
- Record the antivirus protection state during the test.
- Preserve the relevant logs and video evidence.

### 6. Security Notes

- Folder exclusions reduce antivirus scanning coverage for the excluded location.
- Excluding folders that contain untrusted files can expose the system to security risks.
- Antivirus exclusions should only be used in isolated, authorized lab environments.
- Restore normal antivirus protection after laboratory testing and remove unnecessary exclusions.

---

## My Solution:

[View My Solution:](https://youtu.be/zaPzNyWiPUE)

---
