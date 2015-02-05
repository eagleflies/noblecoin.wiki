## Preliminary steps - installation of noblecoind from current (non-PoS) wallet and how to run it.
 1. Check if you have current (non PoS) version of wallet installed. If not download it from [webpage](http://www.noblemovement.com/downloads/NobleCoin-Qt-v1.0.zip) and unpack.
 2. Click on 'Start' button and type 'cmd' in 'Search programs and files'. This should start console in windows.
 3. Now we are going to start noblecoind using console. This is preferred way since you are going to see what error occurred if anything wrong happened. You need to know in which directory '_noblecoind_' is located and run it from console: '_C:/[path_to_noblecoind]/noblecoind_'.
 4. If something goes wrong chances are you need to modife 'noblecoin.conf. Below you can see an example:
```
      rpcuser=noblecoinrpc
      rpcpassword=AWGYwQbUpsyS51UEe89g9U6AF7xFmgpBH2hDy2L8CBsD
      server=1
```

## Preliminary - installation of script and Perl interpreter if needed
1. Script '_getkeys.pl_' is part of PoS wallet. It resides under _/contrib/wallettools/_ subdirectory. You can download  [eagle.zip](https://github.com/eagleflies/noblecoin/archive/eagle.zip) file containing source code of whole wallet or copy-paste  [script file](https://github.com/eagleflies/noblecoin/blob/63b7d71fd00cf0cc4b47cec97ba47e5d15a70e0d/contrib/wallettools/getkeys.pl)

 1. Script is written in perl so you need Perl interpretter to run it. If you are under windows chances you have it are slim, but let us make sure:
 2. Click on 'Start' button and type 'cmd' in 'Search programs and files'. This should start console under windows.
 3. Type '_perl -v_' and see what it produces. If there was an error you need to install Perl interpretter. If you have it then go to point [6].
 4. Go to [Strawberry perl website](http://strawberryperl.com/) and choose either 32/64 bit version depending on your Operating System. Download and install it.
 5. Execute once more 'perl -v'. This should now show you which version of Perl was installed.
 
## Importing private keys with script's help
 * Make sure preliminary steps are met: noblecoind from non-PoS wallet is running, '_getkeys.pl_' and Perl interpreter are installed
 