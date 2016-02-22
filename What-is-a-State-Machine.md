From [wikipedia](https://en.wikipedia.org/wiki/Finite-state_machine), a state machine, is a mathematical model of computation used to design both computer programs and sequential logic circuits. It is conceived as an abstract machine that can be in one of a finite number of states. It can change from one state to another when initiated by a triggering event or condition; this is called a transition.
A state machine can be defined as a set of valid state transitions. These state transitions can be completely defined using a state transition table (see below).
For example, consider the following state machine modelling a turnstile
![](https://upload.wikimedia.org/wikipedia/commons/thumb/9/9e/Turnstile_state_machine_colored.svg/660px-Turnstile_state_machine_colored.svg.png)

(Source: [Wikipedia](https://upload.wikimedia.org/wikipedia/commons/thumb/9/9e/Turnstile_state_machine_colored.svg/660px-Turnstile_state_machine_colored.svg.png))

| Current State | Input | Next State | Output 
| --- | --- | --- | --- |
|Locked | coin | Unlocked |Unlock turnstile so customer can push through
|Locked | push | Locked |None
|Unlocked | coin | Unlocked |None
|Unlocked | push | Locked |When customer has pushed through, lock turnstile
(Source: [Wikipedia](https://en.wikipedia.org/wiki/Finite-state_machine#Example:_coin-operated_turnstile))


On receiving a Push input in the Unlocked state, the state machine transitions its state to Locked. 
A state, thus, represents the current status of the state machine - awaiting an event to execute a transition to the next state machine. A transition is a set of actions that need to be performed when an event is received. For the above example that indicates the physical rotation of the turnstile to bring it to Locked state.