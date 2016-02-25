**Dynamic Looping (Fork and Join):** Consider a warehousing use case where a big bag of weight W needs to be broken into small bags of weight less than or equal to w.  Each of these bags need to be scheduled to be packaged and shipped.

Any one writing a program would try to execute the following steps

1. Split the Items in the bag into a list of small bags L
2. for every Item in L

   2` -> (
    * a.create a new Bag
    * b.pack it
    * c.ship it)
   

3. Publish bags list information.
                            
In the above scenario number of creation,pick and pack constructs that need to be formed are available only during runtime assuming that the W, w and list of items are variables. Flux supports this out of the box.

In the above example the 2nd step in itself can be modelled as a different workflow. If it is modelled as a different workflow flux will provide constructs to aggregate the results of all the workflow instances generated as a part of 2nd step for it be available in 3rd step.

The following diagram illustrates the above scenario. Please note that the following diagram does not show case any architectural constructs like a queue or DB.

[[fork-join.jpg]]


Or, alternatively, we can write code using Flux primitives as follows

```
public void createBagProcessorMachine() {
  final StateMachineDefinition bagProcessingMachine =
    new StateMachineDefinition("BagProcessor","BagProcessor",Collections.emptyList(),"split bags");
  final StateDefinition splitState = new StateDefinition(
      "split bags",
      Collections.<EventDefinition>emptySet(),
      new SplitBagTask()
      );
  final StateDefinition processBags = new StateDefinition(
      "process bags",
      Collections.singleton(new EventDefinition("bags split")),
      new ProcessBagsTask()
      );
  bagProcessingMachine.addStateDefinition(splitState);
  bagProcessingMachine.addStateDefinition(processBags);
}

class SplitBagTask implements Task {
  public Pair<Event, FluxError> execute(Event... events) {
    List<SmallBag> smallBagList;
    /* Populate smallBagList */
    return new Pair<>(new Event("bags split", asJson(smallBagList)), null);
  }
}

class ProcessBagsTask implements Task {
  public Pair<Event, FluxError> execute(Event... events) {
    /* Retrieve smallBagList from event data */
    List<SmallBag> smallBagList = fromJson(events[0].getEventData());
    List<Event> eventList = new ArrayList<>();
    for (int i = 0; i < smallBagList.size(); i++) {
      FluxContext.retrieveStateMachine().addStateDefinition(new StateDefinition(
            "processBag" + i,
            Collections.singleton(new EventDefinition("processBag" + i)),
            new ProcessBagsTask()
            ));
      eventList.add(new Event("processBag" + i, asJson(smallBagList.get(i))));
    }
    Set<EventDefinition> endStateDependencies = formEndStateDependencies("done_processBag", eventList.size());
    FluxContext.retrieveStateMachine().addStateDefinition(new StateDefinition(
          "end state",
          endStateDependencies,
          new MarkCompleteTask()
          ));
    return new Pair<>(new Event("forkEvent", asJson(eventList)));
    /* The forkEvent will be processed by flux. The eventList will be unpacked and processed */
  }
}

class ProcessSmallBagTask implements Task {
  public Pair<Event, FluxError> execute(Event... events) {
    /* Actual Task of create + pack + ship */
    String eventName = events[0].getName();
    return new Pair<>(new Event("done_"+eventName), null);
  }
}

class MarkCompleteTask implements Task {
  public Pair<Event, FluxError> execute(Event... events) {
    /* Mark completion */
    return null;
  }
}

public Set<EventDefinition> formEndStateDependencies(String eventNamePrefix, int numberOfEventDefinitions) {
  Set<EventDefinition> dependencies = new HashSet<>();
  for (int i = 0 ; i < numberOfEventDefinitions ; i++ ) {
    dependencies.add(new EventDefinition(eventNamePrefix+i));
   }
   return dependencies;
}
```
*Note*: The above example assumes a FluxContext. We're working on a DSL that would provide a way to write the same example without the client having a knowledge of FluxContext