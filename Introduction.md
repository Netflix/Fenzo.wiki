This page introduces the features of Fenzo, which will be discussed in greater detail on other pages.

Fenzo implements a task scheduler for tasks that run in a cluster. It lets Mesos handle the networking infrastructure, fault tolerance primitives, and resource isolation for launching these tasks and concentrates on optimizing scheduling. You use Fenzo by incorporating it into the *framework* (or frameworks) that you develop on top of Mesos.

## Scheduler Options

You have a variety of options when you first initialize, or *build*, your Fenzo scheduler.

* **Shortfall Evaluation:** The Fenzo scheduler will estimate, based on task assignment failures, by how many hosts your cluster is currently undershooting its needs. This is an expensive calculation, and so you may optionally disable shortfall evaluation if you are using another set of autoscaling criteria. *This looks like it should be part of the next item, inside Autoscaling*
* **Autoscaling:** You can tell the Fenzo scheduler the circumstances under which it should perform autoscaling and what criteria it should use to make autoscaling decisions.
* **Lease Expiry:** You can tell the Fenzo scheduler how long to hold on to an unused resource offer before discarding it.
* **Fitness:** You can tell the Fenzo scheduler how it should evaluate targets to determine how well suited they are for tasks.
* **Resource Allocation Limits:** *TBD*

The Fenzo scheduler selects potential target hosts to assign tasks to based on whether the targets have sufficient resources to successfully execute the tasks. Each task has its own resource requirements, each target offer lists its available resources, and Fenzo maintains an accounting for what resources are available and which are already assigned on each host.

But frequently there are many targets that meet these baseline qualifications. You can fine-tune how the Fenzo scheduler assigns tasks to compatible targets by using Scheduling Optimization Plugins and Constraints. It is also possible to combine multiple plugins and constraints into a single, weighted, task scheduling optimization strategy.

For more information on scheduler options, see [[Building Your Scheduler]].

### Resource Allocation Limits

*TBD*

For more information, see [[Resource Allocation Limits]].

### Scheduling Optimization Plugins

You tell the Fenzo scheduler how best to match targets to tasks by using scheduling optimization plugins. You can write your own, or use those that are part of Fenzo.

A [&ldquo;bin packing&rdquo;](https://en.wikipedia.org/wiki/Bin_packing_problem) scheduling optimizer attempts to maximize the resource use on a host before distributing tasks to another host. This reduces the number of hosts required and makes it easier to scale down clusters. There are several bin packing fitness calculator plugins that are already built-in to Fenzo:

* **CPU Bin Packer:** tries to use as many of the CPUs on one host before assigning tasks to a new host
* **Memory Bin Packer:** tries to use as much of the memory available on one host before assigning tasks to a new host
* **Network Bin Packer:** tries to use as much of the bandwidth available to one host before assigning tasks to a new host
* **CPU/Memory Bin Packer:** combines the Memory and CPU strategies listed above
* **CPU/Memory/Network Bin Packer:** combines the Memory, CPU, and Network strategies listed above

For more information, see [[Scheduling Optimization Plugins]].

### Constraints

Another way to match targets to tasks is by means of target constraints. For example, your task may demand that it is the only task to be running on the host, or that it run on a host of a particular type, or that a certain set of tasks each runs in a different zone or on a different host.

You can decide whether to treat any of these constraints as a *hard* constraint (a simple boolean thumbs-up or thumbs-down) or as a *soft* constraint (a more nuanced measure of acceptability).

The constraint options that are built-in to Fenzo are the following:

* **Balanced Host Attribute Constraint:** schedules a set of tasks so that they are distributed evenly among types of hosts, where the type is determined by the values of particular host attributes
* **Exclusive Host Constraint:** ensures that when a task is assigned to a target, it will be the only task assigned to that target
* **Host Attribute Value Constraint:** matches a task with a target that has a particular value for a particular target attribute
* **Unique Host Attribute Constraint:** schedules a set of tasks so that each task ends up on a target that has a different value for some target attribute that you specify

You may also implement your own constraints if none of these suit your needs.

*TBD: is stream locality accomplished with one of the above constraints or do you do it in some other way?*

*Stream locality is specific to one project, Mantis. We should not include it in here, it was an example that was forward looking, not implemented yet.*

For more information, see [[Constraints]].

## Autoscaling

Fenzo regulates autoscaling in two ways:

1. by applying a set of rules specific to each autoscaling group that specify the minimum and maximum number of idle hosts to allow and the cooldown period between autoscaling actions in which other such actions are forbidden
2. by applying Fenzo&#8217;s resource shortfall analysis calculation to estimate resource needs based on the current task workload

You may optionally disable the second method; if you do not, it will operate independently from the first method and may initiate autoscale-up actions even within the first method&#8217;s cooldown period. *Perhaps this paragraph doesn't belong in the introduction but in the deeper discussion.*

*TBD: how to autoscale tasks/jobs?*

*Autoscaling of tasks/jobs is outside of Fenzo, so exclude that from here*

For more information, see [[Autoscaling]].

## Troubleshooting

*TBD: e.g. how to get visibility into why tasks aren't getting assigned or how efficiently targets are being used*

*The scheduling assignments result contains all assignment failures encountered by each task that found no successful allocation. That is available in the result obtained from the main scheduling method scheduleOnce() in TaskScheduler.*

For more information on troubleshooting, see [[Insights]].

## Long-Running and Short-Running Tasks

*TBD: anything we should add about mixing long-running tasks like services/stream processors and short-running tasks, or distinguishing between them, etc.?*