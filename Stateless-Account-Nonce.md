# Evictable Account Nonce for Ethererum

### Apply to
* Both contract and non-contract accounts.
* New chain, hard-forkable and soft-forkable.
* Any state machine blockchain.

### Current properties of **Nonce** to preserve
* Replay attack proof.
* Chainable transactions (a.k.a. send many txs without waiting for the previous ones to be confirmed)

### New properties can be archived
* Re-creation of evicted accounts.
* Cross-chain replay attack proof without additional **ChainID** field.

## Proposal
    if the account have no state (never created or evicted)
        Nonce = Digest(RecentBlock)
    otherwise
        Nonce = Digest(LastTransaction)
