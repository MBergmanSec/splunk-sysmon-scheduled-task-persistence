# SPL Queries

## Scheduled Task Creation

Identifies the creation of the scheduled task using `schtasks.exe`.

```spl
index=* host=DESKTOP-RG4FP6M EventCode=1 "schtasks"
| table _time User ParentImage Image CommandLine
```

---

## Scheduled Task Investigation

Searches for activity related to the `LabUpdater` scheduled task.

```spl
index=* host=DESKTOP-RG4FP6M "LabUpdater"
| table _time EventCode Image CommandLine
```

---

## PowerShell Executions

Identifies PowerShell executions on the endpoint.

```spl
index=* host=DESKTOP-RG4FP6M EventCode=1 Image="*powershell.exe"
| table _time User ParentImage Image CommandLine
```

---

## Persistence File Activity

Searches for the file created by the scheduled task.

```spl
index=* host=DESKTOP-RG4FP6M "persistence-check.txt"
| table _time EventCode ParentImage Image TargetFilename CommandLine
```

---

## Automated Task Execution

Identifies PowerShell executions launched by Windows services.

```spl
index=* host=DESKTOP-RG4FP6M EventCode=1 ParentImage="*svchost.exe"
| table _time User ParentImage Image CommandLine
```

---

## Full Persistence Timeline

Correlates task creation and repeated execution activity.

```spl
index=* host=DESKTOP-RG4FP6M
(
    "LabUpdater"
    OR "persistence-check.txt"
    OR "schtasks"
)
NOT Image="*splunk*"
| table _time EventCode ParentImage Image TargetFilename CommandLine
| sort _time
```

---

## Process Tree Analysis

Used to review parent-child process relationships associated with the persistence mechanism.

```spl
index=* host=DESKTOP-RG4FP6M EventCode=1
(Image="*powershell.exe" OR Image="*schtasks.exe")
| table _time User ParentImage Image CommandLine
| sort _time
```