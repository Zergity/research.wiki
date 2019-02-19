# Evictable Account Nonce for State-Machine Blockchain

Apply to:
* Both contract and non-contract accounts.
* New chain, hard-forkable and soft-forkable.
* Any state machine blockchain.

Current properties of **Nonce** to preserve:
1. Replay attack proof.
2. Chainable transactions (a.k.a. send many txs without waiting for the previous ones to be confirmed)

New properties can be archived:
3. Re-creation of evicted accounts.
4. Cross-chain replay attack proof without additional **ChainID** field.
