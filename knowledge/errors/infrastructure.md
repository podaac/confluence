---
okf_version: "0.3"
title: "Infrastructure Errors and Setup"
description: "Errors encountered during exections that seem to be part of the deployment/setup."
---
# Infrastructure Errors

## Global Run, Set Finder ran out of memory.

### Error Report from Step Functions (SFN)
```
{
  "Attempts": [
    {
      "Container": {
        "ExitCode": 137,
        "LogStreamName": "swodlr-confluence-setfinder/default/307b7d3ca18c4628a814c7ab5298a002",
        "NetworkInterfaces": [
          {
            "AttachmentId": "0cf74799-43e8-47ac-94e3-204de7657d2e",
            "PrivateIpv4Address": "100.110.61.242"
          }
        ],
        "Reason": "OutOfMemoryError: container killed due to memory usage",
        "TaskArn": "arn:aws:ecs:us-west-2:002640077671:task/AWSBatch-swodlr-confluence-data-dfb5b3d0-6994-3eeb-8c0e-1506996a2fc3/307b7d3ca18c4628a814c7ab5298a002"
      },
      "StartedAt": 1796330198593,
      "StatusReason": "Essential container in task exited",
      "StoppedAt": 1796344370996
    }
  ],
  "Container": {
    "Command": [
      "-i",
      "2",
      "-a",
      "MetroMan",
      "HiVDI",
      "SIC",
      "-n",
      "/data",
      "-o",
      "/data",
      "-s",
      "17",
      "-e",
      "-c",
      "continent-setfinder.json",
      "-r",
      "reaches_of_interest.json"
    ],
    "Environment": [
      {
        "Name": "MANAGED_BY_AWS",
        "Value": "STARTED_BY_STEP_FUNCTIONS"
      }
    ],
    "ExecutionRoleArn": "arn:aws:iam::002640077671:role/am-swodlr-confluence-ecs-exe-task-role",
    "ExitCode": 137,
    "FargatePlatformConfiguration": {
      "PlatformVersion": "LATEST"
    },
    "Image": "002640077671.dkr.ecr.us-west-2.amazonaws.com/swodlr-confluence-setfinder:4.0.0",
    "JobRoleArn": "arn:aws:iam::002640077671:role/am-swodlr-confluence-batch-job-role",
    "LogConfiguration": {
      "LogDriver": "awslogs",
      "Options": {
        "awslogs-group": "/aws/batch/job/swodlr-confluence-setfinder/"
      },
      "SecretOptions": []
    },
    "LogStreamName": "swodlr-confluence-setfinder/default/307b7d3ca18c4628a814c7ab5298a002",
    "MountPoints": [
      {
        "ContainerPath": "/data",
        "ReadOnly": false,
        "SourceVolume": "input"
      }
    ],
    "NetworkInterfaces": [
      {
        "AttachmentId": "0cf74799-43e8-47ac-94e3-204de7657d2e",
        "PrivateIpv4Address": "100.110.61.242"
      }
    ],
    "Reason": "OutOfMemoryError: container killed due to memory usage",
    "ResourceRequirements": [
      {
        "Type": "MEMORY",
        "Value": "2048"
      },
      {
        "Type": "VCPU",
        "Value": "1"
      }
    ],
    "Secrets": [],
    "TaskArn": "arn:aws:ecs:us-west-2:002640077671:task/AWSBatch-swodlr-confluence-data-dfb5b3d0-6994-3eeb-8c0e-1506996a2fc3/307b7d3ca18c4628a814c7ab5298a002",
    "Ulimits": [],
    "Volumes": [
      {
        "EfsVolumeConfiguration": {
          "FileSystemId": "fs-09fe165784b16e92c",
          "RootDirectory": "/"
        },
        "Name": "input"
      }
    ]
  },
  "CreatedAt": 1796330160922,
  "DependsOn": [],
  "EksAttempts": [],
  "JobArn": "arn:aws:batch:us-west-2:002640077671:job/ba03bdff-fab6-48a3-8bc8-b6a81a65b064",
  "JobDefinition": "arn:aws:batch:us-west-2:002640077671:job-definition/swodlr-confluence-setfinder:2",
  "JobId": "ba03bdff-fab6-48a3-8bc8-b6a81a65b064",
  "JobName": "confluence-setfinder-subset-0004-ops-run-0001-2",
  "JobQueue": "arn:aws:batch:us-west-2:002640077671:job-queue/swodlr-confluence-setfinder",
  "Parameters": {
    "reachsubsetfile": "reaches_of_interest.json",
    "index": "2"
  },
  "PlatformCapabilities": [
    "FARGATE"
  ],
  "PropagateTags": true,
  "StartedAt": 1796330198593,
  "Status": "FAILED",
  "StatusReason": "Essential container in task exited",
  "StoppedAt": 1796344370996,
  "Tags": {
    "resourceArn": "arn:aws:batch:us-west-2:002640077671:job/ba03bdff-fab6-48a3-8bc8-b6a81a65b064"
  }
}
```

### Corrective ACtions

Created a new revision of the batchjob (arn:aws:batch:us-west-2:002640077671:job-definition/swodlr-confluence-setfinder:3) to increase memeory from 2GB to 4GB.
