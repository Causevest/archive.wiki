I've found a deep research of this issue. 
https://fc15.ifca.ai/preproceedings/bitcoin/paper_9.pdf

And their technique for fix malleability is Bitcoin-based timed commitment scheme that which is a protocol that is secure even against the malleability attacks and resistant to the transaction malleability. So use the CS protocol instead of standard Fuse transaction. The special property of this commitment scheme is that the users can specify a time _t_ for open the commitment. 

This is schema of this protocol.
![](https://ibb.co/jKK8NK)

Links:
https://eprint.iacr.org/2013/784.pdf
https://www.quaxio.com/Bitcoin_Transaction_Malleability_in_2018.pdf


