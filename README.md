# Splunk Sysmon Scheduled Task Persistence Investigation

## Overview

This lab simulates a persistence technique where a scheduled task is created to repeatedly execute PowerShell commands on a Windows endpoint.

Using Splunk Enterprise and Sysmon telemetry, I investigated the creation of the scheduled task, validated its configuration, and confirmed that the task was automatically executing on the system.

The objective of this lab was to practice investigating persistence mechanisms and develop a structured SOC investigation workflow.

---

## Lab Environment

- Windows 11 VM
- Splunk Enterprise
- Sysmon
- PowerShell
- VMware Workstation

---

## Scenario

A user on the endpoint created a scheduled task named **LabUpdater** using `schtasks.exe`.

The task was configured to execute PowerShell every five minutes using the `-ExecutionPolicy Bypass` argument and write data to a file located in `C:\Lab2\persistence-check.txt`.

The investigation focused on identifying the task creation event, reviewing the command line arguments, validating the scheduled task configuration, and confirming that the persistence mechanism was actively executing.

---

## Investigation Steps

### 1. Identify scheduled task creation

Reviewed Sysmon process creation events to identify the creation of the scheduled task and capture the associated command line arguments.

### 2. Validate task configuration

Queried the scheduled task directly from the endpoint to determine:

- Task name
- Execution frequency
- User context
- Command executed by the task

### 3. Confirm persistence execution

Investigated Sysmon events to determine whether the scheduled task was actively executing.

Repeated PowerShell executions originating from `svchost.exe` confirmed that the persistence mechanism was functioning as configured.

### 4. Build an attack timeline

Correlated multiple Sysmon events to reconstruct the complete activity chain from task creation through repeated execution.

---

## Key Findings

- User **DangerDaddy** created a scheduled task named **LabUpdater**.
- The task executed every five minutes.
- The scheduled task launched PowerShell with `-ExecutionPolicy Bypass`.
- Multiple executions confirmed that the persistence mechanism remained active after initial execution.
- Parent-child process relationships showed `svchost.exe` spawning `powershell.exe`, indicating automated task execution.

---

## Skills Demonstrated

- Splunk SPL searching
- Sysmon log analysis
- Windows persistence investigations
- Scheduled task analysis
- Process creation analysis
- Parent-child process relationships
- Attack timeline creation
- Incident documentation

---

## Screenshots

### Scheduled Task Creation

Creation of the scheduled task using `schtasks.exe`.

### Scheduled Task Details

Validation of task configuration and execution schedule.

### Process Creation Investigation

Investigation of Sysmon process creation events associated with the scheduled task.

### Persistence Execution Confirmation

Evidence showing repeated automated PowerShell executions confirming active persistence.

---

## SPL Queries Used

All SPL queries used during the investigation are available in:

`Queries/SPL-Queries.md`

---

## MITRE ATT&CK Mapping

| Technique | ID |
|-----------|----|
| Scheduled Task/Job | T1053.005 |
| PowerShell | T1059.001 |
| Persistence | TA0003 |

---

## Conclusion

This investigation demonstrated how scheduled tasks can be used as a persistence mechanism on Windows systems.

While scheduled tasks are commonly used for legitimate administration and automation, PowerShell execution combined with `-ExecutionPolicy Bypass` should be investigated further in enterprise environments to determine whether the activity is authorized or malicious.

This lab provided hands-on experience investigating persistence activity using Splunk and Sysmon telemetry.