### What is the data availability problem?

One of the important challenges in making light client protocols and sharded blockchain protocols is the so-called "data availability problem".

In order to understand the data availability problem, it is best to first start off by understanding the concept of "fraud proofs". Suppose that an attacker makes a block which is invalid in some way (for example, the post-state root is wrong, or some transaction is invalid or mal-formatted). Then, it is possible to create a "fraud proof" that contains the transaction and some Merkle tree data from the state and use it to convince any light client, as well as the blockchain itself, that the block is invalid. Intuitively, one can think of this fraud proof as containing just the parts of the state required to process the block in question, plus some hashes to prove that the parts of the state provided actually do represent the state that the block claims to be building on top of. Verifying the fraud proof involves using the given information to try to actually process the block, and see if there is some error in the processing; if there is, then the block is invalid.

The possibility of fraud proofs theoretically allows light clients to get a nearly-full-client-equivalent assurance that blocks that the client receives are not fraudulent ("nearly", because the mechanism has the additional requirement that the light client is connected to at least some other honest nodes): if a light client receives a block, then it can ask the network if there are any fraud proofs, and if there are not then after some time the light client can assume that the block is valid.

The incentive structure for fraud proofs is simple:

* If someone sends an invalid fraud proof, they lose their entire deposit.
* If someone sends a valid fraud proof, the creator of the invalid block loses their entire deposit, and some small portion goes to the fraud proof creator as a reward.

Although this mechanism is elegant, it contains an important hole: what if an attacker creates a (possibly valid, possibly invalid) block but does not publish 100% of the data? Even if [succinct zero knowledge](https://medium.com/@VitalikButerin/zk-snarks-under-the-hood-b33151a013f6) [proofs](https://www.meetup.com/EthereumSiliconValley/events/236764000/) can be used to verify correctness, an attacker getting away with publishing unavailable blocks and getting them included in the chain is still very bad, as such a thing happening denies all other validators the ability to fully calculate the state, or to make blocks that interact with the portion of the state that is no longer accessible.

Here, fraud proofs are not a solution, because _not publishing data is not a uniquely attributable fault_ - in any scheme where a node ("fisherman") has the ability to "raise the alarm" about some piece of data not being available, if the publisher then publishes the remaining data, all nodes who were not paying attention to that specific piece of data at that exact time cannot determine whether it was the publisher that was maliciously withholding data or whether it was the fisherman that was maliciously making a false alarm.

![](https://raw.githubusercontent.com/vbuterin/diagrams/master/fisherman_dilemma_1.png)

Notice that from the point of view of someone who only checks on the data after T3, case 1 and case 2 are indistinguishable.

This then creates an impossible choice:

![](https://raw.githubusercontent.com/vbuterin/diagrams/master/fisherman_dilemma.png)

Suppose that an attacker engages in an attack where they withhold data, wait for a fisherman to catch them, and then release the data immediately. In such a scenario, is the reward of the fisherman net positive? If so, malicious fisherman raising false alarms is a money pump vulnerability. Is the reward zero? If so, this is a cost-free DoS vulnerability that can be exploited to force nodes to download all data in the blockchain, nullifying the benefits of light clients or sharding. Is the reward negative? If so, then being a fisherman is an altruistic act, and so an attacker need only economically outlast altruistic fishermen at which point they are then free to include blocks with data unavailable unimpeded.

### Erasure codes as a solution

One natural solution to this is to have light clients all verify data availability of a block before accepting it as valid, but do so probabilistically. A light client might pick twenty random chunks of a block, try to download them from the network (using the Merkle root in the block header to verify each chunk), and only accept the block if all twenty requests get a valid response. If this check passes, and assuming an "honest minority assumption" that there are enough honest users making these checks that the honest users together are making enough requests to download most of the block, a light client knows that with very high probability that the majority of the block is available.

However, there are still very dangerous attacks that could take place from only withholding a few hundred bytes of data, and such an attack would still slip through most clients making such a check. To solve this problem, we use [erasure codes](https://en.wikipedia.org/wiki/Erasure_code). Erasure codes allow a piece of data M chunks long to be expanded into a piece of data N chunks long ("chunks" can be of arbitrary size), such that any M of the N chunks can be used to recover the original data. We require blocks to commit to the Merkle root of this "extended" data, and have light clients probabilistically check that the majority of the extended data is available.

If the majority of the extended data is available, the light client knows that one of three things is true:

1. The entire extended data is available, the erasure code is constructed correctly, and the block is valid.
2. The entire extended data is available, the erasure code is constructed correctly, but the block is invalid.
3. The entire extended data is available, but the erasure code is constructed incorrectly.

In case (1), the block is valid and the light client can accept it. In case (2), it is expected that some other node will quickly construct and relay a fraud proof. In case (3), it is also expected that some other node will quickly construct and relay a specialized kind of fraud proof that shows that the erasure code is constructed incorrectly. If a light client receives no fraud proofs for some time, it will take that as evidence that the block is in fact valid.

See [here](https://github.com/ethereum/research/tree/master/erasure_code/ec65536) for sample code implementing all of this logic.

### Optimization

If one uses the simplest kind of Reed-Solomon code, the size of a fraud proof in the above scheme is, unfortunately, equal to the size of the entire erasure code. The fraud proof simply consists of M Merkle proofs; the proof checking algorithm verifies the proofs, then it uses those M chunks to compute the remaining chunks, and it checks whether or not the Merkle root of the full set of chunks is equal to the original Merkle root. If it is not, then the code is malformed.

Here are some approximate statistics for applying a one-dimensional Reed-Solomon code to 256 KB and 1 MB of data, using 256-byte chunks:

* Size of light client proof (256 KB): 20 branches * (256 bytes + 10 Merkle tree intermediate hashes * 32 bytes per hash) = 11520 bytes
* Size of light client proof (1 MB): 20 branches * (256 bytes + 12 Merkle tree intermediate hashes * 32 bytes per hash) = 12800 bytes
* Time spent to encode in C++ (256 KB): 2.4 seconds
* Time spent to encode in C++ (1 MB): 21 seconds
* Time spent to verify fraud proof (256 KB): 2.4 seconds
* Time spent to verify fraud proof (1 MB): 21 seconds
* Size of fraud proof (256 KB): ~256-512 KB
* Size of fraud proof (1 MB): ~1-2 MB

The computation times include partial optimizations; ~3/4 of the Lagrange interpolation is sped up to sub-quadratic runtimes using Karatsuba multiplication, though multi-point evaluations are still done in quadratic time; this is because it was found that [sub-quadratic algorithms for multi-point evaluation](http://people.csail.mit.edu/madhu/ST12/scribe/lect06.pdf) are both more difficult to implement and had much higher constant factors, and so it was deemed a less worthwhile tradeoff to implement them. The above runtimes also are done on a single core; all algorithms involved are highly parallelizable and highly GPU-friendly, so further speedups are possible.

### How could this fit together into a complete mechanism for data availability and fraud proofs in a blockchain?

A simple and generic approach is as follows. Every top-level block would contain a Merkle root of erasure coded data. The data would be the entire data that makes up the top-level block in some canonical serialized form, including the contents of every shard. Whenever there exist parts of a block that might have variable length, either they are padded with zero bytes up to their maximum possible length (eg. as determined by the block size or gas limit), or a table at the start of the encoded data is used to denote the start and end of each chunk.

There would then be two kinds of fraud proof. The first kind is a fraud proof of the erasure code itself, which depends on the specific algorithm used. The second kind is a fraud proof showing that the data committed to in the erasure coded Merkle root does not follow the rules of the protocol. If, for example, the rules of the protocol specify that the bazook should be equal to the sha3 of the concatenation of the kabloog and the mareez, and the canonical encoding of the block places the bazook at bytes 1000...1031, the kabloog at bytes 50000...50999 and the mareez at bytes 55000...55999, then one can make a proof consisting of the Merkle branches from the erasure coded Merkle root pointing to the bazook, kabloog and mareez, and one can verify that the three values do not satisfy the relation that the protocol says they should satisfy.

### Isn't this basically the same thing as proofs of retrievability?

Sort of but not quite. [PoR protocols](http://www.arijuels.com/wp-content/uploads/2013/09/BJO09b.pdf) generally work as follows. Alice creates a file, sends it to Bob, and then Bob proves to Alice using some tricks (that usually also involve erasure coding and random sampling) that he still has the file. Sometimes, Bob needs to prove to Carol instead of Alice, and there are some restrictions on what information can be shared between Alice and Carol. These protocols often [involve](http://cseweb.ucsd.edu/~hovav/dist/verstore.pdf) [MACs](https://en.wikipedia.org/wiki/Message_authentication_code) or in more advanced cases various partially homomorphic schemes including [elliptic curves](http://eprint.iacr.org/2013/392.pdf). In all cases, Alice is assumed to be trusted, in the sense that we assume that any "check data" added by Alice was added correctly, that the file actually exists, and that any kind of "public key" given by Alice to Carol was generated correctly.

In our model, the (potential adversary) Bob is themselves the one creating the file. Bob submits some small piece of data (think, the Merkle root of the erasure coded data) to Carol, and Carol is seeking an assurance that the Merkle root actually does represent a piece of data, that it was constructed correctly, and that this data is retrievable. Carol trusts no one except for herself, and the assurance that there exist enough other Carols also making spot checks that between them, they can either find a flaw in the data or they can download the entire file.

### What are the challenges in making these proofs _really_ big, like multi-gigabyte?

The main problem with the above scheme is that the size of a fraud proof is the same as the size of the entire data, which does not work well if the data is much larger than what one single node can download. To get around this, we modify the above scheme in several ways.

We start off by making the erasure code multidimensional. In a simple Reed-Solomon code, the original data is interpreted as a set of points representing the evaluation of a polynomial at x=0, x=1 ... x=M-1; the process of extending the data involves using Lagrange interpolation to compute the coefficients of the polynomial and then evaluating it at points x=M ... x=N-1. We can improve on this by instead interpreting the data as a square, representing the evaluation of a polynomial at (x=0, y=0) ... (x=sqrt(M)-1, y=sqrt(M)-1). The square can then be extended to a bigger square, going up to (x=2\*sqrt(M)-1, y=2\*sqrt(M)-1). We can if desired add even more dimensions, making the data a cube or hypercube if desired. The main reason not to add too many dimensions is that it would require a large amount of redundant data to achieve the same level of fault tolerance; however, having a high amount of redundant data is not by itself harmful as it also means that the data is more safely backed up and less likely to become completely unavailable due to too many nodes forgetting it.

We build up a Merkle tree of this plane/cube/hypercube. A [quadtree](https://en.wikipedia.org/wiki/Quadtree) or the N-dimensional generalization could be used for this, but it does not really matter; it's just as fine to use a regular Merkle tree, but simply remember that, for example, index `i * 1024 + j` in the tree represents point `(i, j)` in the plane.

We then add a _proof of proximity_. A proof of proximity consists of a large number of pseudorandomly selected Merkle branches of points in the data that are along rows or columns in the plane (or rows/columns/shafts/beams in the hypercube, or even planes in the hypercube), which probabilistically prove that most of these rows/columns/shafts/beams actually are M-degree polynomials, and therefore that the entire data set is, say, 90% close to some specific M-degree k-dimensional polynomial (that is, 90% of the cells in the data are identical to the evaluation of some specific M-degree k-dimensional polynomial at that particular point).

We know that it's impossible to be 90% close to two different M-degree k-dimensional polynomials at the same time, for the same reason that two lines can intersect at at most one point, two parabolas at at most two points, etc. Hence, proving 90% proximity to one multidimensional M-degree k-dimensional polynomial proves that the erasure-coded data is not "bivalent"; anyone seeing any portion of the erasure-coded data will either see it as representing some specific dataset D, or see "not enough data"; it's not possible for some to see D and for others to see some different D'.

The proof of proximity uses the Merkle root itself as a source of randomness (this is the [Fiat-Shamir transform](https://en.wikipedia.org/wiki/Fiat%E2%80%93Shamir_heuristic)); hence, all nodes will see the same proof and will agree on whether or not it is valid. If a client sees a given proof and verifies it as valid, they know that it is (almost certainly) >90% close to some specific M-degree k-dimensional. The client can then do the interactive probabilistic sampling to check that at least, say, 83% of the data is available. These two checks together ensure that at least 0.75 * N of the points in the polynomial are there, and as long as M <= 0.5 * N, it is possible to use the [Berlekamp-Welch Algorithm](https://en.wikipedia.org/wiki/Berlekamp%E2%80%93Welch_algorithm) to recover the unique original data.

The above description is fairly high-level, but it gives the general principle. Determining the required size of the proof of proximity, as well as the data availability challenge, will require an advanced mathematical analysis to target a given level of soundness. As a ballpark estimate, ~100-400 kilobytes should be sufficient to fit a proof of proximity and a data availability challenge for even a multi-terabyte piece of data.

Note also that the above scheme does NOT depend on fraud proofs, which also means that it is okay for the proof to be put together collaboratively by many nodes; the problem of whom to blame if the proof is not consistent does not apply, because we are using proofs of proximity as a substitute for fraud proofs. This scheme is perhaps the ultimate in light-client-friendly mass data availability verification.

### Can an attacker not circumvent this scheme by releasing a full unavailable block, but then only releasing individual bits of data as clients query for them?

Kind of, but with limitations. Suppose that a block has 4 MB data, and each light client is making 20 queries for 256 bytes each. If, in the entire network, there are less than 820 light clients, then it is indeed the case that the attacker can do such an attack, and trick every light client into believing the block is available when in reality not enough data was published to reconstruct the whole thing (in reality, you need ~1140 light clients to make up for overlap, and more if the erasure code is two-dimensional). Also, if the erasure code is fraudulent, then the fraud may never be discovered.

Hence, the scheme depends on two **honest minority assumptions**:

1. There exist enough honest light clients that the intersection of their data availability proof requests is overwhemingly likely to be equal to enough of the erasure coded data to recover the whole thing.
2. There exist enough honest nodes that will generate and forward fraud proofs if they discover that any part of the erasure code is fraudulent

Now, even if there are more than 1140 honest light clients, an attacker _could_ decide to answer the requests of the first 1000 of them, and then stop responding to requests, thereby tricking a few nodes. This can be overcome by sending each request separately through an anonymizing onion routing network, so that an attacker cannot tell which requests came from the same node. Nodes that partially trust each other (ie. trust each other to probably not be sybils) could also gossip to each other if they get a failure on any of their requests, allowing other nodes to try to make that request themselves; this way, if a block is rejected by a large portion of nodes, it would come to be rejected by all nodes.

### That feels a bit more rickety than just having everyone download everything..

It is imperfect, but do note that if the design is constructed correctly many things have to go wrong at once for the scheme to fail. A well-designed scalable data availability verification scheme would have a randomly selected committed of validators sign off on each piece of data, so both the honest majority model _and_ the honest client minority assumption would need to fail for unavailable data to get through. That said, making sure that the data does not spread so thin that the honest client minority assumption becomes an actual concern is perhaps the main scalability limitation that the scheme does have; even if it works well for gigabyte blocks, it would not work well for petabyte blocks.

### Special thanks to:

* Eli ben Sasson (for discussions on multidimensional codes and proofs of proximity in a different context)
* Vlad Zamfir (for early feedback and review)
* Vlad Zamfir, Jeff Coleman (for discussions which led me to appreciate just how hard the data availability problem is and why it's important)