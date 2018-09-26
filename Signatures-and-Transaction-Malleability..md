The mutability of txid do not permit the usage it as an identifier.
An attacker can intercept a normal transaction and distribute the modified version through the network. 

https://eprint.iacr.org/2013/784.pdf
https://www.quaxio.com/Bitcoin_Transaction_Malleability_in_2018.pdf
___________________________________________________________________________________

https://fc15.ifca.ai/preproceedings/bitcoin/paper_9.pdf

Their technique for fix malleability is Bitcoin-based timed commitment scheme that which is a protocol that is secure even against the malleability attacks and resistant to the transaction malleability. So use the CS protocol instead of standard Fuse transaction. The special property of this commitment scheme is that the users can specify a time _t_ for open the commitment. 
___________________________________________________________________________________

SegWit's solution: separate all the malleable information from the transaction into a separate “witness data”. txid will be computed without it, the identifier will never be able to change, the problems will be fixed.

+ More transactions in a block. new SegWit blocks can include up to two times more transactions
____________________________________________________________________________________

Another solution is made the transaction identifier and the transaction has explicitly different. A transaction identifier should be calculated by hashing the transaction after transforming all inputs to their signing form (input scripts blanked out).

In order to retain the ability to prove the inclusion of a transaction in a block either using the transaction hash or the transaction identifier, the Merkle tree ideally would have contained two leaf nodes for each transaction: one for the hash, and another for the ID.

https://www.reddit.com/r/btc/comments/69s2wf/the_right_way_to_fix_transaction_malleability/
____________________________________________________________________________________








