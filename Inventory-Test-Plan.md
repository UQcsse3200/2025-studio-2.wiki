# Overview

The `InventoryComponent` needs to be tested to ensure counts, presence checks, stacking, usage, and removals behave as intended. JUnit assertions form the primary oracle. The plan below summarises what has been verified and what remains to be added.

Since control flow in `InventoryComponent` is mostly linear with clear state transitions, representative paths cover construction, adding items (single and bulk), querying state, using items (single and bulk), removing items entirely, and verifying independence between different item IDs. The test plan for each method and behaviour is shown below.

### Construction

Verified that a new inventory starts empty. Observed via JUnit that `getTotalItemCount()` returns `0`, `hasItem("pink-key")` is `false`, and `getItemCount("pink-key")` is `0`.

### addItems / addItem (stacking and totals)

Validated that `addItems` increases counts and totals correctly for multiple IDs. For example, adding 3 of `pink-key` and 2 of `purple-key` yields item counts 3 and 2 respectively and a total count of 5. Confirmed stacking of the same ID across multiple calls including a mix of `addItems` and `addItem`, resulting in `pink-key` reaching a count of 6 and total inventory count of 8. Confirmed independence when stacking different IDs by checking that each item’s count reflects only its own additions. Tested `addItems("pink-key", 0)` and observed that zero-additions do not create presence; `getItemCount("pink-key")` remains `0` and `hasItem("pink-key")` remains `false`.

### hasItem / getItemCount (queries)

Established that presence checks and counts accurately reflect mutations. After additions, `hasItem("pink-key")` and `hasItem("purple-key")` both return `true`. For absent IDs, queries continue to return `false` and `0` resppectively. These tests confirm query consistency and that reads do not introduce spurious state.

### removeItem (remove-all semantics)

Confirmed that `removeItem` clears all instances of a specific item ID. After bulk setup, removing `pink-key` and `purple-key` results in both counts becoming `0` and the total count dropping accordingly (from 20 to 10 in the provided setup), demonstrating full removal semantics and correct recomputation of totals.

### useItem / useItems (decrement and boundaries)

Verified that `useItem` decrements exactly one instance when present. For `purple-key` initially at 3, a single `useItem` reduces the count to 2. Confirmed that only the selected item is decremented, leaving other items (e.g., `red-key` at 8) unchanged and keeping the total in sync (20 after one decrement in the provided setup). Exercised `useItems` to decrement multiple instances in one call; for `pink-key` at 8, using 5 reduces the count to 3 while leaving `purple-key` at 3, confirming multi-decrement behaviour and item independence. Also exercised attempts to use items that are absent; using 12 of `pink-key` or 2 of `heart` or 5 of `red-key` when not present leaves totals unchanged, counts at `0`, and `hasItem` as `false`, confirming no negative counts or unintended creation.

### Totals and independence

Across all mutations, confirmed that `getTotalItemCount()` is the sum of individual item counts and updates correctly after adds, uses, and removals. Verified independence between item IDs by mutating one and observing no cross-effects on others.

## Observation Notes

Used JUnit assertions as the primary oracle for correctness and invariants. Logging may be used to trace method calls and confirm absence of unexpected branches during add/use/remove operations. If UI/HUD exists in future, manual observation can confirm that visible counts reflect the internal state after each operation, but core correvtness is already covered by unit tests.

## Pending / Future Tests

Negative or invalid inputs (e.g., negative quantities, null or blank IDs) have not been asserted in these tests; behaviour should be specified and validated (reject, throw, or no-op) to lock down the contract. If serialization or event emission exists for inventory changes, additional tests should confirm event payloads and that serialization round-trips preserve counts. If a `clear()` method is available, a test should confirm all counts reset to zero and presence is cleared.
