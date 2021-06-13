There are language *design* tasks that we are confronting in the near term. Or maybe there should be a wiki category `Design` or `Design Challenge` where each of the below has its own page?

## Choice
Designing how best to express `choice` where one of many different kinds
of events can happen, sent by one of many kinds of participants?

Here are a few possibilities:
- Imperative style: `switch (getEvent()) { ... }`
- Pattern matching style: `choice { | eventPattern1 => ... | eventPattern2 => ...}`
- `choice (eventPattern) { ... }`
- something else entirely.

What would the pattern language be?
- Can we make patterns symmetrical with the `publish!` and `deposit!` actions?
  Maybe we need to refactor the language to achieve symmetry?
- How do we ensure that the patterns are easily structurally discriminated between?
  Do we require the user to define and use a nominal sum type,
  or do we automatically generate a (extensible?) structural sum type?
  Do we put the structural discrimination *in* the pattern,
  or *out* of it (e.g. automatically add a implicit number so the user tells which pattern he chose)?
  In the latter case, how do express an explicit choice in the client-specific user interface?

## Interaction annotations

How do we express the fact that some arguments, e.g. participants and assets,
are treated specially by the compiler's code generator and logic model generator?

- Right now, we have a single annotation on the function definition,
 but it gets more and more parameters that grow more complex as we add features:
 `@interaction({participants: [Buyer, Seller], assets: [Price]) let Closing = (Buyer, Seller, Price) =>`
- We could instead have one annotation on the function definition per parameter,
 and that might make things maybe simpler, e.g.:
 `@participant(Buyer) @participant(Seller) @asset(price) let Closing = (Buyer, Seller, Price) =>`
- Or we could instead annotate the individual arguments of the function:
 `let Closing = (@participant Buyer, @participant Seller, @asset Price) =>`
- Or we could instead annotate the types of the arguments of the function:
 `let Closing = (Buyer : @participant Address, Seller : @participant Address, Price : @asset Asset) =>`
- Or we could have special magic types for participants:
 `let Closing = (Buyer : Participant, Seller : Participant, Price : Asset) =>`

Whichever way we define interactions, what is the syntax for *calling* them?
Do we use annotations, too?

How do we distinguish between the open and closed cases?
How do we quantify over a participant in the open case?
What if, in an open interaction, there are many participants who entered with a given role,
e.g. many bidders in a sealed auction?
How do we express guards on participants, e.g.
"must have participated in that other interaction",
"must be registered as having done their KYC", etc.?

## Shared State
Some interactions require shared state between many sub-interactions,
each represented by its own UTXO on Cardano or Nervos,
and/or contract cell on Ethereum or Tezos.

How do we express shared state?
- The imperative way, as in Solidity, is possible, but it's also
  what I'm trying to avoid and improve upon.
- I want a pure linear approach that matches the UTXO model.
  I like that in Nervos they distinguish between inputs,
  that are consumed and "dependencies" (or deps), that aren't;
  see also mutable vs immutable references in Rust.

## VM-level persistence

I believe we want to define a VM that we will use for both consensus-side and client-side software.
Or rather, the two will have a common core, plus specific extensions for capabilities present
in one but not the other (e.g. clients can use off-chain communication, sign, etc.;
only the consensus can do withdrawal transfers).

Ideally, the consensus algorithm for the state channel support will itself be
a reflective implementation of the VM in terms of expressed
in terms of a lower-level implementation of the VM
that uses a mix of off-chain communication plus direct-style consensus.

Also, we will implement the client-side VM interpreter in such a way that
we persist continuations and any external communication uses 2 phase commit
so you can't send anything before the continuation that sends is committed.
Then, we will implement a subset of Scheme and/or a superset of Glow on top of that VM.
We could call that persistent Scheme `gloss`.

We need to provide a guarantee that continuations as persisted in the database
they will keep working as Gambit, Gerbil and *Glow* are upgraded.
This means we probably can't rely on Gambit's builtin VM frame capture and migration.

## Incentives
How do we deal with an event that multiple people may send, but
only a few may be interested to actually send?

Consider the closing of an auction, possibly a multiple-item auction with multiple winners.
The seller and the top bidder(s) are the only parties left, so it's a closed interaction.
Any of them are (or should be) interested in doing the final transfer.
How do we align incentives in posting such a transaction?

We could somehow reward whoever posts the transaction to compensate for their gas fees.
But if the reward is too high, there's race to post, with high fees.
If the reward is too low, there's a chicken game, with high delays.
If the reward is made proportional to the actual fee, a participant who colludes with a miner
will vastly overpay.
If the reward is made proportional to some fee estimation, then the chances that things will go wrong
increase with volatility, which increases as interactions grow longer,
even worse when they are indefinite open interactions.
Furthermore, in any case where it is not clear who has duty to post,
the uncertainty as to who will post and be rewarded or punished (depending on reward vs gas costs)
itself increases the a priori economic transaction costs.
For all the reasons, it's better if we always break the symmetry and assign
the duty to post to some specific participant, whether statically determined by their role
and/or dynamically determined by some PRNG (e.g. the latest block hash),
and punish them based on collateral if they fail.

What do we do if there were more than two participants there?
Do we pick some arbitrary order between participants, so that if one times out,
there is a clear "next" participant?
If there are lots of participants (tens? hundreds?),
plus a timeout long enough to let them survive targeted DoS attacks
(days? hours only with sufficient redundancy?),
this can lead to very long timeouts.
In this case, do we then allow anyone in a hurry to short-circuit someone else's turn
and post the damn transaction?
But then not punish the one whose turn it would have been?
But then force the short-circuiter out of the rest of the interaction?

Whichever way the symmetry is broken, some participants may end up with the duty to
pay a lot of gas for transactions that benefit others, and may legitimately
ask the others to pay him some fee to compensate as part of the interaction.
In a short closed interaction, the fee schedule (that may depend on future dynamic behavior)
can all be negotiated offchain, together with timeouts, and then be enforced by contract.
Or on more complex contracts can there be some dynamic on-chain auction for who's next?
Can we automatically generate the software to negotiate the collaterals, timeouts, etc.?
Can we then use economic modelling to automatically play this negotiation auction game
based on expectations for gas costs?

There are issues here in language design and implementation,
in economic mechanism design and modelling, etc.