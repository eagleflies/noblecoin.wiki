# Mainnet tests
Tests consist of two separate parts:
 1. Verification if PoS II and all the wallet's functionality works fine.
 2. Verification if balances from current blockchain are correctly distributed over new blockchain.

## PoS II tests
 1. Really brief explanation how PoS works for people who do not know anything - PoS creates transactions in process called staking. Each online wallet containing coins participates in it. Two things matter: amount of coins in each transaction and how long coins are kept. In "standard PoS" for each address _amount_of_coins_ is simply multiplied by _time_ and this produces _stakeweight_. The higher _stakeweight_ the higher chance staking will occur. This can lead to security issues if big amounts of coins were sent in few transactions since each transaction (even if big) stakes only once in a while. So if few big holders do not have their coins spread over multiple transactions an attacker may be able to stake small quantities over long periond of time and be able to attack the network with less than 1% of coins. 

PoS II addresses this issue by providing incentive for big transactions to be spread over several transactions not bigger than 2 000 000 of coins which is 0.1% of total amount. 