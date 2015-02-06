# This is recommended and by far easiest procedure
1. just in case **backup real non-PoS wallet.dat**
2. copy wallet.dat from non-PoS config directory 
 1. [Windows 7] from _C:\Users\username\Appdata\Roaming\Noblecoin_ into _C:\Users\username\Appdata\Roaming\NoblecoinPOS_
 2. [Linux] from _~/.noblecoin_ into _~/.noblecoinPOS_ 
3. Start PoS-wallet using either **_noblecoin-qt -salvagewallet_** or **_noblecoind -salvagewallet_**
4. If you do not see any errors go and check if your balance displayed by new PoS-wallet is same as was on old one.


