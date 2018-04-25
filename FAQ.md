* [How does Quorum achieve Transaction privacy?](#faq1)
* [How does Quorum achieve consensus on Private Transactions?](#faq2)
* [How does a Voter node vote for a block if that block contains transactions that it is not privy to?](#faq3)
* [Are there any restrictions on the transaction size for private transactions (since they are encrypted)?](#faq4)
* [Can I prevent QuorumChain consensus from continually creating blocks?](#faq5)

### <a name="faq1"></a>How does Quorum achieve Transaction privacy?
Quorum achieves Transaction Privacy by:
 1. Enabling Transaction Senders to mark who the Transaction is private to via the `privateFor` Transaction parameter - essentially creating a so called 'Private Transaction'
 2. Replacing the payload on Private Transactions with a hash of the encrypted payload, such that the original payload is not visible to participants who are not privy to the Transaction
 3. Storing private data off-chain in encrypted form in a separate component called the Transaction Manager, which also distributes that encrypted data to other parties that are privy to the Transaction, and which returns the decrypted payload for parties that are privy to a Private Transaction 

Please see the [[Transaction Processing & Privacy|Transaction Processing]] page for more info.

### <a name="faq2"></a>How does Quorum achieve consensus on Private Transactions?
In standard Ethereum, all nodes process all Transactions, resulting in all nodes having the same state root. However in Quorum, nodes only process those Transactions that they are party to, as well as so called 'public' transactions (which might include reference data or market data contracts for example).  Nodes maintain two Patricia Merkle Tries, one for private state, and one for public state, and so block validation includes a **state** check on the new-to-Quorum 'public state root'. Block validation also includes a check of the 'global Transaction hash', which is a hash of **all** Transactions in a block - private and public. This means that each node is able to validate that it has the same set of Transactions as other nodes.  Since the EVM is provably deterministic through the synchronized public state root, and that the Private Transaction inputs are known to be in sync across nodes (global Transaction Hash), private state synchronization across nodes can be implied.  In addition, Quorum provides an API call, `eth_storageRoot`, that returns the private state hash for a given Transaction at a given block height, that can optionally be called at the application layer to specifically perform an off-chain state validation with a counterparty. 

Please see the [[QuorumChain Consensus|QuorumChain Consensus]] and [[Transaction Processing & Privacy|Transaction Processing]] pages for more info.

### <a name="faq3"></a>How does a Voter node vote for a block if that block contains transactions that it is not privy to?
There is no relationship between a Node's ability to vote for a block and the set of Transactions within that block.  Voter nodes will validate the block (Quorum's block validation is slightly modified from Ethereum block validation, notably it includes a check that the block Maker is allowed to create the block) and once successfully validated, will cast their vote. If they are not privy to any of the 'Private Transactions' within the block, then they will not perform any state validation, as they will simply skip those Transactions.  Please see the [[QuorumChain Consensus|QuorumChain Consensus]] page for more info.

### <a name="faq4"></a>Are there any restrictions on the transaction size for private transactions (since they are encrypted)?
The only restriction is the gas limit on the transaction. Constellation does not have a size limit (although maybe it should be possible to set one). If anything, performing large transactions as private transactions will improve performance because most of the network only sees hash digests. In terms of performance of transferring large data blobs between geographically distributed nodes, it would be equivalent performance to PGP encrypting the file and transferring it over http/https..so very fast. If you are doing sequential transactions then of course you will have to wait for those transfers, but there is no special overhead by the payload being large if you are doing separate/concurrent transactions, subject to network bandwidth limits. Constellation does everything in parallel. 

### <a name="faq5"></a>Can I prevent QuorumChain consensus from continually creating blocks?
Yes you can, for example [this](https://github.com/ConsenSys/QuorumNetworkManager/blob/master/pauseBlockMaking.js) script achieves that.  Note however that QuorumChain deliberately continually creates blocks because it is a fork-allowing consensus mechanism.  As a result, in order to secure the historical chain, blocks are continually added to make it more difficult to tamper with historical data.