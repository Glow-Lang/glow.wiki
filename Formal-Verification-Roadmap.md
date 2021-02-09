### High-level properties original to Glow
- [ ] *Non-negativity*: Amounts of assets in any account or sub-account are always non-negative.
- [ ] *Linearity*: Assets cannot be created or destroyed or duplicated or divided,
  only added via explicit deposits, removed via explicit deposits or transferred between accounts.
- [ ] *Balance*: The amount in sub-accounts of an interaction at the end of the interaction is 0.
- [ ] *Optimality*: Within the participants' respective explicit economic hypotheses, a/the optimal strategy for each participant is to keep executing his program.
- [ ] *Non-loss*: Within the participant's explicit economic hypotheses, whatever the actions of other participants, each participant's wallet will keep its value, except for the payment of transaction fees, which is bounded in gas.
- [ ] *Programmer-defined*: The programmer may specify additional application-dependent invariants of his own to the interaction.

### Low-level properties like competition
- [ ] No arithmetic overflow / underflow.
- [ ] No gas attack wherein someone can prevent completion of some actions.
- [ ] No gas attack wherein someone can increase gas costs for others.
- [ ] Verify high-level state machine semantics is preserved at the low-level (Full abstraction?).
- [ ] Verify that interactions always terminate.
- [ ] Verify that libraries can't be deleted.
- [ ] Prevent cyclic dependencies between transactions.
- [ ] Prevent bad behavior from reentrancy.
- [ ] Ensure that transactions are guarded by the proper access control
- [ ] Atomicity of compound transactions
- [ ] Balance preservation
- [ ] Liquidity: you can always take your money away.
- [ ] Fairness: all contract participants have the opportunity to participate
- [ ] Cheat-resistance
- [ ] Stability of a stable checking. Not resistant to someone who can predict future fluctuations.

### Low-level properties better than competition
- [ ] Compute worst case execution times, gas expenses.
- [ ] Compute maximum allowed parameter sizes.
