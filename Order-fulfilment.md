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
<td>Order Shipped</td>
<td>Deliver Order</td>
<td>Deliver</td>
<td>Order Delivered</td>
</tr>
</table>