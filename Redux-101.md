## Overview

### A Learning Metaphor

#### The Feynman Technique<a name="fn-3" href="#fn-3"><sup>[3]</sup></a>

What are two of the most important concepts of teaching / learning?

  1. Being able to break down a concept outside the bounds of technical jargon - if you can explain a concept as you would to a child, the explanation is going to cut to through to the core principles.
   
  2. Association. Connect new concepts with established, concrete ones that you're already familiar with.

#### The Metaphor<a name="fn-1" href="#fn-1"><sup>[1]</sup></a>

* Your hypothetical <u>goal</u>:
    
    Go to the bank to get some money

    Now you can't just go into the bank and walk straight into the vault to get your money, you must follow a due process for withdrawal. You must first go to the cashier and submit the request.

* <u>Action</u> (Intention): `WITHDRAW_MONEY`
    (`setState` :: `action`)

* <u>Store</u> (Bank Vault)

* <u>State</u> (Your Money)

* <u>Reducer</u> (Cashier)
  
#### Principles<a name="fn-1" href="#fn-1"><sup>[1]</sup></a>

  * > Just like the bank vault keeps your money safe in the bank, the state of your application is kept safe by something called a store. So, the store keeps your “money” or state intact.

  * > You go to the bank with an <u>action</u> in mind. If you’re going to get any money from the bank, you’re going to have to go in with some intent or action to withdraw money. If you just walk into the bank and roam about, no one’s going to just give you money. You may even end up being thrown out by security.

  * If you want to update the state of your Redux application, you need to let Redux know about that with an <u>action</u>.

  * While you have an <u>action</u> in mind, it must be conveyed to someone--the Cashier (<u>reducer</u>)--who in turn communicated with the vault(<u>store</u>). This process is called <u>dispatching an action</u>.

### Action<a name="fn-1" href="#fn-1"><sup>[1]</sup></a>

 * Always has a `type` field that describes the action to be performed.
  
 * To change/update the state of a Redux application you dispatch an action (an object describing what happened).

### Dispatch<a name="fn-1" href="#fn-1"><sup>[1]</sup></a>

 * Dispatch just means, "to send off the action to the reducer".

### Reducer<a name="fn-1" href="#fn-1"><sup>[1]</sup></a>

 * The reducer always returns your `new state`. This is because state is read-only (immutable) - in the bank metaphor, you do not have direct access to the vault (ability to change its contents), as access is managed by the cashier (reducer).

 * To update state, <u>actions</u> must be sent (dispatched) to <u>reducers</u> to return `new state`.

## <u>Learning Resources</u>

[1](#fn-1) [Beginning Redux](https://medium.freecodecamp.org/understanding-redux-the-worlds-easiest-guide-to-beginning-redux-c695f45546f6)
   
[2](#fn-2) https://collegeinfogeek.com/feynman-technique/

[3](#fn-3) https://medium.com/taking-note/learning-from-the-feynman-technique-5373014ad230