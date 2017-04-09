THIS IS A DRAFT!!!1!

### Definitions and Background

* The **state** is the set of "current" information that Ethereum nodes need to keep track of, that might influence the results of future transactions and code execution. In Ethereum, the state includes: (i) account balances, (ii) contract storage, (iii) contract code, (iv) various auxiliary information such as nonces, and (v) the last 256 blocks (as these can be accesses using the BLOCKHASH opcode).
* The **history** is the set of blocks that are already in the blockchain, including the transactions and receipts that are inside of them.
* FACT: the current state is a deterministic function of the genesis state (the starting state of the whole system) and the history.
* More formally, the state is composed of a set of **account** objects, where each account object contains four parts: (i) a nonce, (ii) a balance (ie. how much ether that account hash), (iii) the account's code, possibly empty, and (iv) the trie root of the account's storage. Account objects themselves are stored in a trie, and the root of the trie is stored in the block header of each block. For more information on "tries" (also called Patricia trees), see [here](https://easythereentropy.wordpress.com/2014/06/04/understanding-the-ethereum-trie/), [here](https://github.com/ethereum/wiki/wiki/Patricia-Tree) and [here](https://blog.ethereum.org/2015/11/15/merkling-in-ethereum/). The account's storage is itself a trie, representing a mapping of 32-byte keys to 32-byte values; this is used in contracts to store persistent variables.
* One can approximately calculate the total size of storage as follows: `sum([69 + log_256(acct.nonce) + log_256(acct.balance) + len(acct.code) + 64 * acct.number_of_storage_keys for acct in state])`. The 69 byte base value reflects the need to store a code hash and a storage tree root as well as a few bytes of formatting information; the 64 bytes per storage key represent the need to store the key and the value. In general, one can expect the nonce of an account to be below 16 million, and the balance below 2**80, so the expression can be simplified as `sum([82 + len(acct.code) + 64 * acct.number_of_storage_keys for acct in state])`.
* The above numbers are an understatement, because one must also store intermediate hashes for the state trie. The approximation that was used in computing gas costs for storage-filling EVM operations is: `sum([128 + len(acct.code) + 80 * acct.number_of_storage_keys for acct in state])`. 
* **Gas** is a unit that measures how much "load" any operation inside of Ethereum imposes on the network. Every operation has a "gas cost" that reflects a measurement of the total load, including bandwidth, computation, storage, space in the log bloom filter and various other costs. For example, the ADD opcode has a gas cost of 3, the SLOAD opcode (load a value from a contract's own storage) has a gas cost of 200, the EXP opcode has a gas cost of 50 plus 50 per byte in the exponent, and so forth. There is a limit that each block can only process a maximum of 4 million gas (this can be viewed as the counterpart to the block size limit in bitcoin) though it is expected that this limit will be continuously increased over time. See [here](https://docs.google.com/spreadsheets/d/1m89CVujrQe5LAFJ8-YAUCcNK950dUzMQPMJBxRtGCqs/edit#gid=0) for a table of how gas costs were computed when Ethereum was initially released, and see [here](http://ethereum.stackexchange.com/questions/3/what-is-gas-and-transaction-fee-in-ethereum) for a much more detailed explanation of gas.
* **There are two classes of operations in Ethereum that increase storage size**. The first is the **SSTORE opcode**, which saves a value in a contract's storage. If SSTORE is used to overwrite a value which was already filled, it costs 5000 gas, but if it is used to add a new value to storage, it costs 20000 gas. If SSTORE is used to clear an existing value (ie. replace it with zero, so it no longer has to be saved in the trie), then it costs 5000 gas, but a "refund" of 15000 gas is given to the transaction sender. The second is **account creation**. Accounts can be created in three ways: (i) creating a contract using the CREATE opcode (32000 gas, plus 200 per byte of code), (ii) creating a contract using a transaction (53000 gas, ie. 32000 + the 21000 base cost of sending a transaction), and (iii) sending ether to a previously non-existent account (25000 gas if done from a contract; if done from a transaction there currently is no additional cost, though the sender still needs to pay the 21000 gas base cost for sending a transaction). Accounts can also be deleted through the SELFDESTRUCT opcode, which costs 5000 gas but gives the transaction sender a 24000 gas refund.
* To prevent denial of service attacks, the gas refunds that can be claimed in a transaction are capped at 50% of the transaction's gas cost.

### Problems

The above roughly outlines the way that Ethereum currently charges for storage. There are five ways in which we feel that our current approach is deficient.

1. **State space is a fundamentally different kind of burden from other kinds of costs** for one simple reason: other costs are costs that need only be paid by miners and nodes that are online at that particular time, but state space must be stored by all full nodes forever. Having it be possible to pay a small fee to store data that all nodes have to pay for forever seems to be an incentive misalignment and unfair to future users.
2. **There is insufficient incentive to ever clear storage**. Some storage clearing incentives are provided with the SSTORE and SELFDESTRUCT refunds, but they are small, and furthermore they can only make future transactions cheaper, not give money back. Increasing the size of the refunds is risky, because **in the context of volatile gas prices it opens the door to arbitrage opportunities**: under full-block volatile-gas-price conditions, users could fill up storage during the weekend when gas prices are low and then clear storage at peak time and get refunds when gas prices are high.
3. **There is zero incentive to clear storage 1 week from now instead of 50 years from now**. This is obvious: the absolute size of the refund is the same regardless of when you do it.
4. Even when blocks are not full, miners generally still have a disincentive against including blocks: the larger and more computationally intensive the blocks are that they create, the longer they will take to propagate through the network, and so the larger the chance they will not be part of the main chain, leading to losses of rewards for the miner. Etherchain has a script that runs linear regressions to compute [the average implied cost](https://etherchain.org/statistics/gasPrice) to a miner of adding each unit of gas to their blocks, and currently it is ~0.013 ETH per million gas. However, if a gas-intensive transaction is paying primarily for storage rather than computation (eg. as is the case for contract-creating transactions), the gas cost is representing long-term storage costs and not costs to present-day computation, and so for those transactions this disincentive does not exist. This **gives miners an incentive to try to favor contract-creating transactions, and therefore makes optimal miner strategy much more complex**, possibly favoring eventual emergence of centralized pools that try to optimize their blocks through strategies such as private agreements with application developers.
5. The "supply curve" of storage space given out by the protocol is horizontal; this gives developers maximum certainty over storage price, at the cost of giving node operators **maximum uncertainty over the total storage size** that they will need to store; currently, storage can theoretically grow by as much as 120 MB per day.

### Solution paths

#### Increasing gas costs

One way to reduce the disparity between private cost (ie. gas cost) and social cost (ie. burden on present and future nodes) of storage is to simply increase the gas cost of storage-filling opcodes and increase storage-clearing refunds. Here is a one proposal:

* SSTORE now costs 55000 gas (up from 20000) for filling a new storage slot
* SSTORE clearing refunds increased to 50000 (up from 15000)
* The CREATE opcode now costs 100000 gas (up from 32000). Contract creation transactions now cost 121000 gas.
* When a contract is created, gas charged per byte of code is increased from 200 to 600.
* When a new account is created with a call, the gas charged is increased from 25000 to 85000.
* When a regular transaction creates a new account, the gas charged is increased from 21000 to 106000.
* SELFDESTRUCT refunds are increased from 24000 to 85000, plus 500 per byte of contract code.

Together with such a proposal, the gas limit would be increased, perhaps to 6-8 million, so that mean transaction capacity remains unchanged.

This solves problem 1 above, and mitigates problem 2, but does nothing about the other problems.

#### Simple rent

Another popular category of proposal is the idea of "storage rent". The idea is simple: every account is charged X wei (10^-18 ether) per block per byte that it consumes in the state. If an account has less wei than the amount needed to pay for N blocks (say, N = 500), then anyone can "poke" the account and delete it from storage, and claim N blocks' worth of rent as a bounty.

Implementing the above literally would be impractical, as one cannot go through every account in the state and decrement its balance every block without extremely high overhead. Here is a more practical proposal for implementing rent:

* All newly created accounts now store six data fields: [nonce, balance, code, storage_root, last_block_accessed, storage_slot_count]
* As part of the state, store a mapping `TOTRENT: {block_number: total_rent_fee}`. Every block, set `M[current_block_number] = TOTRENT[current_block_number - 1] + rent_fee_for_this_block`, where the fee for the current block may be computed according to an arbitrary formula. Essentially, TOTRENT stores a "running sum" for the total rent fee, and `TOTRENT[b2] - TOTRENT[b1]` can be used to compute the rent per byte to be paid between blocks b1 and b2.
* When any account is touched, the following steps happen in order:

1. If it is an old-style account, it is automatically converted into a new-style account, with last_block_accessed set to FORK_BLKNUM (the block number when rent is turned on) and its storage_slot_count set to the number of storage slots.
2. Let `total_bytes = 128 + len(account.code) + 64 * len(account.storage_slot_count)`. Subtract `(TOTRENT[current block number] - TOTRENT[acct.last_block_accessed]) * total_bytes` from the account balance. If the remaining balance is less than `500 * (TOTRENT[current block number] - TOTRENT[current block number - 1])`, delete the account and send the remaining balance to the caller.
3. Set `acct.last_block_accessed` to equal the current block number.
4. If the operation changed the number of storage slots, adjust the storage slot count appropriately.

This solves problems (1), (2) and (3) above, and also solves (5), as storage rent costs are burned, and not given to miners, so miners have no special incentives to seek storage-filling-heavy transactions. With a cleverly set rent pricing policy, it can also solve (4). However, it does this at great expense to the developer experience: the fundamental guarantee that once something is in the state it stays in the state is now gone, and contract developers suddenly have to deal with a large number of new corner cases. Software library developers have to become economists, coming up with pricing schemes for their libraries to ensure that they can pay for their ongoing rent under as wide a set of conditions as possible. Builders of applications that interact with applications have to ensure that not only their application, but also every application that their application depends on, stays alive.

### More complex rent

There are two approaches to solving this problem:

* **Storage rent, exponential rent-to-own edition**. Here, there exists a way to purchase storage so that it actually does last forever, though this costs much more than renting. You can think of it as a scheme where you buy storage, but can then sell it back at a price that starts off equal to nearly 100% of the purchase price but then decays exponentially over time. See EIP here: https://github.com/ethereum/EIPs/issues/87
* **Storage rent, with user-side resurrection**. Here, contracts that run out of ether to pay rent can get deleted, but anyone can always submit a proof that a contract previously existed at some address and thereby resurrect it. See EIP here: https://github.com/ethereum/EIPs/issues/88

The first proposal has the weakness of added complexity, as well as persistent incentive incompatibility issues (eg. storage that you held for 3 years is cheaper per day than storage that you held for 3 days, despite the fact that they ultimately burden the network equally). The second proposal has the flaw that (i) contracts still need to deal with the possibility that contracts may _temporarily_ be compelled to hibernate if they run out of money, and (ii) if a contract hibernates with state A, then is resurrected, then hibernates again with state B, then one can form a valid proof to resurrect it with A or with B, and an interactive game would be required to detect the more recent resurrection. Hence, it adds high risk and complexity to do properly.

### Second layer rent markets

Suppose that for the reasons above we do not implement in-protocol rent, and instead only allow users to purchase storage at a high price (eg. using the first proposal above to greatly increase the gas cost). Then, there may be users who create contracts with a large number of storage slots, and "rent them out" - anyone can ask the contract to rent out a batch of storage slots for some fee, and for some time they will be given permission to read and write to those slots. Provided the ratio between the cost of filling new storage and the cost of editing existing storage is high enough, there will invariably be an incentive to do this, and this may satisfy many of the goals of in-protocol rent markets.

### Paying for storage in ether rather than gas

Problem (4) above presents a clear rationale for charging for storage in ether, and burning the ether, instead of setting a high gas price. However, this leads to two problems: (i) **how much ether**, and (ii) **how is it paid for?**

For "how much ether", we can ince again think about it in terms of two subproblems: (i) how do we determine the base storage price level, and (ii) does the actual storage price go up or down from the base based on certain factors? For the first problem, one natural response may be "use the average transaction gasprice as a base unit". However, this is exploitable; for example, miners could send either many high-gasprice transactions or many low-gasprice transactions to themselves in order to manipulate the storage base price in either direction. A more sophisticated economic attack would be for miners to enter into contracts for third parties to pay them out of band, at which point miners accept their transactions with a 0 gasprice, once again manipulating the storage base price downwards.

There is one way to fix this, which involves setting a **mandatory gasprice**. There are two ways to implement this. First, one can require transactions to have a minimum gasprice, and then burn these funds instead of sending them to the miner (as otherwise miners wishing to collude with transaction senders to skirt the minimum could simply refund them out-of-band). Second, one can _charge the miner_ of a block some price per unit gas included in the block that the miner produces. This mandatory gasprice could be adjusted, for example via a controller similar to ethereum's [difficulty adjustment algorithm](http://ethereum.stackexchange.com/questions/1880/how-is-the-mining-difficulty-calculated-on-ethereum), to target blocks being 50% full on average. The mandatory gasprice can then be used as a storage base price.

<TODO: some fancy math to show the cost of manipulating the mandatory gasprice based on fee levels and elasticities and the like>

The second sub-problem is essentially one of what the shape is of the supply curve that we offer. Is it horizontal, is it vertical, is it diagonal, somewhere in between? Does the curve change over time, and if so how fast? Alternatively, do storage prices increase the more total storage is being consumed? In the case of transaction fees, this is clearly the case - the supply curve is vertical. In the case of storage, the result of setting a fixed fee is that the supply curve is horizontal, which gives users higher predictability over what fee they will pay at a cost of giving users much lower predictability over how much storage they will have to store.

As a compromise between horizontal and vertical, we can consider a diagonal supply curve - for example, we can set the cost of storage to equal to `2**(total_state_size / block_number * k)`, where `k` is a constant. This effectively sets a soft-target state growth rate, and increases storage costs exponentially the more the total usage exceeds the soft target.

However, this approach has the problem that storage is heavily underused early on, and so it offers very many abnormally cheap storage slots to early users. A more balanced approach is `2**((current_state_size - state_size_1_week_ago) / k)`. This approach strikes a balance between uncertainty over state size and volatility of fees.

### How to pay for it?

There are several approaches here:

1. **Charge the contract directly**. This has the benefit of being simple and intuitive, but at the cost of requiring developers to take additional care to make sure that contracts are topped up. Using the `BALANCE` opcode to determine how much ether to send when sending all of a contract's ether to another address may no longer work, as the contract may later need a bit more ether to fill storage slots.
2. **Add a second resource parallel to gas**; for the sake of example call it "mana", which would be used to purchase storage slots and space for accounts and contract code. Modify call opcodes to specify both a gas limit and a mana limit. Add an additional opcode, PURCHASE_MANA, which would consume ether and add mana to the current context.
