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
1. You call Fenzo’s `taskAssigner` for each task that you launch.
1. You return to the beginning and start this process again.

# How to Build a Task Scheduler Object

When you create a task scheduler object, you do so in a way that customizes it for your needs. This section will show you how to do this.

## The Builder Pattern

Fenzo uses the Builder Pattern to govern the creation of a task scheduler. If you have not encountered this pattern before, it may seem unusual. To create your `TaskScheduler` object, instead of calling that object’s constructor, you call a series of builder methods in this fashion:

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
| `.withFitnessGoodEnoughFunction()` | Pass this method a function that takes a value between 0.0 (completely unfit) and 1.0 (perfectly fit) that describes the fitness of a particular host for a particular task, and decides, by returning a boolean value, whether that value is a “good enough” fit such that the task scheduler should go ahead and assign the task to the host. If you write this function to only return true for values at or near 1.0, the task scheduler will spend more time searching for a good fit; if you write the function to return true for lower values, the task scheduler will be able to find a host to assign the task to more quickly. |
| `.withInitialResAllocs()` | Call this method to set the initial limitations on how many resources will be available to each task group. See: [[Resource Allocation Limits]] |
| `.withLeaseOfferExpirySecs()` | Call this method to set the expiration time for resource offers. Your task scheduler will reject any offers that remain unused if this expiration period from the time of the offer expires. This ensures your scheduler will not hoard unuseful offers. The default is 120 seconds. |
| `.withLeaseRejectAction()` | **Required.** Call this method to establish a method that your task scheduler will call to notify you that it has rejected a resource offer so that you can, in turn, tell Mesos that you are declining the offer. |

*TBD: if you don't pass a withFitnessGoodEnoughFunction, what's the default "good enough" fitness value?*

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
| `setActiveVmGroups()` | establish a set of host groups that are active (hosts that belong to groups not in this list will be disabled, and Fenzo will not attempt to assign hosts to them) — if you do not call this method, or if you pass it a null List, Fenzo will consider all groups to be active |

# Scheduling Tasks

You schedule tasks by passing a list of tasks and a list of resource offers into your task scheduler (which may also take into account previously-unused resource offers that are still available).

## Tasks and Offers

Tasks are defined as `TaskRequest` objects, and offers as `VirtualMachineLease` objects. You need to create a set of each of these to pass into your task scheduler so that it can correctly assign tasks to offers. The following subsections show you how to create these objects.

### The TaskRequest Object

You describe your task’s needs by creating an object that implements the <code>[TaskRequest](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskRequest.html)</code> interface. This interface has a variety of methods with which Fenzo can query your task to determine its resource needs, which constraints apply to it (see [[Constraints]]), and to which task group it belongs.

When you implement this interface for your task, you give Fenzo the insight into the task that it needs to schedule your task appropriately.

### The VirtualMachineLease Object

You describe each Mesos resource offer by means of an object that implements the <code>[VirtualMachineLease](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/VirtualMachineLease.html)</code> interface.  You can get such an object by passing the `Offer` object that represents that Mesos offer (and that you received from Mesos) into the <code>[VMLeaseObject](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/VMLeaseObject.html)</code> constructor.

## The scheduleOnce Method

The <code>[scheduleOnce()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskScheduler#scheduleOnce-java.util.List-java.util.List-)</code> method accepts a list of those tasks you would like to assign (in the form of `TaskRequest` objects), and a list of new resource offers (in the form of `VirtualMachineLease` objects). It then attempts to assign those tasks to hosts, based on both those new offers it is passed, and any unused and unexpired offers from previous such calls.

The Fenzo scheduler keeps track of all of the resource offers it has been made aware of, so you should never pass this method an offer that you have previously passed to it (the method will fail with an `IllegalStateException` if you do). It also concatenates these offers when appropriate. For instance, if one offer says that a host has ports 9020–9280 available, and a second offer says that a host has ports 8000–9019 available, Fenzo will understand that the whole 8000–9280 range is available to a single task.

<code>scheduleOnce()</code> returns a <code>[SchedulingResult](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/SchedulingResult)</code> object.  You can use this object to get a map of which tasks were assigned to which virtual machines, and then can use this assignment map to launch the assigned tasks via Mesos. Here is a simplified example of how you might do this:

    /*
     * get the task assignments from the response returned from scheduleOnce():
     */
    Map<String,VMAssignmentResult> resultMap = schedulingResult.getResultMap();
    /*
     * loop through each assignment in this map of task assignments:
     */
    for(VMAssignmentResult result: resultMap.values()) {
        /*
         * get the resource offers that have been assigned:
         */
        List<VirtualMachineLease> offersUsed = result.getLeasesUsed();
        /*
         * create a list of tasks to launch, suitable for Mesos:
         */
        List<Protos.TaskInfo> taskInfos = new ArrayList<>();
        /*
         * convert each task that scheduleOnce() assigned into a
         * Mesos-appropriate TaskInfo object and assign it to this list:
         */
        for(TaskAssignmentResult t: result.getTasksAssigned()) {
            taskInfos.add(convertToTaskInfo(offersUsed, t.getTaskId()));
            /*
             * don't forget to notify the Fenzo task assigner of each task you assign:
             */
            myTaskScheduler.getTaskAssigner().call(t.getRequest(), offersUsed.get(0).hostname());
        }
        /*
         * create a list of resource offers, suitable for Mesos
         */ 
        List<Protos.OfferID> offerIDs = new ArrayList<>();
        /*
         * add to this list each resource offer ID that scheduleOnce() assigned a task to
         */
        for(VirtualMachineLease l: offersUsed)
            offerIDs.add(l.getOffer().getId());
        /*
         * tell Mesos to launch the tasks that scheduleOnce() assigned
         */
        mesosSchedulerDriver.launchTasks(offerIDs, taskInfos);
    }

You can also use the list of task assignment failures that is available through the `SchedulingResult` object to make an additional attempt to launch those tasks on your next scheduling loop.

### getTaskAssigner() and getTaskUnassigner()

For each task you assign and launch, you must call your task scheduler’s <code>[getTaskAssigner()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskScheduler.html#getTaskAssigner--).call()</code> method in order to notify Fenzo that the task has actually been assigned to a host.

In addition, in your framework’s task completion callback that you supply to Mesos, you must call your task scheduler’s <code>[getTaskUnAssigner()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskScheduler.html#getTaskUnAssigner--).call()</code> method to notify Fenzo that the task is no longer assigned.

Some scheduling optimizers need to know not only which tasks are waiting to be scheduled and which hosts have resource offers available, but also which tasks have previously been assigned and are currently running on hosts. These two methods help Fenzo provide this information to these scheduling optimizers.

# Managing Resource Offers

The task scheduler maintains a list of resource offers that you have passed it by means of the `scheduleOnce()` method and that remain unused. It will automatically reject any offers that remain unused longer than the expiration time that you established when you built the task scheduler. But you may also force certain of these offers (or all of them) to expire by calling one of the following `TaskScheduler` methods:

| **method** | **description** |
|------------|-----------------|
| <code>[expireAllLeases()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskScheduler.html#expireAllLeases--)</code> | Call this method to instruct the task scheduler to reject all of the unused offers it is currently holding. |
| <code>[expireAllLeases(hostname)](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskScheduler.html#expireAllLeases-java.lang.String-)</code> or <code>[expireAllLeasesByVMId(id)](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskScheduler.html#expireAllLeasesByVMId-java.lang.String-)</code> | Call one of these methods to instruct the task scheduler to reject all of the unused offers it is currently holding that concern resources offered by a particular VM. |
| <code>[expireLease(offerID)](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskScheduler.html#expireLease-java.lang.String-)</code> | Call this method to instruct the task scheduler to reject a particular offer. |