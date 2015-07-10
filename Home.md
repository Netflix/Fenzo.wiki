Welcome to the Fenzo wiki!

Fenzo is a generic task scheduler Java library for Apache Mesos frameworks, with plug-ins support for scheduling optimizations.

Apache Mesos frameworks eventually match and assign resources to pending tasks. Fenzo presents a plug-ins based, generic Java library for scheduling resources to tasks with a variety of scheduling objectives possible, such as bin packing, balancing across resource abstractions (e.g., AWS availability zones or data center racks), resource affinity and task locality.

## Packages

- fenzo-core
    The core scheduler library for Apache Mesos frameworks. 
- fenzo-triggers
    Utility library for setting up triggers based on cron style specification. 
