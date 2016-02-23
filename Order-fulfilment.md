Consider a typical order fulfilment process:

[[SM_image.png]]

To model the above state machine, Flux provides the following primitives

**StateMachine** : This is comprised of a set of states.

**State**: A state depicts a point in time for the user. A state has a Task associated with it that would be executed once the state machine enters that state.

**Task**: A task defines a unit of work that needs to be executed. A task is dependent on zero or more ‘Events’. A task can also raise an event upon successful completion.

**Event**: We model the transition table of an arbitrary state machine by the notion of events. A successful execution of a task can raise an Event. Each raised event can trigger a transition to another state

**Hooks**: Hooks are add-ons that can be used to perform a task upon entry in or exit from a state. They do not raise an event and thus do not alter the flow of transitions of the state machine.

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
<td>Pack COD order</td>
<td>Order Packed</td>
</tr>

<tr>
<td>Order Packed</td>
<td>Pack order & proceed to shipment</td>
<td>Ship</td>
<td>Order Shipped</td>
</tr>

<tr>
<td>Order Packed</td>
<td>Deliver Order</td>
<td>Deliver</td>
<td>Order Delivered</td>
</tr>
</table>