This page will introduce the debugging, troubleshooting, and insights facilities available to you in Fenzo.

# How to Learn Which Tasks Are Assigned to Which Hosts

*TBD: `TaskTrackerState.getAllCurrentlyAssignedTasks()` and `.getAllRunningTasks()` give you maps of task IDs to `TaskTracker.ActiveTask` objects*

*TBD: `SchedulingResult.getResultMap()` shows you what happened during the latest scheduling round.*

*TBD: `VirtualMachineCurrentState.getRunningTasks()` shows you which tasks are running on a particular host in the form of `TaskRequest`; `.getTasksCurrentlyAssigned()` gets those assigned but not yet running in the form of `TaskAssignmentResult`.*

*TBD: `VMAssignmentResult.getHostname()`, `getLeasesUsed()`, `getTasksAssigned()*

# How to Learn How Long the Scheduling Process Is Taking

*TBD: `SchedulingResult.getRuntime()`*

# How to Learn Which Hosts Remain Idle

*TBD: `SchedulingResult.getIdleVMsCount()` gets the number of idle hosts after a scheduling round. `.getTotalVMsCount()` gets a count of all of the hosts, idle and not.*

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

*TBD: `TaskTracker.ActiveTask.getTaskRequest()` gets you the original task request object with its resource requests; `.getTotalLease()` gets you the virtual machine lease object that describes the resources assigned to it.`; you get a `TaskTracker.ActiveTask` object from methods of `TaskTrackerState`*