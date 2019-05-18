# Evictable Account Nonce for Ethereum

### Current properties of **Nonce** to preserve
* Replay attack proof (a.k.a. can be used only once)
* Chainable transactions (a.k.a. send many transactions without waiting for the previous ones to be confirmed)

### New properties can be achieved
* Re-creation of evicted accounts.
* Cross-chain and cross-shard replay attack proof without additional **ChainID** or **ShardID** fields.

### Apply to
* Both contract and non-contract accounts.
* New chain, hard-forkable and soft-forkable.
* Any state machine blockchain.

## Nonce Proposal
	if account exists
		Nonce = Digest(PrevNonce|LastSentTx)

The idea is making the **nonce** changed every time a transaction is confirmed, but depend only on (the digest of) the previous transaction data, so unconfirmed transactions can still be chained together. The nonce is then considered *stateless* since each transaction depends only on the previous one, without knowledge of any historical data before that.

## Account Creation and Re-creation
Account creation and re-creation should be handled indifferently since it is impossible or extremely expensive for a node to know that an account is previously evicted or has never been made.

	if account not exist
		Nonce = Digest(FirstReceivedTx)

The idea is, before any transaction is sent from an account, the **nonce** has to be initialized by other historical stateless data, which could be the first received transaction digest. This choice is very natural for Ethereum because before performing any transaction an account must either:
* receive some fund so it can pay the transaction fee, or
* be created by a contract deploy transaction.

So whichever transaction responsible for an account re-/creation, will initialize the new nonce to its digest. Subsequence incoming transactions do not change the receiving account nonce, only the first one that creates the state.

### coinbase
One special case of the first received transaction is the ``coinbase`` transaction, which can be trivially handled by setting the new account nonce to ``Digest(PrevBlockHash|Address)``.

### zero-fee sidechain
Sidechains can accept zero-fee transactions, which contract can be called by an external account without any balance. This case can be handled by either:
1. Requiring an account to be created by an existing account sending a zero-amount transaction to it, or
2. Supporting a special ``account creation`` transaction with no side effect and does not require a previous nonce. Much like the ``coinbase`` transaction, when this ``account creation`` transaction is confirmed, the new nonce will be initialized with ``Digest(PrevBlockHash|Address)``. Since this special transaction has no side effect (no fund transfer, no contract call), it can be replayed anytime on any chain without affecting the rightful owner of the account. Technically, this transaction can be defined by the protocol as a send-zero-to-self transaction, with 0 nonce and empty data.

## Account Eviction
Account state can now be evicted and completely removed from the state trie when it reaches zero or (consensus-defined) dust balance. The account can be re-created anytime by the user, with the new valid **nonce** without knowledge of any historical state.

Evicting and recovering contract accounts take additional design change, which I will soon address in another research page.

## Elimination of Chain and Shard ID
With this **nonce** design, all transactions of the network will be *cryptographically linked together back to the genesis hash*. No two sidechains will ever be the same without the same genesis and the complete replication of every single transaction. This prevents the signed transaction to be replayed on other chains/shards without including the target chain/shard IDs in the message.

## Nonce Digest Size
Blockchain data digest is usually a 32 bytes hash to uniquely identify the data. With only 8 bytes of legacy **nonce**, it's expected to have much more collision. But the fact that this **nonce** is tied to its account, it only needs to be unique for each account, even across all sidechains and shards. So the legacy 8 bytes **nonce** will be more than enough to prevent any transaction digest collision for each account.