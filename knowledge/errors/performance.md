---
okf_version: "0.3"
title: "Infrastructure Errors and Setup"
description: "Errors encountered during exections that seem to be part of the deployment/setup."
---
# Performance Errors

## Global Run, Metroman consolidation runs out of memory

### Error
1
ExecutionStarted
0
Dec 7, 2026, 06:21:46.553 (UTC-08:00)

2
TaskStateEntered
Batch SubmitJob Metroman Consolidation
00:00:00.021
Dec 7, 2026, 06:21:46.574 (UTC-08:00)

3
TaskScheduled
Batch SubmitJob Metroman Consolidation
00:00:00.021
Dec 7, 2026, 06:21:46.574 (UTC-08:00)

4
TaskStarted
Batch SubmitJob Metroman Consolidation
00:00:00.085
Dec 7, 2026, 06:21:46.638 (UTC-08:00)

5
TaskSubmitted
Batch SubmitJob Metroman Consolidation
Batch Job 
00:00:00.244
Dec 7, 2026, 06:21:46.797 (UTC-08:00)

6
TaskTimedOut
Batch SubmitJob Metroman Consolidation
03:00:00.093
Dec 7, 2026, 09:21:46.646 (UTC-08:00)

7
TaskScheduled
Batch SubmitJob Metroman Consolidation
03:00:01.158
Dec 7, 2026, 09:21:47.711 (UTC-08:00)

8
TaskStarted
Batch SubmitJob Metroman Consolidation
03:00:01.202
Dec 7, 2026, 09:21:47.755 (UTC-08:00)

9
TaskSubmitted
Batch SubmitJob Metroman Consolidation
Batch Job 
03:00:01.361
Dec 7, 2026, 09:21:47.914 (UTC-08:00)

10
TaskTimedOut
Batch SubmitJob Metroman Consolidation
06:00:01.202
Dec 7, 2026, 12:21:47.755 (UTC-08:00)

11
TaskScheduled
Batch SubmitJob Metroman Consolidation
06:00:01.237
Dec 7, 2026, 12:21:47.790 (UTC-08:00)

12
TaskStarted
Batch SubmitJob Metroman Consolidation
06:00:01.297
Dec 7, 2026, 12:21:47.850 (UTC-08:00)

13
TaskSubmitted
Batch SubmitJob Metroman Consolidation
Batch Job 
06:00:01.479
Dec 7, 2026, 12:21:48.032 (UTC-08:00)

14
TaskTimedOut
Batch SubmitJob Metroman Consolidation
09:00:01.297
Dec 7, 2026, 15:21:47.850 (UTC-08:00)

15
TaskScheduled
Batch SubmitJob Metroman Consolidation
09:00:02.375
Dec 7, 2026, 15:21:48.928 (UTC-08:00)

16
TaskStarted
Batch SubmitJob Metroman Consolidation
09:00:02.422
Dec 7, 2026, 15:21:48.975 (UTC-08:00)

17
TaskSubmitted
Batch SubmitJob Metroman Consolidation
Batch Job 
09:00:02.590
Dec 7, 2026, 15:21:49.143 (UTC-08:00)

18
TaskTimedOut
Batch SubmitJob Metroman Consolidation
12:00:02.422
Dec 7, 2026, 18:21:48.975 (UTC-08:00)

19
TaskScheduled
Batch SubmitJob Metroman Consolidation
12:00:10.494
Dec 7, 2026, 18:21:57.047 (UTC-08:00)

20
TaskStarted
Batch SubmitJob Metroman Consolidation
12:00:10.545
Dec 7, 2026, 18:21:57.098 (UTC-08:00)

21
TaskSubmitted
Batch SubmitJob Metroman Consolidation
Batch Job 
12:00:10.700
Dec 7, 2026, 18:21:57.253 (UTC-08:00)

### Recovery

Updated the metroman_consolidation container to not need so many reads from EFS. will see if this makes it.
