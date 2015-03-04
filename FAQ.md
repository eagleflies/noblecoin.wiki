Q: I have created receival address in new wallet (PoS), then I went to old wallet (non PoS) and sent money to this exact address. Now I do not see money in any of my wallets. Is the money lost?

A: You made a mistake since **it is not possible to send money directly from non-PoS wallet into PoS-wallet** but money is not lost. Please follow following steps to get access to your coins:
1. Open new wallet (PoS). Copy this address. Open console and type 'dumpprivkey [address]'. You should see private key. Copy this private key somewhere - notepad?
2. Close new wallet (PoS).
3. Open old wallet (non-PoS) go to console and type 'importprivkey [address]'. You should see your balance back to normal now. 

***

Q: I have just started my wallet for first time and **it does not sync**. Do you know if anyone had to do anything to make the wallet sync?

A: Your client should discover addresses of other clients via IRC. But this can take some time as sometimes client fails when connecting to IRC server and needs to wait to re-try. If you do not want to wait close the client and start it again using command 
```
   noblecoin-qt -addnode=104.236.195.137'
```

***

Q: I am not sure if I should try **PoW mining** as my computer is not that powerful.

A: Please try it. Our PoW difficulty is quite low which means even with low end machine you should be able to mine a block from time to time.

***

Q: the importing the .dat thing scares me slightly! plus my funds aren't here and are encrypted! I still don't quite get how it works. I think **what I don't understand is that will my funds be moved to the new blockchain, or exist on both**

A: the way it works is

1. you had some funds on PoW blockchain

2. new PoS blockchain was started and premine was made

3. we took snapshot of PoW blockchain at height #534500 (approx. at 5PM GMT on 4th of March)

4. premine was used to distribute funds on new blockchain

5. same addresses are used on new blockchain

6. so when you import private keys into new wallet you get access to your funds and you should see exactly same number of coins. however both blockchains are independent. 



