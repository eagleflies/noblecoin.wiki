Q: How to execute -salvagewallet under windows

A: My POW .dat with my coins in it caused the  POS qt to crash before it could load.  Here is what a friend of mine suggested to do which worked:

1. create a shortcut to the POS qt

2. right click the new shortcut and select properties

3. type **-salvagewallet** at the end TARGET field

 Here is an example of what it should look like:
 "C:\Users\Ghepetto\Desktop\noble\noblecoin-qt.exe" -salvagewallet

4. click the **shortcut** and all your coins should be there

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



