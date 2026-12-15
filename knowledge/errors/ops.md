---
okf_version: "0.3"
title: "Operational Errors "
description: "Errors encountered during operations that don't belong to one of the other cateogries"
---

# Operation Errors

## SSC Failures, batch job failures
![alt text](ssc_batch_errors.png)

during execution we saw a high number of batch errors (21%). While this is below the threshold for failure, the main cause of this was that the network interfaces could not be setup for so many jobs. We peak around 10,000 jobs running at a time, and this means that a number of jobs will fail due to the inability to create the network interface within the subnets provided:

```
"StatusReason": "Unexpected EC2 error while attempting to Create Network Interface in subnet 'subnet-0e487162fa3e52937': InsufficientFreeAddressesInSubnet",
```

These errors can be seen by viewing the map run, filtering on "failed" jobs, and then selecting one. On the batch job page, it should have attempted a run about 6 times. each with the same issue. We were simply trying to run too many jobs through the system. This can be "fixed" by limiting the compute environment to fewer VCpus. 

Because the SSC Deployment run requires 4 VCpus, we would set the batch execution environment to `max(subnetIPs) * 4` to find the desired value _for this batch job_. The problem is that this is a shared environment, so one limit for the entire environment will work for this job, but probably not others. The ideal solution is to create batch compute environments per execution (e.g. SSC, HiVDI, etc).

## SSC Failures #2, failed to run "output"
![alt text](ssc-workflow-error.png)

The issue is that the run configuration used:
```json
{
  "version": "0004",
  "run_type": "unconstrained",
  "reach_subset_file": "reaches_of_interest.json",
  "temporal_range": "&start_time=2020-09-01T00:00:00Z&end_time=2026-12-10T16:20:46Z&",
  "tolerated_failure_percentage": "50",
  "run_gbpriors": "true",
  "run_postdiagnostics": "false",
  "run_ssc": "false",
  "skip_priors": "true",
  "run_lakeflow": "true",
  "counter": "test-run-0008",
  "recover": "false",
  "offline": "true"
}
```

the `run_lakeflow` should have been `include_lakeflow`.

To "resume" this run, we will set `recover="true"`, and update the state machine such that its initial "recover" check will point to "Lakeflow Output Choice":



```json
{
  "Comment": "Confluence Workflow",
  "StartAt": "Recover Choice",
  "States": {
    "Recover Choice": {
      "Type": "Choice",
      "Comment": "Set 'recover' to 'true' to run from the 'NEXT' labeled step (lakeflow output choice here) or 'false' to run the full workflow. This is helpful if a run errors out and can be recovered by restarting the job, changing resources, or some other non-critical failure.",
      "Choices": [
        {
          "Variable": "$.recover",
          "StringEquals": "true",
          "Next": "Lakeflow Output Choice"
        },
        {
          "Variable": "$.recover",
          "StringEquals": "false",
          "Next": "SSC Input"
        }
      ]
    },
    "SSC Input" : {....}
```

