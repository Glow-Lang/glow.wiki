# Some Simple DApps Written in *Glow*


[**Asset Swap**](https://gitlab.com/mukn/glow/-/blob/master/dapps/asset_swap.glow)

In this example, a function swap is defined that exchanges two baskets of assets between two participants. It can be called with an expression: 

swap(alice, {ETH: 10}, bob, {DAI: 2084}) 

The execution model is that the first participant, Alice, will deposit her basket into the escrow for the current interaction. Then the second participant will deposit his basket. Finally they will each withdraw the other basket. When compiling, Glow will automatically divide this interaction into two transactions:
The first transaction is the deposit by participant A. The transaction must end there, because the next action is done by the other participant.
The second is the deposit by participant B followed by both withdrawals. The withdrawals are done by the consensus and therefore do not depend on a change of participant.
To protect the first participant, in case the second one fails to deposit his basket, a timeout will automatically be added, that allows them to withdraw the basket they have deposited into the interaction. These automatically added timeouts ensure that the interaction is either completed or aborted, but not stuck forever waiting.

So far, Glow only directly supports swaps between assets on a same blockchain, and wrappers have to be used to trade assets on other blockchains.


[**Crowdfunding**](https://gitlab.com/mukn/glow/-/blob/master/dapps/crowdfunding.glow)

This application illustrates several principles not in the previous application:
Defining an algebraic data type to encode a choice of actions taken in the DApp.
A choice {} between several actions, by potentially different participants.
Opening the contract to anyone with ForAllParticipant.
Explicit timeout handling by comparing currentTime() to a deadline.
Recursion with let rec.


[**Closing**](https://gitlab.com/mukn/glow/-/blob/master/dapps/buy_sig.glow):  Check the [tutorial](https://gitlab.com/mukn/glow/-/blob/master/dapps/buy_sig.md)

