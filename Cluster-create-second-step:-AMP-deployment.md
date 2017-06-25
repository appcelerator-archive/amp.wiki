Once a Swarm cluster is available (BYOS, or through the amp cluster create), we're ready to install the AMP service stack.

### Workflow

These steps can be done on a manager node of the new cluster, and apply whatever the size of the cluster (1 to many).

1. Docker version check. We should do anything if we're not at least on 17.03 (and we'll probably soon lock to 17.06)
2. secret initialization
   core services depend on Docker secret. They should be initialized first, at least with a default value.
   - certificate for the proxy service
   - amplifier configuration
   - alertmanager routing configuration (this should probably move to a Docker config)
   - prometheus rules configuration (this should move to a Docker config)
3. image push to a registry - this is a development step that do not make sense in the default workflow. It should be moved to a prerequisite: provide a registry in which these images are pushed, and configure the cluster (previous phase) with this registry.
4. identify the nature of the cluster. If labels are set, we should use them for service scheduling. If not, we should only rely on the node role. From there we can prepare a stack file with the appropriate constraints and replica counts. The compose file formatting capacities don't allow to do that, but we can prepare a Go template file that will easily define the final stack file.
5. if the size of the cluster is known, we should wait for the total number of node in the swarm list.
6. if there's scheduling labels, we should make sure that all of them already exist in the swarm. The list is amp.type.api|route|core|search|mq|kv|metrics|user.
7. stack deployment
8. smoke tests
9. secret updates. This step is actually in a different phase, because it requires extra actions. On a existing cluster it can be done as a first step. On a cluster created by the CLI, it should be post installation secret updates with the help of the CLI. The end result is that new secrets (or config) are created, and related services are updated.

### How

We almost already have these steps in the platform/bin/deploy script, but it can be rewritten in a go binary, and packaged in a Docker image with the go template for the stack file.
The deployment can then be triggered by running the container on a manager node (with the docker socket mount). That's compatible with 2 use cases:
- cluster creation with the CLI: we can add to the default CF template the execution of this container in the manager node userdata
- BYOS: an admin of an existing Swarm can run the container. There's more risks because we don't control how the swarm has been created, but the changes in the workflow don't have strong constraints more than the Docker version.