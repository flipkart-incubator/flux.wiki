Consider a typical order fulfilment process:

[[order_fulfilment.png]]


We now show how the above state machine can be modelled using Flux primitives:

<table>

<tr>
<th>Current State</th>
<th>Task</th>
<th>Event raised</th>
</tr>

<tr>
<td rowspan="2">Order Created</td>
<td rowspan="2">Decide if it's COD/online payment</td>
<td>Payment Pending</td>
</tr>
<tr>
<td><b>OR</b> Order Confirmed</td>
</tr>

<tr>
<td>Order Packed</td>
<td>Pack order & proceed to shipment</td>
<td>Package Ready</td>
</tr>

<tr>
<td rowspan="2" >Order Shipped</td>
<td rowspan="2"> Route order to final destination.<br> Proceed for final mile delivery</td>
<td>Ready For Delivery</td>
</tr>
<tr>
<td><b>OR</b> Payment Pending</td>
</tr>
</table>

Or, alternatively, this is how we can represent the above table in code
```
final StateDefinition orderCreated = new StateDefinition(
    "order created", /* Name of the state */
    Collections.<EventDefinition>emptySet(), /* No Dependencies */
    new Task() { /* Task to be executed */
        public Pair<Event, FluxError> execute(Event... events) {
        /* if order is COD */
        return new Pair<Event, FluxError>(new Event("Order Confirmed"),null);
        /* if order is for online payment */
        return new Pair<Event, FluxError>(new Event("Payment Pending"),null);
    }
});

final StateDefinition orderPacked = new StateDefinition(
    "order packed" /* Name of the state */,
    /* Depends on the "Order Confirmed" event. The event can be raised by Order Created OR after Payment Received */
    Collections.singleton(new EventDefinition("Order Confirmed")) ,
    new Task() {
        public Pair<Event, FluxError> execute(Event... events) {
            /* Work related to packing order */
            return new Pair<Event, FluxError>(new Event("Package Ready"),null);
        }
    }
);

final StateDefinition orderShipped = new StateDefinition(
    "order shipped"/* Name of the state */,
    Collections.singleton(new EventDefinition("Package Ready")) /* Depends on the "Package Ready" event */,
    new Task() {
        public Pair<Event, FluxError> execute(Event... events) {
            /* if order is COD */
              return new Pair<Event, FluxError>(new Event("Payment Pending",null));
            /* if order is Already paid for */
              return new Pair<Event, FluxError>(new Event("Ready for Delivery",null));  
        }
    }
);

final StateMachineDefinition fulfilment = new StateMachineDefinition(
    "Simple Order Fulfilment", "Fulfilment", /* Description & Name */
    Arrays.asList(orderCreated, orderShipped, orderPacked),
    "order created" /* Start State */);
````
We can begin the execution of the state machine using WorkflowExecutionController

```
workflowExecutionController.init(fulfilment);
```

Once the state machine is initialised, Flux would begin processing the state(s) that do not have any dependencies.

For the example given above, this would be the "order created" state