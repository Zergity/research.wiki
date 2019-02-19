# Evictable Account Nonce for Ethererum

### Apply to
* Both contract and non-contract accounts.
* New chain, hard-forkable and soft-forkable.
* Any state machine blockchain.

### Current properties of **Nonce** to preserve
* Replay attack proof (a.k.a. can be used only once)
* Chainable transactions (a.k.a. send many txs without waiting for the previous ones to be confirmed)

### New properties can be archived
* Re-creation of evicted accounts.
* Cross-chain replay attack proof without additional **ChainID** field.

## Proposal
	Nonce = Digest(LastSentTx)

The idea is making the **nonce** changed every time a transaction is confirmed, but depend only on (the digest of) the previous transaction data, so unconfirmed transactions can still be chained together.

## Account Creation and Re-creation
Account creation and re-creation should be handled indifferently since it is impossible or extremely expensive for a node to know that an account is previously evicted or has never been made.

	if account not exist
		Nonce = Digest(FirstReceivedTx)

The idea is, before any transaction is sent from an account, the **nonce** has to be initialized by other historical stateless data, which could be the first received tx digest. This choice is very natural for Ethereum because before performing any transaction an account must either:
* receive some fund so it can pay the tx fee, or
* be created by a contract deploy tx.

So whichever transaction responsible for an account re-/creation, will initialize the new nonce to its digest. Subsequence incoming txs do not change the receiving account nonce, only the first one that creates the state.

### coinbase
One special case of the first received tx is the ``coinbase`` tx, which can be trivially handled by setting the new account nonce to the previous ``block hash``.

### zero-fee sidechain
Sidechains can accept zero-fee transactions, which contract can be called by an external account without any balance. This case can be handled by either:
1. Requiring an account to be created by an existing account sending a zero-amount transaction to it, or
2. Supporting a special ``account creation`` transaction with no side effect and does not require a previous nonce. Much like the ``coinbase`` tx, when this ``account creation`` tx is confirmed, the new nonce will be initialized with the previous ``block hash``. Since this special tx has no side effect (no fund transfered, no contract call), it can be replayed anytime on any chain without any effect on the rightful owner of the account.