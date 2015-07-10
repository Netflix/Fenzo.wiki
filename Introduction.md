Welcome to the Fenzo wiki!

Fenzo is a generic task scheduler Java library for Apache Mesos frameworks, with plug-ins support for scheduling optimizations.

Apache Mesos frameworks eventually match and assign resources to pending tasks. Fenzo presents a plug-ins based, generic Java library for scheduling resources to tasks with a variety of scheduling objectives possible, such as bin packing, balancing across resource abstractions (e.g., AWS availability zones or data center racks), resource affinity and task locality.

## Fenzo is not a Mesos Framework

Fenzo library can be used by Apache Mesos frameworks; it is not another framework. Fenzo focuses on scheduling of resources to tasks and task placement optimizations. The resource offers that the frameworks receive from Mesos and the tasks that are given to the framework are provided as input to Fenzo. The output is a task assignment result that uses scheduling objectives set via various plug-ins into the scheduler. The assignments are then used by the framework to launch tasks on the assigned hosts using its Mesos driver.

## Libraries

- fenzo-core
    The core scheduler library for Apache Mesos frameworks. 
- fenzo-triggers
    Utility library for setting up triggers based on cron style specification. 
