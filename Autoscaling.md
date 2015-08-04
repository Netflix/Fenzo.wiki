You can tell Fenzo how, and under what conditions, it should scale the number of available hosts up or down. This page explains these autoscaling options.

**Contents:**

1. [Introduction](#introduction)
2. [Shortfall Evaluation](#shortfall-evaluation)
3. [Custom Autoscale Rules](#custom-autoscale-rules)
    1. [Creating an Autoscale Rule](#creating-an-autoscale-rule)
    2. [Defining Your Autoscale Groups](#defining-your-autoscale-groups)
    3. [Adding Rules to Your Task Scheduler at Build Time](#adding-rules-to-your-task-scheduler-at-build-time)
    4. [Adding or Changing Your Autoscale Rules at Run Time](#adding-or-changing-your-autoscale-rules-at-run-time)
4. [Additional Autoscaler Build-Time Options](#additional-autoscaler-build-time-options)

# Introduction

Fenzo regulates autoscaling in two ways:

1. by applying Fenzo’s resource shortfall evaluation to estimate resource needs based on the current task workload
2. by defining a set of autoscaling groups and then applying a set of rules, each specific to one such group, that specify the minimum and maximum number of idle hosts to allow and the cooldown period between autoscaling actions in which other such actions are forbidden

You may instruct Fenzo to use either or both of these methods.

*TBD: is there actually any situation in which you wouldn't define autoscale rules but would use the shortfall evaluator? If so, how would groups scale down?*

# Shortfall Evaluation

It is difficult to anticipate a resource shortfall so that you can ensure there will be enough hosts up and running to be able to accept all of the incoming tasks. Fenzo implements a shortfall evaluator that autoscales a cluster up to respond to new tasks.

You may optionally disable shortfall evaluation by using the `.disableShortfallEvaluation()` builder method when you build your task scheduler (see [[Building Your Scheduler]]). If you do not disable it, it will operate independently from your custom autoscale rules and may initiate autoscale-up actions even within the cooldown period of those rules.

# Custom Autoscale Rules

You can set the autoscale rules for your task scheduler when you build it (see [[Building Your Scheduler]]), or afterwards, by means of task scheduler methods. You can also modify the autoscale rules in place on a task scheduler by means of those methods. (However, the only way to disable shortfall evaluation is in the task scheduler builder; you cannot disable shortfall evaluation in an already-established task scheduler.)

## Creating an Autoscale Rule

You define an autoscale rule by means of an object that implements the <code>[AutoScaleRule](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/AutoScaleRule.html)</code> interface. This interface consists of the following five methods:

| **method**                   | **returns** | **description** |
|------------------------------|-------------|-----------------|
| `getCoolDownSecs()`          | `long`      | *TBD: Does this regulate how often _this rule_ can cause a scale operation in _this group_, or how often a scale operation can be triggered by _any rule_ in _this group_, or by _this rule_ in _any group_, or by _any rule_ in _any group_?* |
| `getMaxIdleHostsToKeep()`    | `int`       | Return the maximum number of hosts in this autoscale group that Fenzo is to keep in idle readiness before it begins to scale down. |
| `getMinIdleHostsToKeep()`    | `int`       | Return the minimum number of hosts in this autoscale group that Fenzo is to keep in idle readiness before it begins to scale up. |
| `getRuleName()`              | `String`    | Return the value of the host attribute that defines this autoscale group, the attribute you set when you built your task scheduler by means of its builder&#8217;s `withAutoScaleByAttributeName()` method (see below). This name will be available to your autoscale callback by means of its <code>[AutoScaleAction](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/AutoScaleAction.html)</code>-implementing parameter. |
| `idleMachineTooSmall(lease)` | `boolean`   | This method is passed a <code>[VirtualMachineLease](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/VirtualMachineLease.html)</code> object that describes an unused host. Return `true` if that host has sufficient resources to be considered an idle but potentially-useful host; return `false` if that host will not be sufficient for the tasks assigned to this autoscale group and therefore should not be considered as one of the idle hosts. |

## Defining Your Autoscale Groups

Typically, you want to autoscale different sorts of hosts in different ways. To do this, you divide hosts into groups and apply different autoscale rules to each group. To define a group, you must identify (or create) a host attribute that uniquely defines which hosts belong to which group, so that every host in a particular group has the same value for that attribute, and no host in any other group has that value for that attribute. That is to say, every host must belong to a single group.

You always define your autoscale groups when you build your task scheduler, by means of its builder methods, like this:

    myScheduler = new TaskScheduler.Builder()
                                   .withAutoScaleByAttributeName(someAttributeName)
                                   ⋮
                                   .build();

## Adding Rules to Your Task Scheduler at Build Time

To build a task scheduler with custom autoscale rules, call its `withAutoScaleRule()` builder method. Pass this method an object that implements the `AutoScaleRule` interface that describes an autoscale rule. The Fenzo autoscaler will apply this rule to the hosts in the group to which it applies. You define which rule applies to which group of hosts by means of the rule&#8217;s `getRuleName()` method, which returns the value of the host attribute you defined with `.withAutoScaleByAttributeName()` for all hosts in the group the rule applies to.

You add this method in the builder chain as follows:

    myScheduler = new TaskScheduler.Builder()
                                   .withAutoScaleByAttributeName(someAttributeName)
                                   .withAutoScaleRule(ruleForAutoscaleGroup1)
                                   .withAutoScaleRule(ruleForAutoscaleGroup2)
                                   ⋮
                                   .build();

## Adding or Changing Your Autoscale Rules at Run Time

The following `TaskScheduler` methods allow you to add or change the autoscale rules in force on an already-built task scheduler:

| **method**                    | **description** |
|-------------------------------|----------------|
| `getAutoScaleRules()`         | This method returns a Collection of all of the `AutoScaleRule` objects that represent the currently-active autoscale rules in Fenzo. |
| `addOrReplaceAutoScaleRule()` | Add a rule to a particular autoscale group. This method will overwrite any rule that previously applied to that group. |
| `removeAutoScaleRule()`       | Remove the rule that applies to a particular autoscale group. |
| `setAutoscalerCallback()`     | Change the callback routine you established at build time, or add a callback routine if you did not do so at build time. Fenzo calls this routine each time it performs a scale up or scale down action, and indicates to the callback what rule prompted the action. |

*TBD: what happens if an autoscale group does not have any rule that applies to it?*

# Additional Autoscaler Build-Time Options

You can modify Fenzo&#8217;s autoscaling process with some additional build-time methods:

    myScheduler = new TaskScheduler.Builder()
                                   .withAutoScaleByAttributeName(someAttributeName)
                                   .withAutoScaleDownBalancedByAttributeName(someAttributeName) // optional
                                   .withAutoScalerMapHostnameAttributeName(TBD)                 // optional
                                   .withAutoscalerCallback(TBD)                                 // optional ?TBD
                                   ⋮
                                   .build();

The following table explains these methods:

| **method** | **description** |
|------------|-----------------|
| `.withAutoScaleDownBalancedByAttributeName()` | Call this method to tell the autoscaler to try to maintain a balance of host varieties when it scales down a cluster. Pass the method a host attribute, and the autoscaler will attempt to scale down in such a way as to maintain a similar number of hosts with each value for that attribute. |
| `.withAutoScalerMapHostnameAttributeName()` | In some circumstances (for instance with Amazon Web Services), the host name is not the correct identifier for the host in the context of an autoscaling action (for instance, in AWS, you need the EC2 instance identifier). If this is the case for your system, you need to implement a function that maps the host name to the identifier for the host in an autoscaling context so that Fenzo can perform autoscaling properly. You provide this function to the task manager by means of this builder method. |
| `.withAutoScalerCallback()` | *TBD: this method is responsible for doing the scaling; it should probably be described in its own section. The UP action must create/start new VMs; the DOWN action must remove/terminate the VMs given as callback params* |