# Introducing the Task Scheduler Object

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

*Is Fenzo going to be available on Java8, and if so can we make these code examples simpler?*

# Scheduling Tasks

## Simple Mode: scheduleOnce()

## Optimization Mode: getTaskAssigner() and getTaskUnassigner()

# Managing Leases

# Discovering the Current System State

## Monitoring Autoscaling Actions