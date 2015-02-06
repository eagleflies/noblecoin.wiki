# This is recommended and by far easiest procedure
1. copy wallet from non-PoS config directory 
 1. [Windows] from _C:\Users\username\Appdata\Roaming\Noblecoin_ into _C:\Users\username\Appdata\Roaming\NoblecoinPOS_
 2. [Linux] from _~/.noblecoin_ into _~/.noblecoinPOS_ 
2. Start PoS-wallet using either **_noblecoin-qt -salvagewallet_** or **_noblecoind -salvagewallet_**
3. If you do not see any errors go and check if your balance displayed by new PoS-wallet is same as was on old one.


