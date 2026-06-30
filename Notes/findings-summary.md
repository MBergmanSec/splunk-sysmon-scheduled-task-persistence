# Findings Summary

## Investigation Summary

An investigation was conducted into the creation and execution of a scheduled task on the endpoint `DESKTOP-RG4FP6M`.

Sysmon telemetry revealed that user **DangerDaddy** created a scheduled task named **LabUpdater** using `schtasks.exe`. The task was configured to launch PowerShell every five minutes and execute the following action:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -Command Set-Content C:\Lab2\persistence-check.txt "Scheduled_Task_Executed"
```

Subsequent Sysmon events confirmed that the task executed repeatedly after creation, demonstrating a functioning persistence mechanism.

---

## Key Evidence

### Scheduled Task Creation

- User: `DangerDaddy`
- Process: `schtasks.exe`
- Task Name: `LabUpdater`
- Schedule: Every 5 minutes
- Persistence Method: Scheduled Task

### Suspicious Indicators

- Use of `PowerShell`
- Use of `-ExecutionPolicy Bypass`
- Automated recurring execution
- Persistence established through Windows Scheduled Tasks

### Persistence Confirmation

Multiple PowerShell executions were observed following task creation.

Parent-child process relationships showed:

```text
svchost.exe → powershell.exe
```

This indicates that the scheduled task was automatically executed by the Windows Task Scheduler service.

---

## Assessment

In an enterprise environment, scheduled tasks are frequently used for legitimate administrative purposes such as software deployment, updates, and system maintenance.

However, the use of PowerShell together with `-ExecutionPolicy Bypass` and recurring automated execution increases the level of suspicion and would warrant further investigation.

If this activity were determined to be unauthorized, it would indicate that an attacker had already established persistence on the endpoint.

---

## Recommended Investigation Actions

- Verify whether the scheduled task was authorized by administrators.
- Review additional scheduled tasks on the endpoint.
- Investigate for other persistence mechanisms.
- Review PowerShell logging for additional suspicious commands.
- Search for related network activity or command-and-control communications.
- Determine whether similar activity exists on other endpoints.

---

## Verdict

**Maliciousness Estimate:** 40% malicious / 60% benign

The activity demonstrates a valid persistence technique commonly used by attackers. However, without additional context regarding the user, business purpose, or surrounding activity, the events cannot be conclusively classified as malicious.