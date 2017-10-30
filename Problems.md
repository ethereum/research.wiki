# Hello potential research collaborator!

Rumor has it that you, a researcher or manager of researchers, is interested in _joint research_ with the [Ethereum Foundation](https://ethereum.org).  Below are the primary topics the Foundation will be thinking about for the next 2-3 years.  If you, like us, you enjoy the prospect of thinking about one or more of these topics for the majority of your waking hours, do get in touch.  The Foundation does have money to pay the salaries/stipend of those undertaking high-value research.



We have topics in both [_pure research_](https://hackmd.io/s/HkLkj55yb#pure-fundamental-research) as well as [_applied research_](https://hackmd.io/s/HkLkj55yb#applied-research-pasteur’s-quadrant).  The Foundation and its agents seek help on either one.  Typical outputs from researchers are: peer-reviewed academic papers, technical reports, and/or implementations (prototypes as well as production-ready).



--- 

# Pure Fundamental Research

## Vlad's fundamental problems

###  What is the role of economics in distributed systems? Cryptography?

* Algorithmic incentive mechanisms providing information security ("cryptoeconomics")

### What is the role of distributed systems in economics?

* Reducing transaction costs:
    * How much and when does decentralization reduce transaction costs?
        * Transaction costs = transaction fees + coordination costs?
            * They may be reduced because of:
                * Reduced number of counterparties
                * Reduced need for building trust
            * And increased because of:
                * Increased technical overhead
                * Decreased usability
                * Increased responsibility
    * Strategically increasing coordination costs  to reduce the risk of undesired outcomes       
         * http://vitalik.ca/general/2017/05/08/coordination_problems.html

###   What are the limits of decentralization?
Building on hundreds of impossibility results. E.g., [1](http://link.springer.com/article/10.1007/s00446-003-0091-y) and [2](http://groups.csail.mit.edu/tds/papers/Lynch/MIT-LCS-TM-394.pdf).

* What centralized protocols can be decentralized (while preserving guarantees)?
    * At what cost in protocol overhead?
        * Are there limits to scalability?
            * Only because of the requirement for shared state?
    * At what cost in incentivization?
        * What are the limits to incentivization?
            * Limits to attribution
            * Limits to mechanism budgets
    * With how much security (against coordinated choice, trusted majority required)?
        * Limits to fault tolerance
        * e.g. in objective protocols and subjective protocols

### Is it possible to guarantee coordination costs?
    
* What are coordination costs?
     * Costs associated with executing coordinated strategies (like attacks)
        * Discovering potential peers
        * Agreeing on/computing/ coalition strategies
        * Synchronization required for execution
        * Costs of proving to the coalition that players followed coalition strategies
        * Cost of getting rid of individual incentives to deviate

* How can we measure coordination costs?
    * for players running a particular protocol
    * for players executing a particular strategy
* How do we minimize coordination costs?



## Cryptoeconomics fundamentals

* Modeling behavior of participants in mechanisms
    * Simple (crash) faults
    * Byzantine faults (arbitrary)
    * [Byzantine-Altruistic-Rational (BAR) model](http://www.cs.utexas.edu/users/dahlin/projects/bft/#BAR)
    * Uncoordinated majority (e.g., as in [selfish mining](https://www.cs.cornell.edu/~ie53/publications/btcProcFC.pdf))
    * Coordinated choice
    * Bribing attacker (as in [P+epsilon attacks](https://blog.ethereum.org/2015/01/28/p-epsilon-attack/) or [iceman](https://dl.dropboxusercontent.com/u/3308162/iceman.pdf))
    * Behavioral economics models (endowment effect, loss aversion, morality, etc.)

* Complex game-theoretic interactions
    * Blackmail
    * Quantifying cooperative interactions among agents

## 2. Fault attribution

A protocol fault is **uniquely attributable** if there is evidence that could be used to umambiguously convince any observer which actor caused the protocol fault.

If a fault is non-uniquely-attributable, the blame for the fault can often at least be narrowed down to 1 of N specific actors.

* Fault attributability in various consensus algorithms
    * Chain-based (synchronous) consensus
    * Partially synchronous consensus (see [minimal slashing conditions](https://medium.com/@VitalikButerin/minimal-slashing-conditions-20f0b500fc6c))
    * Common coins in asynchronous consensus
* Attributability of liveness faults
* Attributability of censorship
    * See for background: https://blog.ethereum.org/2015/06/06/the-problem-of-censorship/
* Translating fault attributions into penalties
    * [Shapley values](https://en.wikipedia.org/wiki/Shapley_value)

## 3. Common patterns in cryptoeconomic mechanism design

There are certain patterns that are often used to achieve various goals in cryptoeconomic mechanisms, and these can be studied in the abstract independently of the specific use case.

* Security deposits
    * How do we model capital lockup costs?
    * Dual-use of security deposits
* Challenge-response games (one group of actors is given the opportunity to submit evidence that fact X is false, and if no one submits evidence within some period of time, then X is assumed to be true)
* Channels
    * http://www.jeffcoleman.ca/state-channels/
    * How do we minimize the vulnerability of challenge-response games and channels to liveness or censorship faults of the underlying blockchain?
* Escalation games
* Cross-chain interoperability (see the [R3 interoperability paper (PDF)](r3cev.com/s/Chain-Interoperability-8g6f.pdf) )
    * Relays
    * Hash timelock atomic swaps

---

# Applied Research ([Pasteur's Quadrant](https://en.wikipedia.org/wiki/Pasteur%27s_quadrant))

This is all research in 


## 1. Base Layer (core protocols)


### 1.1 Proof of Stake [50% complete]
**Goal: Fully transition Ethereum from Proof-of-work to Proof-of-stake.**

* [Proof of stake FAQ](https://github.com/ethereum/wiki/wiki/Proof-of-Stake-FAQ)
* Economic Incentive analysis [49%]
    - [Cryptocurrencies without Proof of Work](https://arxiv.org/abs/1406.5694)
    - [Minimum Slashing Conditions](https://medium.com/@VitalikButerin/minimal-slashing-conditions-20f0b500fc6c)
    - [Slasher Ghost, and Other Developments in Proof of Stake](https://blog.ethereum.org/2014/10/03/slasher-ghost-developments-proof-stake/)
    - [Least Authority Performs Incentive Analysis For Ethereum](https://leastauthority.com/blog/least_authority_performs_incentive_analysis_for_ethereum/)
    - [Demystifying incentives in the consensus computer](https://eprint.iacr.org/2015/702)
    - [On Stake](https://blog.ethereum.org/2014/07/05/stake/)
    - [Safety Under Dynamic Validator Sets](https://medium.com/@VitalikButerin/safety-under-dynamic-validator-sets-ef0c3bbdf9f6)

* Deligation protocols (or Voting Pool for PoS) [20%]
    * [Using trusted hardware](https://medium.com/@loiluu/casper-sgx-8475e56244b)
* Formal Verification [45%]
    - [Formal methods on some PoS stuff](https://medium.com/@pirapira/formal-methods-on-some-pos-stuff-e309775c2ab8)
    - [A mechanized safety proof with dynamic validators](https://medium.com/@pirapira/a-mechanized-safety-proof-for-pos-with-dynamic-validators-17e9b45faff4)
    - [Formal methods on another Casper](https://medium.com/@pirapira/formal-methods-on-another-casper-8a75f6e02073)

* Testing and Implementation [20%]
    - History of Casper: Chapters [1](https://blog.ethereum.org/2016/12/06/history-casper-chapter-1/), [2](https://blog.ethereum.org/2016/12/07/history-casper-chapter-2/), [3](https://medium.com/@Vlad_Zamfir/the-history-of-casper-chapter-3-70fefb1182fc), [4](https://medium.com/@Vlad_Zamfir/the-history-of-casper-chapter-4-3855638b5f0e), and [5](https://medium.com/@Vlad_Zamfir/the-history-of-casper-chapter-5-8652959cef58)
    - [Stage 1 CASPER contract and JSON RPC demo](https://github.com/ethereum/casper)


### 1.2 Sharding [49%]
**Goal: Allow Ethereum transaction capacity to scale to better than linear with computational capacity of the n nodes.**
* [Sharding FAQ](https://github.com/ethereum/wiki/wiki/Sharding-FAQ)

* Data availability proofs [65%]
    - [A note on data availability and erasure coding
](https://github.com/ethereum/research/wiki/A-note-on-data-availability-and-erasure-coding)

* Effective state-space partitioning / Cross-shard communication [15%]
    - Vitalik's [R3 paper](http://r3cev.com/s/Ethereum_Paper-97k4.pdf), particularly Section "scalability" (p20-30).
    The whole paper also has a [three-page executive summary](http://r3cev.com/s/Ethereum_Paper_Executive_Summary.pdf).

* High-Level-Languages [20%]
    - Topic: _Developing a language that knows to send the cross-shard asynchronous messages whenever contracts are located on different shards._
* Sharded Proof-of-stake architecture [20%]
    - The Mauve paper [not ready for release; ask Vitalik for link to pre-release].

* Topic: _Applying prior theory from multicore CPUs/parallel threading to sharding._

### 1.3 Protocol Economics  [50%]
**Goal: Increase economic incentive confluence in all aspects of the Ethereum protocol.**

* Gas Limit Policy / state-resource pricing
    - A theory of Blockchain Resoure Pricing [not ready for release; ask Virgil for link to pre-release]

* Topic: _Validator/miner economic policy---how much should we pay out?_

### 1.4 Ethereum Virtual Machine (EVM) upgrades and optimization [40%]
**Goal: Have a fast, efficient virtual machine optimized for processing cryptographic operations and smart-contracts.**

- [Defining the Ethereum Virtual Machine for Interactive Theorem Provers](https://yoichihirai.com/malta-paper.pdf)

-  [Optimising the Ethereum Virtual Machine](https://medium.com/@jeff.ethereum/optimising-the-ethereum-virtual-machine-58457e61ca15)

- [Go Ethereum’s JIT-EVM](https://blog.ethereum.org/2016/06/02/go-ethereums-jit-evm/)

- [Contract as Automaton: The Computational Representation of Financial Agreements](https://www.financialresearch.gov/working-papers/files/OFRwp-2015-04_Contract-as-Automaton-The-Computational-Representation-of-Financial-Agreements.pdf)

- [Subroutines and Static Jumps for the EVM](https://github.com/ethereum/cpp-ethereum/issues/3404) 

- Topic: _Applying theory from chip opcode design to the EVM._


### 1.5 Stategies for efficaciously hardforking for upgrades [40%]
**Goal: Smart-contracts are new territory and the best ideas in the space remain undiscovered.  When we discover them, we must be able to roll them out gracefully.**
- [Hard Forks, Soft Forks, Defaults and Coercion
](http://vitalik.ca/general/2017/03/14/forks_and_markets.html)

- The beautiful Vlad Zamfir on [Soft forks, hard forks, and the Ethereum Social Contract](https://www.youtube.com/watch?v=OWSxbELIJqM)

- Topic: _Hardforking the EVM_

--- 


## 2. Layer 2

### 2.1 On-chain Random Number Generation [63%]
**Goal: This is an important special-case necessary for many applications.  We wish to solve it.**

* Implementation
    - Ethereum's [RANDAO](https://github.com/randao/randao)
    - A candidate [alternative design](https://www.reddit.com/r/ethereum/comments/4mdkku/could_ethereum_do_this_better_tor_project_is/d3v6djb/) from Vitalik
    - [Bitcoin Beacon](https://arxiv.org/abs/1605.04559)
    - [On Bitcoin as a public randomness source](https://eprint.iacr.org/2015/1015.pdf)
    - [NIST Randomness Beacon](https://www.nist.gov/programs-projects/nist-randomness-beacon)
    - [Bitcoin Beacon — Princeton Bitcoin seminar final project](https://www.youtube.com/watch?v=h5dwp4T-MWE)
    


### 2.2 Privacy [40%]
**Goal: Allow apps to benefit from the transparency of blockchain-execution while preserving author privacy and the confidentiality of zer data. One solution, among several, is [homomorphic encryption](https://en.wikipedia.org/wiki/Homomorphic_encryption).**

* General: [Privacy on the Blockchain](https://blog.ethereum.org/2016/01/15/privacy-on-the-blockchain/)

* Mixers [30%]
Bitcoin mixing remains an unsolved problem.  As what's possible in Ethereum is a strict superset of Bitcoin, solving for either case is sufficient.
    - [Princeton Bitcoin course: Anonymity (Lecture 6)](https://www.youtube.com/watch?v=glyQy_e5LmM)
    - [An Empirical Analysis of Linkability in the Monero Blockchain](https://arxiv.org/abs/1704.04299)
    - [CoinParty: Secure Multi-Party Mixing of Bitcoins](https://www.martinhenze.de/wp-content/papercite-data/pdf/zmh+16.pdf)
    - [Secure and Anonymous Decentralized Bitcoin Mixing](https://www.martinhenze.de/wp-content/papercite-data/pdf/zmh+16.pdf)
    

* Voting [10%]
    - [A Smart Contract for Boardroom Voting with Maximum Voter Privacy](http://fc17.ifca.ai/preproceedings/paper_80.pdf)

* Zero knowlege proofs [30%]
    - [ZK-Snarks](https://medium.com/@VitalikButerin/zk-snarks-under-the-hood-b33151a013f6)

* Other
    - [Confidential assets](https://people.xiph.org/~greg/confidential_values.txt)
    

### 2.3 Decentralized exchanges [50%]
**Goal: We wish to minimize the necessity of trusted third parties in currency exchanges.**

* [Atomic swap](https://en.bitcoin.it/wiki/Atomic_cross-chain_trading)
* [on-chain decentralized exchanges](https://www.reddit.com/r/ethereum/comments/55m04x/lets_run_onchain_decentralized_exchanges_the_way/)
* [mkr market](https://oasisdex.com/)
* [etherdelta](https://etherdelta.github.io/)

### 2.4 High-level-languages (HLLs) [40%]
**Goal: Coding contracts (especially secure ones!) [is hard](https://en.wikipedia.org/wiki/The_DAO_(organization)).  It should be easier. Please help us.**

* Languages
    - [Solidity](https://github.com/ethereum/solidity/)
    - [Viper](https://github.com/ethereum/viper)
    - [Pact](http://kadena.io/pact/)
    - [Composing contracts: an adventure in financial engineering](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/07/contracts-icfp.pdf)
    - [Ivy](https://chain.com/docs/1.1/protocol/papers/blockchain-programs)
    - [Bamboo](https://github.com/pirapira/bamboo)
    - [functional-solidity-language](https://github.com/raineorshine/functional-solidity-language)
    - [Pax Codex](https://medium.com/@PaxDirectory/codex-a-legal-scripting-language-e3723cc76662)
    - [Hammurabi Project](https://github.com/mpoulshock/HammurabiProject) in Wolfram Language


* Formal Verification of HLLs [15%]
    - [Formal Certification of a Compiler Back-end or: Programming a Compiler with a Proof Assistant](http://gallium.inria.fr/~xleroy/publi/compiler-certif.pdf)
    - [Short Paper: Formal Verification of Smart Contracts](https://www.cs.umd.edu/~aseem/solidetherplas.pdf)
    - [K Semantics of the Ethereum Virtual Machine (EVM)](https://github.com/kframework/evm-semantics)

* Other programming language techniques to analyse  smart contracts
    - [Oyente, a symbolic execution based analyser for smart contracts](https://github.com/melonproject/oyente)
    - [Using Oyente to optimize smart contracts](https://arxiv.org/pdf/1703.03994.pdf)

* Defensive programming [30%]
    - [Step by Step Towards Creating a Safe Smart Contract: Lessons and Insights from a Cryptocurrency Lab](https://eprint.iacr.org/2015/460.pdf)
    - [A Programmer’s Guide to Ethereum and Serpent](https://mc2-umd.github.io/ethereumlab/docs/serpent_tutorial.pdf)
    - [A survey of attacks on Ethereum smart contracts](https://eprint.iacr.org/2016/1007.pdf)
    - [Thinking About Smart Contract Security](https://blog.ethereum.org/2016/06/19/thinking-smart-contract-security/)
    - [Ethereum Contract Security Techniques and Tips](https://github.com/ethereum/wiki/wiki/Safety)


# Appendix
* Ethereum's old list of [open problems](https://github.com/ethereum/wiki/wiki/Problems).
