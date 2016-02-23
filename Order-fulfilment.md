[[SM_image.png]]

To model the above state machine, Flux provides the following primitives

**StateMachine** : This is comprised of a set of states.

**State**: A state depicts a point in time for the user. A state has a Task associated with it that would be executed once the state machine enters that state.

**Task**: A task defines a unit of work that needs to be executed. A task is dependent on zero or more ‘Events’. A task can also raise an event upon successful completion.

**Event**: We model the transition table of an arbitrary state machine by the notion of events. A successful execution of a task can raise an Event. Each raised event can trigger a transition to another state

**Hooks**: Hooks are add-ons that can be used to perform a task upon entry in or exit from a state. They do not raise an event and thus do not alter the flow of transitions of the state machine.

| Current State | Task | Event Raised | Next State 
| --- | --- | --- | --- |
| Order Created | Decide if its COD/Online Payment | Process Online Payment | Payment Received
| Order Created | Decide if its COD/Online Payment | Pack COD order | Order Packed
| Order Packed | Pack order & proceed to shipment | Ship | Order Shipped
| Order Shipped | Deliver Order | Deliver | Order Delivered
 
<table>

<tr>
<th rowspan="2"> Event </th>
<th colspan="5"> Current State </th>
</tr>

<tr>
<th> Order Created </th>
<th> Payment Received </th>
<th> Order Packed </th>
<th> Order Shipped </th>
<th> Order Delivered </th>
</tr>
<tr>
<td> Payment </td>
<td> Payment Received </td>
<td></td>
<td></td>
<td> Payment Received </td>
<td></td>
</tr>
<tr>
<td> Pack </td>
<td> Order Packed </td>
<td> Order Packed </td>
<td></td>
<td></td>
<td></td>
</tr>
<tr>
<td> Ship </td>
<td></td>
<td></td>
<td> Order Shipped </td>
<td></td>
<td></td>
</tr>
<tr>
<td> Deliver </td>
<td></td>
<td> Order Delivered </td>
<td></td>
<td> Order Delivered </td>
<td></td>
</tr>
</table>