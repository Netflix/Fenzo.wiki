This page will introduce the debugging, troubleshooting, and insights facilities available to you in Fenzo.

*TBD: add cross-references, links to javadocs*

# How to Learn Which Tasks Are Assigned to Which Hosts

There are a number of approaches you can use to determine which tasks are running on which hosts, and which tasks are not yet running but have been assigned to hosts:

1. When you call `TaskScheduler.scheduleOnce()` to schedule a set of tasks, that method returns a `SchedulingResult`. That object includes the method `getResultMap()` which returns a map of host names to `VMAssignmentResult` objects. Those objects in turn have the `getLeasesUsed()` and `getTasksAssigned()` methods, which return information about the resource offers that participated in the assignments and which tasks were assigned on those hosts, in the form of `VirtualMachineLease` objects and `TaskAssignmentResult` objects respectively. This approach will give you insight into which tasks have been *assigned* to which hosts in the current scheduling round (but not about which tasks are already running on those hosts).
2. You can call your task scheduler&#8217;s `getVmCurrentStates()` method to get a list of `VirtualMachineCurrentState` objects, one for each host that is known to the task scheduler. Each of these objects has a `getTasksCurrentlyAssigned()` method that returns a `TaskAssignmentResult` object representing each task that has been assigned to that host but is not yet running on it; each of these objects also has a `getRunningTasks()` method that returns a `TaskRequest` object representing each task that is already running on the host.
3. When Fenzo calls a fitness calculator&#8217;s `calculateFitness()` method, it passes in a `TaskTrackerState` object. This object includes two methods: `getAllCurrentlyAssignedTasks()` and `getAllRunningTasks()`, which give you maps of task IDs to `TaskTracker.ActiveTask` objects, which represent tasks which have been assigned but are not yet running, and tasks which are already running, respectively.

# How to Learn How Long the Scheduling Process Is Taking

When you call your task scheduler&#8217;s `scheduleOnce()` method to schedule a set of tasks, that method returns a `SchedulingResult`. That object includes the method `getRuntime()` which returns the number of milliseconds that elapsed during the `scheduleOnce()` call.

# How to Learn Which Hosts Remain Idle

When you call your task scheduler&#8217;s `scheduleOnce()` method to schedule a set of tasks, that method returns a `SchedulingResult`. That object includes the method `getIdleVMsCount()` which returns the number of hosts that will remain idle after the just-scheduled tasks are started. The `getTotalVMsCount()` gets a count of all of the hosts, idle and not, so you can also determine what percentage of hosts remain idle.

# How to Learn About Scheduling Failures and Their Causes

*TBD: `SchedulingResult.getFailures()` gets you a map of `TaskRequest`=>`List<TaskAssignmentResult>`.*

*TBD: methods of `AssignmentFailure` can be used if the cause of failure was a lack of necessary resources; these methods say which resource caused the failure, how much was requested, how much was available, &c.*

*TBD: methods of `ConstraintEvaluator.result` can be used to determine if a constraint failed and if so why. `ConstraintEvaluator.evaluate()` returns this, but I'm not sure how available that method is to people as a debugging tool...*

*TBD: there's also the `ConstraintFailure` class, with it's `getName()`, `getReason()`, and `toString()` methods.*

# How to Learn About Rejected Resource Offers

*TBD: `SchedulingResult.getLeasesAdded()` and `.getLeasesRejected()`; not sure what `.getNumAllocations()` does.*

# How to Learn About Autoscale Actions

*TBD: methods of `AutoScaleAction` tell you the rule name and whether the action was up or down. A method of its subclass, `ScaleDownAction`, tells you which hosts will be removed. A method of its subclass, `ScaleUpAction`, tells you by how many hosts the group is to scale up.*

# How to Learn Which Autoscale Rules Are in Effect

*TBD: `TaskScheduler.getAutoScaleRules()`*

*TBD: You can use `AutoScaleRules.get(autoscaleGroupName)` to get the rule in effect for a particular group*

# How to Learn Which Resource Allocation Limitations Are in Effect

*TBD: `TaskScheduler.getResAllocs()`*

# How to Learn When a Task Group Hits its Resource Allocation Limits

# How to Learn Which Task Group Contains a Particular Task

# How to Learn the Total Amount of Resources Currently Available on a Particular Host

*TBD: `VirtualMachineCurrentState.getCurrAvailableResources()` gets you a `VirtualMachineLease` object; you can use that object to get all sorts of info about the resource offer; you can get a list of these objects for all hosts with `TaskScheduler().getVmCurrentStates()`*

# How to Learn Which Resources Are Available on Which Hosts

*TBD: `TaskScheduler().getResourceStatus()`*

# How to Learn Which Resources Are Assigned to a Task

*TBD: `TaskTracker.ActiveTask.getTaskRequest()` gets you the original task request object with its resource requests; `.getTotalLease()` gets you the virtual machine lease object that describes the resources assigned to it.; you get a `TaskTracker.ActiveTask` object from methods of `TaskTrackerState`*