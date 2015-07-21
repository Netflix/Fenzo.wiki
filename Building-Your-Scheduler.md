# Introducing the Task Scheduler Object

# The Task Scheduling Loop

This is the typical task scheduling loop that you perform with the Fenzo task scheduler:

1. You get the latest lease offers from Mesos.
1. You get the list of tasks you want to assign.
1. You call the Fenzo task scheduler to schedule tasks to targets.
    1. The task scheduler rejects any old, unused leases that have expired.
    1. The task scheduler combines new and old leases to determine total resource availability.
    1. The task scheduler assigns tasks to targets.
    1. The task scheduler rejects any leases that remain unused and that have expired.
    1. The task scheduler (optionally) launches the autoscaling evaluator, asynchronously.
    1. The task scheduler returns a report on the task scheduling.
1. You check this result for tasks that were rejected and may need to be reattempted.
1. You return to the beginning and start this process again.

# Building a Task Scheduler Object

## The Builder Pattern

## Your Options when Building Your Task Scheduler

## How to Modify Your Task Scheduler After Building It

## An Example from the Sample Framework

The sample Fenzo-aware Mesos framework implemented as the <code>[com.netflix.fenzo.samples.SampleFramework](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/samples/SampleFramework.html)</code> Java class gives an example of how to implement a <code>[TaskScheduler](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskScheduler.html)</code> object.

    scheduler = new TaskScheduler.Builder()
                .withLeaseOfferExpirySecs(1000000000)
                .withLeaseRejectAction(new Action1<VirtualMachineLease>() {
                   @Override
                   public void call(VirtualMachineLease lease) {
                      mesosSchedulerDriverRef.get().declineOffer(lease.getOffer().getId());
                   }
                })
                .build();

*TBD: Is Fenzo going to be available on Java8, and if so can we make these code examples simpler?*

# Scheduling Tasks

There are two ways to instruct Fenzo to schedule tasks. *TBD: why?* *TBD: do you have to choose one or the other, or can you launch some tasks one way and some tasks the other way?*

## Tasks and Leases

### The TaskRequest Object

### The VirtualMachineLease Object

## Simple Mode: scheduleOnce()

The <code>[scheduleOnce()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskScheduler#scheduleOnce-java.util.List-java.util.List-)</code> method accepts a list of those tasks you would like to assign (in the form of `TaskRequest` objects), and a list of newly-offered leases (in the form of `VirtualMachineLease` objects). It then attempts to assign those tasks to targets, based on both those newly-offered leases it is passed, and any unused and unexpired leases from previous such calls.

The Fenzo scheduler keeps track of all of the leases it has been made aware of, so you should never pass this method a lease you have previously passed to it (the method will fail with an `IllegalStateException` if you do). It also concatenates these leases when appropriate. For instance, if one lease says that a target has ports 9020&ndash;9280 available, and a second lease says that a target has ports 8000&ndash;9019 available, Fenzo will understand that the whole 8000&ndash;9280 range is available to a single task.

<code>scheduleOnce()</code> returns a <code>[SchedulingResult](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/SchedulingResult)</code> object.  You can use this object to get a map of which tasks were assigned to which virtual machines, or to get a list of which tasks the scheduler was unable to assign and what the causes of these failures were, among other things.

You can use the list of task assignment failures to make an additional attempt to launch those tasks... *TBD: add more typical uses*

## Optimization Mode: getTaskAssigner() and getTaskUnassigner()

*TBD: I don't understand what this is all about, what it gains you, what features require it, etc.*

# Managing Leases

# Discovering the Current System State

## Monitoring Autoscaling Actions