# A. Procedure to get access to your money on PoS wallet:
 1. Start your PoW wallet and go to console
 2. If wallet is encrypted run "_walletpassphrase password 900_". 900 means how long the wallet should be  unlocked in seconds. You may put bigger number there.
 2. enter "_listunspent_" - this command provides list of all incoming transactions 
 3. for each transaction run "_gettransaction transaction_id_" 
 4. for each address produced by "_gettransaction_" run "_dumpprivkey address_"
 5. put all private keys into text file. do not save this file. just keep it open for a while. 
 6. close PoW wallet
 7. start PoS wallet and go to console
 8. type 'importprivkey priv_key' for each key from text file
 9. after you finish importing all private keys your PoS wallet should show same balance as your PoW wallet. please let me know if you notice any difference

# B. Slightly modified manual procedure
 1. Start your PoW wallet and go to console
 2. If wallet is encrypted run "_walletpassphrase password 900_". 900 means how long the wallet should be  unlocked in seconds. You may put bigger number there.
 2. enter "_listreceivedbyaddress 1 true_" - this produces list of both empty and non empty addresses in your wallet
 3. [ REMOVED ]
 4. for each address produced by "_listreceivedbyaddress_" run "_dumpprivkey address_"
 5. put all private keys into text file. do not save this file. just keep it open for a while. 
 6. close PoW wallet
 7. start PoS wallet and go to console
 8. type 'importprivkey priv_key' for each key from text file
 9. after you finish importing all private keys your PoS wallet should show same balance as your PoW wallet. please let me know if you notice any difference

# A1. Detailed manual procedure A

1 - Start current Noble wallet (PoW)

2 - Click on 'Help'
![](http://s4.postimg.org/xba99nfpp/image.png)

3 - Click on 'Console'
![](http://s24.postimg.org/5i3p2feh1/image.png)

4 - Here you can see list of all commands available (output of 'help' command)
![](http://s24.postimg.org/ausjgk2dh/image.png)

5 - Type 'listunspent' command which is going to show list of all transactions which you received
![](http://s24.postimg.org/pukw4ej9h/image.png)

6 - Now you should see list of transactions. In my case there were two transactions (notice numbers '1' and '2' in blue color). For each row starting with 'tx' you need to issue command 'gettransaction' which returns 'address'. Then type 'dumpprivkey' for each address.
![](http://s22.postimg.org/jui0wvmtt/b71.png). 

7 - I have used 'notepad' as a temporary storing place for private keys.
![](http://s27.postimg.org/5wnwrtdtf/b111.png)

8 - Close noblecoin-qt when all private keys are gathered.

9 - Start noblecoin-qt PoS version. 
![](http://s15.postimg.org/ai9gmnl4r/b12.png)

10 - Go to 'console' and for each private key issue 'importprivkey' command
![](http://s4.postimg.org/ksd4flky5/b151.png)