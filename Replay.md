Flux supports replaying from any state in the workflow. Consider a scenario of Order fulfilment.

[[replay.jpg]]

Say order is created, approved and while dispatching you have encountered some issue, and want to do rerun from created or approved state, you can do it with Flux. Flux provides constructs to replay from a particular state.