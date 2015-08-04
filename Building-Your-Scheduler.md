The core of Fenzo is the task scheduler. This page explains how to build a task scheduler that is appropriate to your needs, and then how to use it to schedule tasks.

**Contents:**

1. [Introducing the Task Scheduler Object](#introducing-the-task-scheduler-object)
    1. [The Task Scheduling Loop](#the-task-scheduling-loop)
2. [How to Build a Task Scheduler Object](#how-to-build-a-task-scheduler-object)
    1. [The Builder Pattern](#the-builder-pattern)
    2. [Your Options when Building Your Task Scheduler](#your-options-when-building-your-task-scheduler)
    3. [How to Modify Your Task Scheduler After Building It](#how-to-modify-your-task-scheduler-after-building-it)
3. [Scheduling Tasks](#scheduling-tasks)
    1. [Tasks and Offers](#tasks-and-offers)
    2. [The scheduleOnce Method](#the-scheduleonce-method)
4. [Managing Resource Offers](#managing-resource-offers)
5. [Discovering the Current System State](#discovering-the-current-system-state)

# Introducing the Task Scheduler Object

The <code>[TaskScheduler](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskScheduler.html)</code> class defines an object that you can use to optimize the assignment of tasks to hosts within a Mesos framework.

## The Task Scheduling Loop

This is the typical task scheduling loop that you perform with the Fenzo task scheduler:

1. You get the latest resource offers from Mesos.
1. You get the list of tasks you want to assign.
1. You call the Fenzo task scheduler to assign tasks to hosts.
    1. The task scheduler rejects any old, unused offers that have expired.
    1. The task scheduler combines new and old offers to determine total resource availability.
    1. The task scheduler assigns tasks to hosts.
    1. The task scheduler rejects any offers that remain unused and that have expired.
    1. The task scheduler (optionally) launches the autoscaling evaluator, asynchronously.
    1. The task scheduler returns a report on the task assignments.
1. You check this result for tasks that Fenzo was unable to assign and may need to be reattempted.
1. You tell Mesos to launch any tasks that Fenzo has successfully assigned to hosts.
1. You call Fenzo&#8217;s `taskAssigner` for each task that you launch.
1. You return to the beginning and start this process again.

# How to Build a Task Scheduler Object

When you create a task scheduler object, you do so in a way that customizes it for your needs. This section will show you how to do this.

## The Builder Pattern

Fenzo uses the Builder Pattern to govern the creation of a task scheduler. If you have not encountered this pattern before, it may seem unusual. To create your `TaskScheduler` object, instead of calling that object&#8217;s constructor, you call a series of builder methods in this fashion:

    myScheduler = new TaskScheduler.Builder()
                                   .withSomeCustomization()
                                   .withAnotherCustomization()
                                   ⋮
                                   .andSoForth()
                                   .build();

The <code>[TaskScheduler.Builder](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskScheduler.Builder.html)</code> class has a set of methods that you can use to customize a generic task scheduler object. Each of these methods returns the same `TaskScheduler.Builder` object, but with your customizations. You can therefore chain these methods one after the other to make a series of customizations. When you finally call the <code>[build()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskScheduler.Builder.html#build--)</code> method at the end of this chain, the Builder returns a `TaskScheduler` object, made to order as you designed it.

## Your Options when Building Your Task Scheduler

There are many options available to you when you customize your `TaskScheduler` during this build process:

| **customization method** | **description** |
|------------|-----------------|
| `.disableShortfallEvaluation()` | By default, Fenzo evaluates task assignment failures and assesses pending tasks to make an estimate of whether, and which, additional resources will be needed. This is useful for determining how to scale up resources. But this is an expensive calculation and you can disable it if you do not need it. See: [[Autoscaling]]. |
| `.withAutoScaleByAttributeName()` | Call this method to indicate which host attribute you want your task scheduler to use in order to distinguish which hosts are in which autoscaling groups. You must call this method before you call `.withAutoScaleRule()`. See: [[Autoscaling]]. |
| `.withAutoScaleDownBalancedByAttributeName()` | Call this method to tell the autoscaler to try to maintain a balance of host varieties when it scales down a cluster. Pass the method a host attribute, and the autoscaler will attempt to scale down in such a way as to maintain a similar number of hosts with each value for that attribute. See: [[Autoscaling]]. |
| `.withAutoScalerCallback()` | The callback you pass to this method receives an indication when an autoscale action is to be performed, telling it which autoscale rule prompted the action and whether the action is to scale up or scale down the autoscale group. The callback then initiates the appropriate scaling actions. See: [[Autoscaling]] |
| `.withAutoScalerMapHostnameAttributeName()` | In some circumstances (for instance with Amazon Web Services), the host name is not the correct identifier for the host in the context of an autoscaling action (for instance, in AWS, you need the EC2 instance identifier).  If this is the case for your system, you need to implement a function that maps the host name to the identifier for the host in an autoscaling context so that Fenzo can perform autoscaling properly.  You provide this function to the task manager by means of this builder method.  See: [[Autoscaling]]. |
| `.withAutoScaleRule()` | Call this method to add an autoscaling rule that governs how your scheduler will autoscale hosts of a certain type. You must call `withAutoScaleByAttributeName()` before you call this method. See: [[Autoscaling]]. |
| `.withFitnessCalculator()` | Call this method to add a fitness calculator that your scheduler will use to compute the suitability of a particular host for a particular task. See: [[Scheduling Optimization Plugins]] |
| `.withFitnessGoodEnoughFunction()` | Call this method to add a thumbs-up/thumbs-down constraint that your scheduler will use to evaluate the suitability of a particular host for a particular task. See: [[Constraints]] |
| `.withInitialResAllocs()` | Call this method to set the initial limitations on how many resources will be available to each task group. See: [[Resource Allocation Limits]] |
| `.withLeaseOfferExpirySecs()` | Call this method to set the expiration time for resource offers. Your task scheduler will reject any offers that remain unused if this expiration period from the time of the offer expires. This ensures your scheduler will not hoard unuseful offers. The default is 120 seconds. |
| `.withLeaseRejectAction()` | **Required.** Call this method to establish a method that your task scheduler will call to notify you that it has rejected a resource offer so that you can, in turn, tell Mesos that you are declining the offer. |

### An Example from the Sample Framework

The sample Fenzo-aware Mesos framework implemented as the <code>[com.netflix.fenzo.samples.SampleFramework](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/samples/SampleFramework.html)</code> Java class gives an example of how to implement a `TaskScheduler` object.

    scheduler = new TaskScheduler.Builder()
                .withLeaseOfferExpirySecs(1000000000)
                .withLeaseRejectAction(new Action1<VirtualMachineLease>() {
                   @Override
                   public void call(VirtualMachineLease lease) {
                      mesosSchedulerDriverRef.get().declineOffer(lease.getOffer().getId());
                   }
                })
                .build();

## How to Modify Your Task Scheduler After Building It

In addition to those customizations you can make to your task scheduler as you build it, you can also change its behavior after you have built it and while it is operating. These are the `TaskScheduler` methods you can use to modify the behavior of your previously-built `TaskScheduler`:

| **method** | **description** |
|------------|-----------------|
| `addOrReplaceAutoScaleRule()` and `removeAutoscaleRule()` | Use these methods to change the autoscale rules you established when you built your task scheduler. See: [[Autoscaling]] |
| `setAutoscalerCallback()` | The callback you pass to this method receives an indication when an autoscale action happens, telling it which autoscale rule prompted the action and whether the action was to scale up or scale down the autoscale group. See: [[Autoscaling]] |
| `addOrReplaceResAllocs()` and `removeResAllocs()` | Use these methods to change the resource allocation limits you established when you built your task scheduler. See: [[Resource Allocation Limits]] |
| `disableVM()` and `disableVMByVMId()` | make a particular host ineligible to accept task assignments |
| `enableVM()` | make a previously-disabled host eligible to accept task assignments again |
| `setActiveVmGroupAttributeName()` | set the host attribute that Fenzo uses to determine to which group a host belongs |
| `setActiveVmGroups()` | establish a set of host groups that are active (hosts that belong to groups not in this list will be disabled, and Fenzo will not attempt to assign hosts to them) &mdash; if you do not call this method, or if you pass it a null List, Fenzo will consider all groups to be active |

# Scheduling Tasks

There are two ways to instruct Fenzo to schedule tasks... *TBD: why?* *TBD: do you have to choose one or the other, or can you launch some tasks one way and some tasks the other way?*

*Only difference is that in the simple mode no task placement optimizations are being sought and therefore no internal state is maintained. From more recent experience, this is not very interesting. Therefore, we may want to deemphasize the simple mode and only focus on the optimization mode being the way to use it. Maybe add a footnote kind of language to say if optimizations are not required, there is no need to call the taskAssigner and taskUnassigner actions.*

## Tasks and Offers

*TBD: introductory section*

### The TaskRequest Object

You describe your task&#8217;s needs by creating an object that implements the <code>[TaskRequest](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskRequest.html)</code> interface. This interface has a variety of methods with which Fenzo can query your task to determine its resource needs, which constraints apply to it (see [[Constraints]]), and to which task group it belongs.

When you implement this interface for your task, you give Fenzo the insight into the task that it needs to schedule your task appropriately.

### The VirtualMachineLease Object

You describe each Mesos resource offer by means of an object that implements the <code>[VirtualMachineLease](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/VirtualMachineLease.html)</code> interface.  You can get such an object by passing the `Offer` object that represents that Mesos offer into the <code>[VMLeaseObject](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/VMLeaseObject.html)</code> constructor.

## The scheduleOnce Method

The <code>[scheduleOnce()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskScheduler#scheduleOnce-java.util.List-java.util.List-)</code> method accepts a list of those tasks you would like to assign (in the form of `TaskRequest` objects), and a list of new resource offers (in the form of `VirtualMachineLease` objects). It then attempts to assign those tasks to hosts, based on both those new offers it is passed, and any unused and unexpired offers from previous such calls.

The Fenzo scheduler keeps track of all of the resource offers it has been made aware of, so you should never pass this method an offer you have previously passed to it (the method will fail with an `IllegalStateException` if you do). It also concatenates these offers when appropriate. For instance, if one offer says that a host has ports 9020&ndash;9280 available, and a second offer says that a host has ports 8000&ndash;9019 available, Fenzo will understand that the whole 8000&ndash;9280 range is available to a single task.

<code>scheduleOnce()</code> returns a <code>[SchedulingResult](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/SchedulingResult)</code> object.  You can use this object to get a map of which tasks were assigned to which virtual machines, and then can use this assignment map to launch the assigned tasks via Mesos. Here is a simplified example of how you might do this:

    /* get the task assignments from the response returned from scheduleOnce() */
    Map<String,VMAssignmentResult> resultMap = schedulingResult.getResultMap();
    /* loop through each assignment in this map of task assignments */
    for(VMAssignmentResult result: resultMap.values()) {
        /* get the resource offers that have been assigned */
        List<VirtualMachineLease> offersUsed = result.getLeasesUsed();
        /* create a list of tasks to launch, suitable for Mesos */
        List<Protos.TaskInfo> taskInfos = new ArrayList<>();
        /* convert each task that scheduleOnce() assigned into a
           Mesos-appropriate TaskInfo object and assign it to this list */
        for(TaskAssignmentResult t: result.getTasksAssigned())
            taskInfos.add(convertToTaskInfo(offersUsed, t.getTaskId()));
        /* create a list of resource offers, suitable for Mesos */ 
        List<Protos.OfferID> offerIDs = new ArrayList<>();
        /* add to this list each resource offer ID that scheduleOnce() assigned a task to */
        for(VirtualMachineLease l: offersUsed)
            offerIDs.add(l.getOffer().getId());
        /* tell Mesos to launch the tasks that scheduleOnce() assigned */
        mesosSchedulerDriver.launchTasks(offerIDs, taskInfos);
    }

*TBD: why do you have to do this? why doesn't scheduleOnce() return values that you can pass into launchTasks() immediately without having to go through all of the above stuff? In other words, why isn't there something like `mesosSchedulerDriver.launchTasks(schedulingResult.getOfferIDs(), schedulingResult.getTaskInfos())` or `schedulingResult.launchTasks(mesosSchedulerDriver)` that takes care of all of the above stuff for you?*

*Creating the TaskInfo object requires application/framework knowledge that is outside of Fenzo. For example, certain environment variables, the executor to use, command line details, etc. Fenzo only deals with scheduling related parameters of the task, not execution details.*

You can also use the list of task assignment failures that is available through the `SchedulingResult` object to make an additional attempt to launch those tasks on your next scheduling loop. *TBD: add more typical uses*

## Optimization Mode: getTaskAssigner() and getTaskUnassigner()

*TBD: I don't understand what this is all about, what it gains you, what features require it, etc.*

*See the note above where I suggested that we drop the "two" modes. There is only one mode, previously referred to as the optimizing mode. The getTaskAssigner() and getTaskUnassigner() must be called for each task being launched and that has terminated.*

*TBD: Mesos notifies the frameworks of task termination by means of a callback; the framework then calls getTaskUnassigner().call() to keep the accounting straight.*

# Managing Resource Offers

The task scheduler maintains a list of resource offers that you have passed it by means of the `scheduleOnce()` method and that remain unused. It will automatically reject any offers that remain unused longer than the expiration time that you established when you built the task scheduler. But you may also force certain of these offers (or all of them) to expire by calling one of the following `TaskScheduler` methods:

| **method** | **description** |
|------------|-----------------|
| `expireAllLeases()` | Call this method to instruct the task scheduler to reject all of the unused offers it is currently holding. |
| `expireAllLeases(hostname)` or `expireAllLeasesByVMId(id)` | Call one of these methods to instruct the task scheduler to reject all of the unused offers it is currently holding that concern resources offered by a particular VM. |
| `expireLease(offerID)` | Call this method to instruct the task scheduler to reject a particular offer. |

# Discovering the Current System State

Other `TaskScheduler` methods enable you to get insights into the current state of the task scheduler and the set of tasks and hosts it is working within:

| **method** | **description** |
|------------|-----------------|
| `getAutoScaleRules()` | Call this method to get a list of the autoscale rules currently in force on the task scheduler. See: [[Autoscaling]] |
| `getResAllocs()` | Call this method to get the set of resource allocation limitations that apply to each task group that the task scheduler is aware of. See: [[Resource Allocation Limits]] |
| `getResourceStatus()` | Call this method to get a list of values of all of the resources (such as memory, disk space, and ports) on all of the hosts known to the task scheduler. |
| `getVmCurrentStates()` | Call this to get the status of all known hosts, such as which tasks are running on them, which new tasks are assigned to them, and what resources are available on them. |

Another `TaskScheduler` method allows you to set a callback that the task scheduler will call whenever it performs an autoscale action: <code>[setAutoscalerCallback()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskScheduler.html#setAutoscalerCallback-com.netflix.fenzo.functions.Action1-)</code>. The callback you pass to this method receives an indication of what autoscale rule prompted the action and whether the action was to scale up or scale down the autoscale group. See also: [[Autoscaling]].

For more information on these methods and other methods that allow you to get insight into the behavior of Fenzo and the tasks and hosts it manages, see [[Insights]].

*TBD: perhaps this subsection should be omitted in favor of the [[Insights]] chapter.*