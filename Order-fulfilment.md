Consider a typical order fulfilment process:

[[SM_image.jpg]]


We now show how the above state machine can be modelled using Flux primitives:

<table>

<tr>
<th>Current State</th>
<th>Task</th>
<th>Event raised</th>
<th>Next State</th>
</tr>

<tr>
<td rowspan="2">Order Created</td>
<td rowspan="2">Decide if it's COD/online payment</td>
<td>Process Online payment</td>
<td>Payment Received</td>
</tr>

<tr>
<td>Pack</td>
<td>Order Packed</td>
</tr>

<tr>
<td>Order Packed</td>
<td>Pack order & proceed to shipment</td>
<td>Ship</td>
<td>Order Shipped</td>
</tr>

<tr>
<td>Order Shipped</td>
<td>Deliver Order</td>
<td>Deliver</td>
<td>Order Delivered</td>
</tr>
</table>

Or, alternatively, this is how we can represent the above table in code

        final StateDefinition orderCreated = new StateDefinition(
            "order created", /* Name of the state */
            Collections.<EventDefinition>emptySet(), /* No Dependencies */
            new Task() { /* Task to be executed */
            public Pair<Event, FluxError> execute(Event... events) {
                /* if order is COD */
                return new Pair<Event, FluxError>(new Event("Pack"),null);
                /* if order is for online payment */
                return new Pair<Event, FluxError>(new Event("Process Online Payment"),null);
            }
        });

        final StateDefinition orderPacked = new StateDefinition(
            "order packed" /* Name of the state */,
            /* Depends on the "Pack" event. Pack event can be raised by Order Created OR after Payment Received */
            Collections.singleton(new EventDefinition("Pack")) ,
            new Task() {
                public Pair<Event, FluxError> execute(Event... events) {
                    /* Work related to packing order */
                    return new Pair<Event, FluxError>(new Event("Ship"),null);
                }
            }
        );

        final StateDefinition orderShipped = new StateDefinition(
            "order shipped"/* Name of the state */,
            Collections.singleton(new EventDefinition("Ship")) /* Depends on the "Ship" event */,
            new Task() {
                public Pair<Event, FluxError> execute(Event... events) {
                    return new Pair<Event, FluxError>(new Event("Deliver",null));
                }
            }
        );

        final StateMachineDefinition fulfilment = new StateMachineDefinition("Simple Order Fulfilment", "Fulfilment", /* Description & Name */
            Arrays.asList(orderCreated, orderShipped, orderPacked), /* List of states as defined above */
            "order created");
        
        /* Upon submitting the above StateMachineDefinition to the flux, 
        Flux will co-ordinate the execution of tasks depending on events raised during runtime */