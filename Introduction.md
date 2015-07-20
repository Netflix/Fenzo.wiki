This page introduces the features of Fenzo, which will be discussed in greater detail on other pages.

Fenzo implements a task scheduler for tasks that run in a cluster. It lets Mesos handle the networking infrastructure, fault tolerance primitives, and resource isolation for launching these tasks and concentrates on optimizing scheduling. You use Fenzo by incorporating it into the *framework* (or frameworks) that you develop on top of Mesos.

## Scheduler Options

You have a variety of options when you first initialize, or *build*, your Fenzo scheduler.

* **Shortfall Evaluation:** The Fenzo scheduler will estimate, based on task assignment failures, by how many hosts your cluster is currently undershooting its needs. You may optionally disable shortfall evaluation.
* **Autoscaling:** You can tell the Fenzo scheduler the circumstances under which it should perform autoscaling and what criteria it should use to make autoscaling decisions.
* **Lease Expiry:** You can tell the Fenzo scheduler how long to hold on to an unused resource offer before discarding it.
* **Fitness:** You can tell the Fenzo scheduler how it should evaluate targets to determine how well suited they are for tasks.

*withInitialResAllocs?*

## Scheduling Optimization Plugins

You tell the Fenzo scheduler how best to match targets to tasks by using scheduling optimization plugins. You can write your own, or use those that are part of Fenzo.

A [&ldquo;bin packing&rdquo;](https://en.wikipedia.org/wiki/Bin_packing_problem) scheduling optimizer attempts to maximize the resource use on a host before distributing tasks to another host. This reduces the number of hosts required and makes it easier to scale down clusters. There are several bin packing fitness calculator plugins that are already built-in to Fenzo:

* **CPU Bin Packer:** tries to use as many of the CPUs on one host before assigning tasks to a new host
* **Memory Bin Packer:** tries to use as much of the memory available on one host before assigning tasks to a new host
* **Network Bin Packer:** tries to use as much of the bandwidth available to one host before assigning tasks to a new host
* **CPU/Memory Bin Packer:** combines the Memory and CPU strategies listed above
* **CPU/Memory/Bandwidth Bin Packer:** combines the Memory, CPU, and Network strategies listed above

## Constraints

Another way to match targets to tasks is by means of target constraints. For example, your task may demand that it is the only task to be running on the host, or that the host have some minimum amount of bandwidth available to it, or that a certain set of tasks each runs in a different zone or on a different host.

You can decide whether to treat any of these constraints as a *hard* constraint (a simple boolean thumbs-up or thumbs-down) or as a *soft* constraint (a more nuanced measure of acceptability).

The constraint options that are built-in to Fenzo are the following:

* **Balanced Host Attribute Constraint:** schedules a set of tasks so that they are distributed evenly among types of hosts, where the type is determined by the values of particular host attributes
* **Exclusive Host Constraint:** ensures that when a task is assigned to a target, it will be the only task assigned to that target
* **Host Attribute Value Constraint:** matches a task with a target that has a particular value for a particular target attribute
* **Unique Host Attribute Constraint:** schedules a set of tasks so that each task ends up on a target that has a different value for some target attribute that you specify

You may also implement your own constraints if none of these suit your needs.

*how do you make the scheduler aware of your constraints?*

## Autoscaling

*how to autoscale hosts & tasks*