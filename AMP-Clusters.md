## Goal

For the `0.13` GA release, AMP will only officially support the following two deployment strategies:

 * **LOCAL**: local swarm for development
 * **BYOC**: AWS clusters configured for Docker swarm mode provisioned by AMP using an AWS CloudFormation template

The latter option is basically BYOC ("bring your own cloud"), but only supported for Amazon in this release. The AMP user must supply credentials that authorize the user to create AWS resources. AMP will provision a cluster (called a stack by the AWS CloudFormation template) appropriately configured for Docker swarm mode and AMP.

An AMP user will be able to configure the cluster based on a number of parameters, such as cluster size (the number of managers and workers).

AMP will use container-based plugins that will implement the cluster management strategy. The plugins will support _initialize_, _update_, and _destroy_ cluster operations.

The CLI `cluster create` command will take a `--provider` option for specifying either `local` (default) or `aws` for this release. The `cluster update` and `cluster rm` commands will require a specific cluster ID.

## Overview

As an interim strategy pending the evolution and verification of our InfraKit-based provisioning and self-healing infrastructure, I plan to implement simple and straightforward support for deploying an AWS cluster using the [Docker for AWS](https://docs.docker.com/docker-for-aws/) CloudFormation template.

I intend to implement this using the [AWS SDK for Go](https://github.com/aws/aws-sdk-go) and expose this as part of the AMP CLI `cluster create` command. The only requirement for using this functionality is that the user must provide credentials for their own AWS account. The user can optionally override the default configuration with command line options or an option file.

The AMP CLI command will essentially mimic the following AWS CLI command for creating a cluster:

```
$ STACKNAME=demo-stack
$ REGION=us-west-2
$ TEMPLATEURL=https://editions-us-east-1.s3.amazonaws.com/aws/edge/Docker.tmpl
$ KEYNAME=tony-amp-dev
$ MANAGERSIZE=3
$ MANAGERINSTANCE=t2.medium
$ MANAGERDISKSIZE=20
$ MANAGERDISKTYPE=standard
$ WORKERSIZE=2
$ WORKERINSTANCE=t2.medium
$ WORKERDISKSIZE=20
$ WORKERDISKTYPE=standard

$ aws cloudformation create-stack --stack-name $STACKNAME \
--region $REGION \
--template-url $TEMPLATEURL \
--capabilities CAPABILITY_IAM \
--parameters \
ParameterKey=KeyName,ParameterValue=$KEYNAME \
ParameterKey=EnableCloudWatchLogs,ParameterValue=no \
ParameterKey=ManagerSize,ParameterValue=$MANAGERSIZE \
ParameterKey=ManagerInstanceType,ParameterValue=$MANAGERINSTANCE \
ParameterKey=ManagerDiskSize,ParameterValue=$MANAGERDISKSIZE \
ParameterKey=ManagerDiskType,ParameterValue=$MANAGERDISKTYPE \
ParameterKey=ClusterSize,ParameterValue=$WORKERSIZE \
ParameterKey=InstanceType,ParameterValue=$WORKERINSTANCE \
ParameterKey=WorkerDiskSize,ParameterValue=$WORKERDISKSIZE \
ParameterKey=WorkerDiskType,ParameterValue=$WORKERDISKTYPE
```

## General Design

The CLI will use cluster plugins to initialize the target environment, which for this iteration will only
be the local host and AWS. Plugins are actually containers that the CLI will run to do the work and should
support `init`, `update`, and `destroy` commands along with options appropriate for the target cloud environment.

[[/images/cluster-init.png]]

## AWS Plugin

The AMP AWS plugin is `appcelerator/amp-aws`.

### Commands
* init
* update
* destroy

### Options
* KeyName
* EnableCloudWatchLogs
* ManagerSize
* ManagerInstanceType
* ManagerDiskSize
* ManagerDiskType
* ClusterSize
* InstanceType
* WorkerDiskSize
* WorkerDiskType

See detailed documentation [here](https://github.com/appcelerator/amp/tree/master/cluster/plugin/aws#aws-plugin).
