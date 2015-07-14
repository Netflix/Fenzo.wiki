A sample framework is provided in <code>com.netflix.fenzo.samples.SampleFramework</code> Java class. 

First, build Fenzo's TaskScheduler object:

    scheduler = new TaskScheduler.Builder()
                .withLeaseOfferExpirySecs(1000000000)
                .withLeaseRejectAction(new Action1<VirtualMachineLease>() {
                    @Override
                    public void call(VirtualMachineLease lease) {
                        System.out.println("Declining offer on " + lease.hostname());
                        ref.get().declineOffer(lease.getOffer().getId());
                    }
                })
                .build();

As shown in the sample framework, collect resource offers from Mesos into a queue, say, <code>leaseQueue</code>. Also, say the pending tasks are available in <code>taskQueue</code>. Then, the framework would schedule currently pending tasks this way:

    leasesQueue.drainTo(newLeases);
    taskQueue.drainTo(pendingTasks);
    SchedulingResult schedulingResult = scheduler.scheduleOnce(pendingTasks, newLeases);

The resulting object, <code>schedulingResult</code> contains a map of task assignment results, among other information about the schedule run. The assignment map can be used to then launch the assigned tasks. 

    Map<String,VMAssignmentResult> resultMap = schedulingResult.getResultMap();
    if(!resultMap.isEmpty()) {
      for(VMAssignmentResult result: resultMap.values()) {
        List<VirtualMachineLease> leasesUsed = result.getLeasesUsed();
        List<Protos.TaskInfo> taskInfos = new ArrayList<>();
        StringBuilder stringBuilder = new StringBuilder("Launching on VM " + leasesUsed.get(0).hostname() + " tasks ");
        for(TaskAssignmentResult t: result.getTasksAssigned()) {
          stringBuilder.append(t.getTaskId()).append(", ");
          taskInfos.add(getTaskInfo(leasesUsed, t.getTaskId()));
          // signal here that the pending task is now moved on to launched state
          // inform scheduler that this task assignment is committed
          scheduler.getTaskAssigner().call(t.getRequest(), leasesUsed.get(0).hostname());
        }
        List<Protos.OfferID> offerIDs = new ArrayList<>();
        for(VirtualMachineLease l: leasesUsed)
          offerIDs.add(l.getOffer().getId());
        System.out.println(stringBuilder.toString());
        mesosSchedulerDriver.launchTasks(offerIDs, taskInfos);
      }
    }

## Using Fitness Calculators

You can use built in fitness calculators to achieve bin packing, for example. 

    scheduler = new TaskScheduler.Builder()
        ...
        .withFitnessCalculator(BinPackingFitnessCalculators.cpuMemBinPacker)
        ...

Or, you can define a custom fitness calculator class that implements the <code>VMTaskFitnessCalculator</code> interface. 