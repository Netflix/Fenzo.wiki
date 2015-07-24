Fenzo regulates autoscaling in two ways:

1. by applying Fenzo’s resource shortfall evaluation to estimate resource needs based on the current task workload
2. by applying a set of rules specific to each autoscaling group that specify the minimum and maximum number of idle hosts to allow and the cooldown period between autoscaling actions in which other such actions are forbidden

# Shortfall Evaluation

It is difficult to anticipate a resource shortfall so that you can ensure there will be enough hosts up and running to be able to accept all of the incoming tasks. Fenzo implements a shortfall evaluator that autoscales a cluster up to respond to new tasks.

You may optionally disable shortfall evaluation by using the `.disableShortfallEvaluation()` builder method when you build your task scheduler (see [[Building Your Scheduler]]). If you do not disable it, it will operate independently from your custom autoscale rules and may initiate autoscale-up actions even within cooldown period of those rules.

# Custom Autoscale Rules

You can set the autoscale rules for your task scheduler when you build it (see [[Building Your Scheduler]]), or afterwards, by means of task scheduler methods. You can also modify the autoscale rules in place on a task scheduler by means of those methods. (However, the only way to disable shortfall evaluation is in the task scheduler builder; you cannot disable shortfall evaluation in an already-established task scheduler.)

To build a task scheduler with custom autoscale rules, call its builder methods as follows:

    myScheduler = new TaskScheduler.Builder()
                                   .withAutoScaleByAttributeName(someAttributeName)
                                   .withAutoScaleDowBalancedByAttributeName(TBD)
                                   .withAutoScalerMapHostnameAttributeName(TBD)
                                   .withAutoScaleRule(someRule)
                                   .withAutoScaleRule(anotherRule)
                                   .setAutoscalerCallback(TBD)
                                   ⋮
                                   .build();

The following table explains the task scheduler builder methods that concern autoscaling.

| **method** | **description** |
|------------|-----------------|
| `.withAutoScaleByAttributeName()` | *TBD* |
| `.withAutoScaleDowBalancedByAttributeName()` | *TBD* |
| `.withAutoScalerMapHostnameAttributeName()` | *TBD* |
| `.withAutoScaleRule()` | *TBD* |
| `.setAutoscalerCallback()` | *TBD: is this responsible for doing the autoscaling, or is it just a notification sort of thing* |