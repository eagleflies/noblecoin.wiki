## Preliminary steps - installation of noblecoind from current (non-PoS) wallet and how to run it.
 1. Check if you have current (non PoS) version of wallet installed. If not download it from [webpage](http://www.noblemovement.com/downloads/NobleCoin-Qt-v1.0.zip) and unpack.
 2. Click on 'Start' button and type '_cmd_' in 'Search programs and files'. This should start console in windows.
 3. Now we are going to start _noblecoind_ using console. This is preferred way since you are going to see what error occurred if anything wrong happened. You need to know in which directory '_noblecoind_' is located and run it from console: '_C:/[path_to_noblecoind]/noblecoind_'.
 4. If something goes wrong chances are you need to modife 'noblecoin.conf. Below you can see an example:
```
      rpcuser=noblecoinrpc
      rpcpassword=AWGYwQbUpsyS51UEe89g9U6AF7xFmgpBH2hDy2L8CBsD
      server=1
```

## Preliminary - installation of script and Perl interpreter if needed
 1. Script '_getkeys.pl_' is part of PoS wallet. It resides under _/contrib/wallettools/_ subdirectory. You can download  [eagle.zip](https://github.com/eagleflies/noblecoin/archive/eagle.zip) file containing source code of whole wallet or copy-paste  [script file](https://github.com/eagleflies/noblecoin/blob/63b7d71fd00cf0cc4b47cec97ba47e5d15a70e0d/contrib/wallettools/getkeys.pl)
 2. Script is written in perl so you need Perl interpretter to run it. If you are under windows chances you have it are slim, but let us make sure:
 3. Click on 'Start' button and type 'cmd' in 'Search programs and files'. This should start console under windows.
 4. Type '_perl -v_' and see what it produces. If there was an error you need to install Perl interpretter. If you have it then go to point [6].
 5. Go to [Strawberry perl website](http://strawberryperl.com/) and choose either 32/64 bit version depending on your Operating System. Download and install it.
 6. Execute once more 'perl -v'. This should now show you which version of Perl was installed.
 
## Importing private keys with script's help
 * Make sure preliminary steps are met: noblecoind from non-PoS wallet is running, '_getkeys.pl_' and Perl interpreter are installed, also make sure to unlock your wallet if it is encrypted.
 1. Start '_cmd_' console
 2. Execute script typing '[path_to_getkeys.pl] [path_to_noblecoind] -> this has to be noblecoind from non-PoS wallet, same one you have just started. 

This should produce an output like that:
```
C:\deps>get_keys.pl C:\deps\NobleCoin-Qt-v1.0\noblecoind.exe
Found 2 transactions.
Found 2 addresses.
----------------------
This is list of commands you need to run in PoS wallet
 
importprivkey P4wqiJQmXcFR6Jc47goUxyUaXmhUHKFsZ1tWtDhTodEzVd2etBWr
importprivkey P9FSWfsr5ehHjUJgHSSpCZkJEWgNSvyEhk3kGM2NUxBPp9v5dhhX
 
```

 3. Now it is time to stop noblecoind belonging to non-PoS version of wallet which is running in background and start new PoS wallet. To do this either issue 'noblecoind stop' command from console or simply press 'Ctrl-C' to kill the noblecoind.
 4. **Start 'noblecoin-qt' belonging to PoS wallet**.
 5. Open console in 'noblecoin-qt' and issue 'importprivkey' commands produced by script. 
 6. You should see your full balance.