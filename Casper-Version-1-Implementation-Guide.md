### Background

In this proposed spec for stage 1 Casper, Ethereum will transition from pure proof of work to hybrid PoW/PoS. In this scheme, all of the proof of work mechanics will continue to exist, but additional proof of stake mechanics will be added, and the fork choice rule (ie. the way that a client determines which chain is "the canonical chain") will be modified to take these mechanics into account.

A "Casper contract" will be published at some address `CASPER_ADDR`, and this contract will include functionality that allows anyone to deposit their ether, specifying a piece of "validation code" (think of this as being kind of like a public key) that they will use to sign messages, and become a validator. Once a user is inducted into the active validator pool, they will be able to send messages to participate in the PoS consensus process. The "size" of a validator in the active validator pool refers to the amount of ether that they deposited.

The purpose of the PoS consensus process is to "finalize" key blocks called "checkpoints". Every 100th block is a checkpoint. In order for a block to be finalized, a subset of validators in the active validator pool with total size of at least two thirds the total size of the active validator pool need to send "commit" messages for that checkpoint. Once a block is finalized, the theory is that "one can never go back"; even if 99% of miners start supporting a chain that does not contain that block, clients will still accept that block as finalized.

The contract implements a set of rules called "slashing conditions"; these rules were carefully designed to have the property that if two incompatible blocks are finalized (eg. A and B are finalized where A and B are both children of C), then no matter how such a situation arises, there MUST exist some set of validators, with total size equal to at least 1/3 of some recent active validator set, which sent messages that trigger some slashing condition. If a validator does this, then "evidence" of this fact can be sent into the Casper contract, and the validator's entire deposit will be destroyed (except 4%, which is given to the evidence submitter as a "finder's fee"). Hence, reverting a finalized block is extremely expensive, likely more expensive than the cost of buying enough mining hardware to repeatedly engage in 51% attacks against the current PoW-only Ethereum chain forever.

### Implementation

There are two parts to the implementation of a stage-1-Casper-friendly Ethereum implementation:

1. An implementation of the "fork choice rule", the function which determines what the "canonical chain" is. This is the replacement for the "longest chain rule" in PoW.
2. A daemon (or integrated software package) that implements the logic needed to be a Casper validator.

### Fork choice rule

A simple fork choice rule implementation is as follows:

1. At initialization time, let HEAD be the genesis block.
2. For every checkpoint, keep track of the prepares and commits that you receive from the active validator set of that current block. To do this, when you receive a prepare/commit, inspect the prepare/commit to see what epoch and hash it is for, then call `casper.is_in_active_validator_set(i)` where `i` is the validator index specified in the prepare/commit, using the post-state of the checkpoint block in question. If this call returns yes, and if the signature validates, then the prepare/commit is valid for that checkpoint.
3. Define `score(checkpoint)` as the total size of valid commits for the checkpoint IF the total size of valid prepares is at least 2/3 of that checkpoint's active validator set, otherwise zero.
4. If, after processing a prepare or commit for some checkpoint CP, you find that its score is greater than the score of the HEAD, then let ANC_CHAIN be the chain of ancestors of the HEAD going back to the common ancestor between CP and HEAD (including the HEAD, but not including the common ancestor itself). If `score(CP) > score(C)` for all C in ANC_CHAIN, then set `HEAD = CP`.
```
CHECKPOINT                                                                                                                                                                                                  
    |                                                                                                                                                                                                       
   c₁2   HEAD                                                                                                                                                                                               
    |     |                                                                                                                                                                                                 
   c₁1   c₀1                                                                                                                                                                                                
    |     |                                                                                                                                                                                                 
   c₁0   c₀0                                                                                                                                                                                                
     \   /                                                                                                                                                                                                  
       |                                                                                                                                                                                                
COMMON ANCESTOR                                                                                                                                                                                             
                                                                                                                                                                                                            
ANC_CHAIN = [HEAD, c₀1, c₀0]
```                                                                                                                                                                                                             
5. If you receive a checkpoint NEW_CP which is a direct child of HEAD, set `HEAD = NEW_CP`.
6. For each checkpoint, keep track of the proof-of-work longest chain starting from that checkpoint, up to a maximum depth of 99 blocks (eg. for some checkpoint where `block.number = 17200`, keep track of the descendant with the highest block number but ignore any blocks with `block.number >= 17300`.

To determine the head at any time, simply take the head of the proof-of-work longest chain starting from HEAD.

### Validator logic

TODO