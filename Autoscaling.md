Fenzo regulates autoscaling in two ways:

1. by applying Fenzo’s resource shortfall evaluation to estimate resource needs based on the current task workload
2. by applying a set of rules specific to each autoscaling group that specify the minimum and maximum number of idle hosts to allow and the cooldown period between autoscaling actions in which other such actions are forbidden

# Shortfall Evaluation

You may optionally disable the first method by using the `.disableShortfallEvaluation()` builder method when you build your task scheduler (see [[Building Your Scheduler]]). If you do not disable it, it will operate independently from the second method and may initiate autoscale-up actions even within the second method’s cooldown period.

# Custom Autoscale Rules