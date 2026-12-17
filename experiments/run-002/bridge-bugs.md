## DDCLI loot action boundary metadata mismatch

**Status:** Reproduced twice; progress continued and rewards were received.

At story `post_combat_loot` boundaries, `available_actions` advertised `take_item` with `consumes_boundary: false`. Taking the sole loot item nevertheless returned directly to `stagecoach_ready` and closed the loot boundary.

- Sequence 87–88: `take_item` on slot 0, `spring_water` x3. Returned to `stagecoach_ready`; the resulting equipment/inventory state showed the water.
- Sequence 96–98: `take_item` on slot 0, `food_2` x2. Returned to `stagecoach_ready`; inventory confirmed the food at slot 13.

The item results were successful, so the commands were not retried. The mismatch is limited to the boundary-consumption metadata versus the observed transition; the available evidence does not establish whether automatic closure after the final item is intended.

## Store READY becomes stale without gameplay change; no fresh boundary available

**Status:** Observed once during RUN-002; blocks safe store action.

At sequence 548, `enter_node` returned a fresh READY for `frontend_state: store` with purchase slots and `leave` available. A read-only `store_state` query produced a `store_state` observation at sequence 549 but no READY. `ddcli_state` was rejected at sequence 550 with `no stable decision boundary is available`; a later request was rejected again at sequence 551. No gameplay action occurred after the sequence-548 READY. `ddcli_status` continued to report `frontend_state: store`, while `snapshot_sequence` remained 548 and `snapshot_stale: true`.

The stale READY's actions were not used. Store contents and prices are visible, but DDCLI did not provide a fresh decision boundary after the state queries. No purchase or leave command was sent.

## Final Brain Locks action timed out; result reconciled from events

**Status:** Observed once during RUN-002; action completed and expedition ended.

At READY sequence 1225, Boudica's `hel_wicked_hack_u` on the 5-HP Melee Lock was sent once. The command response timed out (`command_outcome_unknown`, latest sequence 1266), so it was not repeated. Events 1226–1227 confirmed the attack killed Melee Lock. Subsequent events recorded deaths of Sarmenti and Paracelsa, then a lethal Blight tick on Boudica. A fresh `ddcli_state` at sequence 1267 confirmed `frontend_state: expedition_results`, `outcome: party_dead`, `snapshot_stale: false`.

This is a single observed transport timeout, not yet reproduced. The event history and terminal state were sufficient to reconcile the outcome without retrying the gameplay action.
