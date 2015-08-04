You can restrict the amount of resources (CPU cores, disk space, memory, and bandwidth) available to a group of tasks, such that a new task in that group will not be assigned even to an available and fit host if that task would cause the group of tasks to exceed those resource limits. This page explains how to establish such limits.

**Contents:**

1. [Defining Resource Allocation Limits](#defining-resource-allocation-limits)
2. [Defining Task Groups](#defining-task-groups)
3. [Assigning Resource Allocation Limits to Task Groups](#assigning-resource-allocation-limits-to-task-groups)
    1. [Adding Resource Allocation Limits to Your Task Scheduler at Build Time](#adding-resource-allocation-limits-to-your-task-scheduler-at-build-time)
    2. [Adding or Changing Your Resource Allocation Limits at Run Time](#adding-or-changing-your-resource-allocation-limits-at-run-time)

# Defining Resource Allocation Limits

You define resource allocation limit on a per-task-group basis by means of an object that implements the <code>[ResAllocs](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/sla/ResAllocs.html)</code> interface. You obtain this object by means of the <code>[ResAllocsBuilder](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/sla/ResAllocsBuilder.html)</code> (see [[The Builder Pattern|Building Your Scheduler#the-builder-pattern]] if you are unfamiliar with builders):

| **method**          | **parameter** | **description** |
|---------------------|---------------|-----------------|
| `withCores()`       | `double`      | Limits the number of cores the task group can use to the number you pass in to this method. |
| `withDisk()`        | `double`      | Limits the amount of disk space the task group can use to the number of MB you pass in to this method. |
| `withMemory()`      | `double`      | Limits the amount of memory the task group can use to the number of MB you pass in to this method. |
| `withNetworkMbps()` | `double`      | Limits the amount of bandwidth the task group can use to the number of megabits per second you pass in to this method. |

If you do not want to limit the task group&#8217;s use of one or more of these resources, you can simply omit the associated builder method. In this case, the resource allocation limit for the associated resource is `Double.MAX_VALUE` &mdash; that is, it is effectively unlimited.

Create a resource allocation definition object by chaining these methods, like in this example:

    myResAllocs = new ResAllocBuilder(taskGroupName).withCores(maxCores)
                                                    .withDisk(maxDisk)
                                                    .withMemory(maxMemory)
                                                    .withNetworkMbps(maxBandwidth)
                                                    .build();

# Defining Task Groups

Each task request is defined as an object that implements the <code>[TaskRequest](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskRequest.html)</code> interface, which includes the `taskGroupName()` method that returns the name of the task group the task belongs to. If this name matches the name of an active resource allocations limits rule that, when it was built, was passed the same name as *its* task group name, the resource allocations limits will apply to that task.

# Assigning Resource Allocation Limits to Task Groups

You have two options too make your defined resource allocation limits active so that the task scheduler will know to apply them to tasks in the task group for which you defined them:

1. You can add a set of resource allocation limits to the task scheduler when you build it (see [[Building Your Scheduler]]).
2. You can add, replace, or remove individual resource allocation limits in an already-built task scheduler by calling its methods.

## Adding Resource Allocation Limits to Your Task Scheduler at Build Time

To build a task scheduler with a set of resource allocation limits predefined, call its `withInitialResAllocs()` builder method. *TBD: why do you need to pass a `String`:`ResAlloc` Map if the ResAlloc object already contains a reference to the task group name?*

You add this method in the builder chain for your task scheduler as in the following example:

    myResAllocs1 = new ResAllocBuilder("task group 1").….build();
    myResAllocs2 = new ResAllocBuilder("task group 2").….build();
    ⋮
    Map allMyResAllocs = new HashMap();
    myResAllocs.put("task group 1", myResAllocs1);
    myResAllocs.put("task group 2", myResAllocs2);
    ⋮
    myScheduler = new TaskScheduler.Builder()
                                   ⋮
                                   .withInitialResAllocs(allMyResAllocs)
                                   ⋮
                                   .build();

## Adding or Changing Your Resource Allocation Limits at Run Time

Use the following methods to change the resource allocation limits to be enforced by an already-built task scheduler.

| **method** | **description** |
|------------|-----------------|
| <code>[getResAllocs()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskScheduler.html#getResAllocs--)</code> | Call this method to get a Map that maps host group names to the `ResAllocs`-implementing object that governs the resource allocation limits for that group. |
| <code>[addOrReplaceResAllocs()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskScheduler.html#addOrReplaceResAllocs-com.netflix.fenzo.sla.ResAllocs-)</code> | Pass this method a `ResAllocs`-implementing object and it will activate the resource allocation limits it defines. If resource allocation limits were already defined for the same group as that of the passed-in limits, they will be overwritten by this method. |
| <code>[removeResAllocs()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskScheduler.html#removeResAllocs-java.lang.String-)</code> | Rescind the resource allocation limits that are currently in force for a particular task group. |