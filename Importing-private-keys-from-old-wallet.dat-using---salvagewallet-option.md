# This is recommended and by far easiest procedure
1. just in case **backup real non-PoS wallet.dat**
2. if your real non-POS wallet.dat is encrypted -salvagewallet is not going to work. You need to follow either https://github.com/eagleflies/noblecoin/wiki/Manual-way-of-importing-private-keys or https://github.com/eagleflies/noblecoin/wiki/Importing-private-keys-using-a-script
3. make sure all Noblecoin wallets are closed
4. copy wallet.dat from non-PoS config directory (if during copying system asks you if you want to overwrite please confirm)
 1. [Windows 7] from _C:\Users\username\Appdata\Roaming\Noblecoin_ into _C:\Users\username\Appdata\Roaming\NoblecoinPOS_
 2. [Linux] from _~/.noblecoin_ into _~/.noblecoinPOS_ 
5. Start PoS-wallet 
 1. [Windows 7] start **_'cmd'_** and run **_noblecoin-qt -salvagewallet_** 
 2. [Linux] run **_noblecoind -salvagewallet_**
6. If you do not see any errors go and check if balance displayed by new PoS-wallet is same as was on old one.


