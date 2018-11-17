- [https://www.cryptocompare.com/coins/guides/what-is-a-kimoto-gravity-well-dark-gravity-wave-or-digishield/](https://www.cryptocompare.com/coins/guides/what-is-a-kimoto-gravity-well-dark-gravity-wave-or-digishield/)

- [https://medium.com/@Mengerian/dgenr8s-difficulty-adjustment-algorithm-explained-e77aa47eb281](https://medium.com/@Mengerian/dgenr8s-difficulty-adjustment-algorithm-explained-e77aa47eb281)

- [https://ethereum.stackexchange.com/questions/5913/how-does-the-ethereum-homestead-difficulty-adjustment-algorithm-work](https://ethereum.stackexchange.com/questions/5913/how-does-the-ethereum-homestead-difficulty-adjustment-algorithm-work)

- [https://dltlabs.com/how-difficulty-adjustment-algorithm-works-in-ethereum/](https://dltlabs.com/how-difficulty-adjustment-algorithm-works-in-ethereum/)

- [https://medium.facilelogin.com/the-mystery-behind-block-time-63351e35603a](https://medium.facilelogin.com/the-mystery-behind-block-time-63351e35603a)


Difficulty Adjustment Algorithms

DGW uses multiple exponential moving averages and a simple moving average to achieve the smoother difficulty re-target mechanism.


Ethereum difficulty adjustment algorithm

In order to calculate the difficulty of the new block, this function needs following input parameters:


time – Proposed time of formation of new block

parentTime – Time of formation of parent Block

parentNumber – Parent block, block number.

parentDiff – Difficulty of parent block

Formula

block_time=current_block_timestamp — parent_block_timestamp
current_block_difficulty = parent_block_difficulty + (parent_block_difficulty // 2048) * max(1 — (block_time// 10), -99) + int(2**((current_block_number // 100000) — 2))


1. First, difference between time of formation of parent block and new block is calculated.

 

2. Output of step 1 is then divided by 10 and integer of it is stored. This is done to create ranges. If output of step 1 is between 1 – 9 then output of this step will be 0. If output of step 1 is between 10 – 19 then output of this step will be 1. If output of step 1 is between 20 – 29 then output of this step will be 2 and so on.

 

3. From step above various ranges gets created. Now in order to create three ranges we will subtract 1 from output of step 2. The three ranges will be either +ve, zero or –ve. If you see it carefully then output of this step will be +ve when output of step 1 is between 0 – 9, zero when output of step 1 is between 10 – 19 and –ve when output of step 1 is anything more than 20.

 

4. Now compare output of previous step with -99 and if it is even lesser than -99 then set it as -99. This is done to limit the smallest possible value of step 3, otherwise keep the value of output of previous step as is.

 

5. Next we divide the parent block difficulty by the difficulty bound divisor, whose value is 2048.

 

6. Multiply output of step 4 with step 5. This will give the difference of difficulty of new block with old parent block. Depending is this value is +ve then difficulty will increase and if this value is –ve then then new difficulty will decrease.

 

7. Now add output of step 6 to parent difficulty and result will be the difficulty of the new block.

 

8. Once difficulty is calculated, a check is made to make sure that difficulty calculated is at least more than the minimum threshold value of 131072.

 

9. Before returning the difficulty, check is done that if block number is more than 200,000 then “The Bomb” logic is applied to increase the difficulty exponentially.

 

10. In order to increase the difficulty exponentially, new block number is calculated by adding one to the parent block number.

 

11. Now new block number is divided by 100,000.

 

12. If new block number is more than 200,000 then output of step 11 is subtracted from 2.

 

13. Now exponentially increased difficulty delta is calculated by doing following calculation: 2 ^ output of step

14. And new difficulty is calculated by adding output of previous step to the difficulty calculated in step 7.
 