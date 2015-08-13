This page will introduce the debugging, troubleshooting, and insights facilities available to you in Fenzo.

**Contents:**

1. [How to Learn Which Tasks Are Assigned to Which Hosts](#how-to-learn-which-tasks-are-assigned-to-which-hosts)
2. [How to Learn How Long the Scheduling Process Is Taking](#how-to-learn-how-long-the-scheduling-process-is-taking)
3. [How to Learn Which Hosts Remain Idle](#how-to-learn-which-hosts-remain-idle)
4. [How to Learn About Scheduling Failures and Their Causes](#how-to-learn-about-scheduling-failures-and-their-causes)
5. [How to Learn About Rejected Resource Offers](#how-to-learn-about-rejected-resource-offers)
6. [How to Learn About Autoscale Actions](#how-to-learn-about-autoscale-actions)
7. [How to Learn Which Autoscale Rules Are in Effect](#how-to-learn-which-autoscale-rules-are-in-effect)
8. [How to Learn Which Resource Allocation Limitations Are in Effect](#how-to-learn-which-resource-allocation-limitations-are-in-effect)
9. [How to Learn When a Task Group Hits its Resource Allocation Limits](#how-to-learn-when-a-task-grou-hits-its-resource-allocation-limits)
10. [How to Learn Which Task Group Contains a Particular Task](#how-to-learn-which-task-group-contains-a-particular-task)
11. [How to Learn Which Resources Are Assigned to a Task](#how-to-learn-which-resources-are-assigned-to-a-task)
12. [How to Learn the Amount of Resources Currently Available on Particular Hosts](#how-to-learn-the-amount-of-resources-currently-available-on-particular-hosts)
13. [How to Learn Which Resources Are Available on Which Hosts](#how-to-learn-which-resources-are-available-on-which-hosts)

# How to Learn Which Tasks Are Assigned to Which Hosts

There are a number of approaches you can use to determine which tasks are running on which hosts, and which tasks are not yet running but have been assigned to hosts:

1. When you call your task scheduler’s <code>[scheduleOnce()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskScheduler.html#scheduleOnce-java.util.List-java.util.List-)</code> method to schedule a set of tasks, that method returns a <code>[SchedulingResult](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/SchedulingResult.html)</code>. That object includes the method <code>[getResultMap()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/SchedulingResult.html#getResultMap--)</code> which returns a map of host names to <code>[VMAssignmentResult](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/VMAssignmentResult.html)</code> objects. Those objects in turn have the <code>[getLeasesUsed()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/VMAssignmentResult.html#getLeasesUsed--)</code> and <code>[getTasksAssigned()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/VMAssignmentResult.html#getTasksAssigned--)</code> methods, which return information about the resource offers that participated in the assignments and which tasks were assigned on those hosts, in the form of <code>[VirtualMachineLease](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/VirtualMachineLease.html)</code> objects and <code>[TaskAssignmentResult](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskAssignmentResult.html)</code> objects respectively. This approach will give you insight into which tasks have been *assigned* to which hosts in the current scheduling round (but not about which tasks are already running on those hosts).
2. You can call your task scheduler’s <code>[getVmCurrentStates()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskScheduler.html#getVmCurrentStates--)</code> method to get a list of <code>[VirtualMachineCurrentState](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/VirtualMachineCurrentState.html)</code> objects, one for each host that is known to the task scheduler. Each of these objects has a <code>[getTasksCurrentlyAssigned()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/VirtualMachineCurrentState.html#getTasksCurrentlyAssigned--)</code> method that returns a `TaskAssignmentResult` object that represents each task that the task scheduler has assigned to that host but that is not yet running on it; each of these objects also has a <code>[getRunningTasks()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/VirtualMachineCurrentState.html#getRunningTasks--)</code> method that returns a <code>[TaskRequest](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskRequest.html)</code> object representing each task that is already running on the host.
3. When Fenzo calls a fitness calculator’s <code>[calculateFitness()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/VMTaskFitnessCalculator.html#calculateFitness-com.netflix.fenzo.TaskRequest-com.netflix.fenzo.VirtualMachineCurrentState-com.netflix.fenzo.TaskTrackerState-)</code> method, it passes in a <code>[TaskTrackerState](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskTrackerState.html)</code> object. This object includes two methods: <code>[getAllCurrentlyAssignedTasks()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskTrackerState.html#getAllCurrentlyAssignedTasks--)</code> and <code>[getAllRunningTasks()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskTrackerState.html#getAllRunningTasks--)</code>, which give you maps of task IDs to <code>[TaskTracker.ActiveTask](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskTracker.ActiveTask.html)</code> objects, which represent tasks which have been assigned but are not yet running, and tasks which are already running, respectively.

# How to Learn How Long the Scheduling Process Is Taking

When you call your task scheduler’s <code>[scheduleOnce()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskScheduler.html#scheduleOnce-java.util.List-java.util.List-)</code> method to schedule a set of tasks, that method returns a <code>[SchedulingResult](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/SchedulingResult.html)</code>. That object includes the method <code>[getRuntime()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/SchedulingResult.html#getRuntime--)</code> which returns the number of milliseconds that elapsed during the `scheduleOnce()` call.

You may want to monitor how long each scheduling run takes in this way, and, if that time exceeds some threshold, adjust your fitness “good enough” function so that the task scheduler will find targets for tasks more quickly (though less-optimally).

You registered this fitness “good enough” function when you built your task scheduler, by means of the <code>[.withFitnessGoodEnoughFunction()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskScheduler.Builder.html#withFitnessGoodEnoughFunction-com.netflix.fenzo.functions.Func1-)</code> builder method.  The function takes a value between 0.0 (completely unfit) and 1.0 (perfectly fit) that describes the fitness of a particular host for a particular task and decides, by returning a boolean value, whether that value is a “good enough” fit such that the task scheduler should go ahead and assign the task to the host.  If you write this function to only return `true` for values at or near 1.0, the task scheduler will spend more time searching for a good fit; if you write the function to return `true` for lower values, the task scheduler will be able to find a host to assign the task to more quickly.

# How to Learn Which Hosts Remain Idle

When you call your task scheduler’s <code>[scheduleOnce()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskScheduler.html#scheduleOnce-java.util.List-java.util.List-)</code> method to schedule a set of tasks, that method returns a <code>[SchedulingResult](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/SchedulingResult.html)</code>. That object includes the method <code>[getIdleVMsCount()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/SchedulingResult.html#getIdleVMsCount--)</code> which returns the number of hosts that will remain idle after the just-scheduled tasks are started. The <code>[getTotalVMsCount()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/SchedulingResult.html#getTotalVMsCount--)</code> gets a count of all of the hosts, idle and not, so you can also determine what percentage of hosts remain idle.

# How to Learn About Scheduling Failures and Their Causes

When you call your task scheduler’s <code>[scheduleOnce()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskScheduler.html#scheduleOnce-java.util.List-java.util.List-)</code> method to schedule a set of tasks, that method returns a <code>[SchedulingResult](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/SchedulingResult.html)</code>. That object includes the method <code>[getFailures()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/SchedulingResult.html#getFailures--)</code> which returns a Map that maps <code>[TaskRequest](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskRequest.html)</code> objects (representing tasks) to Lists of <code>[TaskAssignmentResult](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskAssignmentResult.html)</code> objects (which represent the reasons why the tasks could not be scheduled).

If the reason the task could not be scheduled is that a Constraint was not satisfied (see [[Constraints]]), you can learn more about the reason for this failure by calling <code>[TaskAssignmentResult.getConstraintFailure()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskAssignmentResult.html#getConstraintFailure--)</code> which returns a <code>[ConstraintFailure](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/ConstraintFailure.html)</code> object. That object has <code>[getName()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/ConstraintFailure.html#getName--)</code>, <code>[getReason()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/ConstraintFailure.html#getReason--)</code>, and <code>[toString()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/ConstraintFailure.html#toString--)</code> methods that you can call to get further insight into which constraint failed and why.

If, on the other hand, the reason the task could not be scheduled is that there were insufficient resources on the host or that the task would cause the task group to exceed its resource allocation limits, you can learn more about the reasons for this failure by calling <code>[TaskAssignmentResult.getFailures()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskAssignmentResult.html#getFailures--)</code> which returns a List of <code>[AssignmentFailure](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/AssignmentFailure.html)</code> objects, one for each resource that was insufficient. You can query these objects to determine which resource it concerns, how much the task requested, how much the host has available, and how much was already in use on the host (the <code>[toString()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/AssignmentFailure.html#toString--)</code> method is an easy way to get a quick overview of this information).

# How to Learn About Rejected Resource Offers

When you call your task scheduler’s <code>[scheduleOnce()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskScheduler.html#scheduleOnce-java.util.List-java.util.List-)</code> method to schedule a set of tasks, that method returns a <code>[SchedulingResult](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/SchedulingResult.html)</code>. That object includes the method <code>[getLeasesRejected()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/SchedulingResult.html#getLeasesRejected--)</code> which returns a count of all of those resources offers that were rejected during the current scheduling cycle.

# How to Learn About Autoscale Actions

You can establish an autoscale callback function, either when you build your task scheduler or after you have built it (see [[Building Your Scheduler]]). Fenzo will pass this callback function an object that implements the <code>[AutoScaleAction](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/AutoScaleAction.html)</code> interface whenever it performs an autoscale action. In practice, this will either be a <code>[ScaleDownAction](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/ScaleDownAction.html)</code> object or a <code>[ScaleUpAction](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/ScaleUpAction.html)</code> object. Your callback can call the object’s <code>[getType()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/AutoScaleAction.html#getType--)</code> method to determine which — that function returns an <code>[AutoScaleAction.Type](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/AutoScaleAction.Type.html)</code> of either `Down` or `Up.`

The <code>[getRuleName()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/AutoScaleAction.html#getRuleName--)</code> method of the `AutoScaleAction` interface returns the name of the autoscale rule that prompted the scaling action.

If the action is a `Down` action, you can call its <code>[getHosts()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/ScaleDownAction.html#getHosts--)</code> method to get a Collection of hostnames representing those hosts that are being removed from the cluster during the downscale event.  If the action is an `Up` action, you can call its <code>[getScaleUpCount()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/ScaleUpAction.html#getScaleUpCount--)</code> to get a count of how many hosts are being added to the cluster during the upscale event.

# How to Learn Which Autoscale Rules Are in Effect

To get a list of all of the autoscale rules in effect throughout the system that is being managed by the task scheduler, call its <code>[getAutoScaleRules()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskScheduler.html#getAutoScaleRules--)</code> method. This method returns a Collection of <code>[AutoScaleRule](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/AutoScaleRule.html)</code> objects.

You can then call each `AutoScaleRule` object’s <code>[getRuleName()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/AutoScaleRule.html#getRuleName--)</code> method to get the name of the autoscale group to which it applies.

# How to Learn Which Resource Allocation Limitations Are in Effect

To get a list of all of the resource allocation limits in effect throughout the system that is being managed by the task scheduler, call its <code>[getResAllocs()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskScheduler.html#getResAllocs--)</code> method. This method returns a Map that maps task group names to <code>[ResAllocs](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/sla/ResAllocs.html)</code> objects that represent the resource allocation limits.

# How to Learn When a Task Group Hits its Resource Allocation Limits

If a task group hits its resource allocation limits, such that an attempt to assign a new task in that group fails because that task would exceed the limits, this is reported in the `TaskAssignmentResult` for that task. Call [`TaskAssignmentResult.getFailures()`](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskAssignmentResult.html#getFailures--) which returns a List of <code>[AssignmentFailure](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/AssignmentFailure.html)</code> objects to discover this failure.  The `AssignmentFailure`&#8217;s [`getResource()`](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/AssignmentFailure.html#getResource--) method will return [`ResAllocs`](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/VMResource.html#ResAllocs) if the cause of the failure was that the task would have caused the task group to exceed its resource allocation limits.

If the Fenzo task scheduler fails to assign a task from a particular task group because that task would cause the group to exceed its resource allocation limits, the task scheduler will not attempt to assign any other tasks from that group during that scheduling trial. This means that you will not receive multiple failure indications in the `TaskAssignmentResult` even though there may be multiple tasks in the same group that the task scheduler failed to assign for this reason.

# How to Learn Which Task Group Contains a Particular Task

A task is represented by an object that implements the <code>[TaskRequest](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskRequest.html)</code> interface. That interface contains a <code>[taskGroupName()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskRequest.html#taskGroupName--)</code> method. Call that method and it will return the name of the task group the task belongs in, as a String.

If you do not have the `TaskRequest`-implementing object that corresponds to your task, but you do have a <code>[TaskAssignmentResult](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskAssignmentResult.html)</code> object, you can call its <code>[getRequest()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskAssignmentResult.html#getRequest--)</code> method to get the associated `TaskRequest` object.  Similarly, if you have a <code>[TaskTracker.ActiveTask](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskTracker.ActiveTask.html)</code> object, you can call its <code>[getTaskRequest()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskTracker.ActiveTask.html#getTaskRequest--)</code> method to get the associated `TaskRequest` object.

# How to Learn Which Resources Are Assigned to a Task

When the task scheduler has assigned a task to a host, you may find it represented in two forms: either as a <code>[TaskAssignmentResult](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskAssignmentResult.html)</code> object or a <code>[TaskTracker.ActiveTask](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskTracker.ActiveTask.html)</code> object. Depending on which sort of object you have, you can determine the resources assigned to the associated task in two ways:

1. If you have a `TaskAssignmentResult` object, you can call the following of its methods to learn about resources the task is assigned to use:
    * <code>[getAssignedPorts()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskAssignmentResult.html#getAssignedPorts--)</code>
    * <code>[getHostname()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskAssignmentResult.html#getHostname--)</code>
2. If you have a `TaskTracker.ActiveTask` object, you can call its <code>[getTotalLease()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskTracker.ActiveTask.html#getTotalLease--)</code> method, which will return an object that implements the <code>[VirtualMachineLease](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/VirtualMachineLease.html)</code> interface. This interface has several methods that describe the resource offer that was adopted by the task, as shown in the following table:

| **method** | **description** |
|------------|-----------------|
| <code>[cpuCores()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/VirtualMachineLease.html#cpuCores--)</code> | Get the number of cores (CPUs) assigned to this task. |
| <code>[diskMB()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/VirtualMachineLease.html#diskMB--)</code>   | Get the amount of disk space, in megabytes, assigned to this task. |
| <code>[hostname()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/VirtualMachineLease.html#hostname--)</code> | Get the name of the host to which the task was assigned. |
| <code>[memoryMB()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/VirtualMachineLease.html#memoryMB--)</code> | Get the amount of memory, in megabytes, assigned to this task. |
| <code>[networkMbps()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/VirtualMachineLease.html#networkMbps--)</code> | Get the amount of network bandwidth, in megabits per second, assigned to this task. |
| <code>[portRanges()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/VirtualMachineLease.html#portRanges--)</code>  | Get the list of port ranges that are assigned to this task. |

You can also call <code>[TaskAssignmentResult.getRequest()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskAssignmentResult.html#getRequest--)</code> or <code>[TaskTracker.ActiveTask.getTaskRequest()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskTracker.ActiveTask.html#getTaskRequest--)</code> to get the original `TaskRequest` object that contains information about which resources the task <em>requested</em> (not those it was ultimately assigned).

# How to Learn the Amount of Resources Currently Available on Particular Hosts

You can call your task scheduler’s <code>[getVmCurrentStates()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskScheduler.html#getVmCurrentStates--)</code> method to get a list of <code>[VirtualMachineCurrentState](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/VirtualMachineCurrentState.html)</code> objects, one for each host that is known to the task scheduler. Each of these objects has a <code>[getCurrAvailableResources()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/VirtualMachineCurrentState.html#getCurrAvailableResources--)</code> method that returns an object that implements the <code>[VirtualMachineLease](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/VirtualMachineLease.html)</code> interface, including the methods in the table below:

| **method** | **description** |
|------------|-----------------|
| <code>[cpuCores()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/VirtualMachineLease.html#cpuCores--)</code> | Get the number of cores (CPUs) available to be assigned on this host. |
| <code>[diskMB()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/VirtualMachineLease.html#diskMB--)</code>   | Get the amount of disk space, in megabytes, available to be assigned on this host. |
| <code>[hostname()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/VirtualMachineLease.html#hostname--)</code> | Get the name of this host. |
| <code>[memoryMB()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/VirtualMachineLease.html#memoryMB--)</code> | Get the amount of memory, in megabytes, available to be assigned on this host. |
| <code>[networkMbps()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/VirtualMachineLease.html#networkMbps--)</code> | Get the amount of network bandwidth, in megabits per second, available to be assigned on this host. |
| <code>[portRanges()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/VirtualMachineLease.html#portRanges--)</code>  | Get the list of port ranges that are available for assigning on this host. |

Also, when you call your scheduler’s <code>[scheduleOnce()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskScheduler.html#scheduleOnce-java.util.List-java.util.List-)</code> to schedule a set of tasks, that method returns a <code>[SchedulingResult](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/SchedulingResult.html)</code> object. That object includes the method <code>[getResultMap()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/SchedulingResult.html#getResultMap--)</code> which returns a map of host names to <code>[VMAssignmentResult](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/VMAssignmentResult.html)</code> objects. Those objects in turn have the <code>[getLeasesUsed()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/VMAssignmentResult.html#getLeasesUsed--)</code> method, which returns information about the resource offers that participated in the assignments, in the form of objects that implement that `VirtualMachineLease` interface. This approach, however, will only return information about hosts that have participated in the recent scheduling round.

# How to Learn Which Resources Are Available on Which Hosts

If you call your task scheduler’s `getResourceStatus()` method, it will return a Map that maps the name of every host it knows about to another Map that maps resource types to an indication of the amount of that resource that is used and that is available, in the form of an array (<code>[<i>usedAmount</i>,<i>unusedAmount</i>]</code>).

This map takes a form something like this:

    { 'host one' : {
        VMResource.CPU : [3,1],
        VMResource.Disk : [40000,40000],
        VMResource.Memory : [10006,6100],
        VMResource.Network : [1500,500],
        VMResource.Ports : [2000,63535]
      },
      'host two' : {
        ⋮
      },
      ⋮
      'host n' : {
        ⋮
      }
    }