Q: I have created receival address in new wallet (PoS), then I went to old wallet (non PoS) and sent money to this exact address. Now I do not see money in any of my wallets. Is the money lost?

A: You made a mistake since **it is not possible to send money directly from non-PoS wallet into PoS-wallet** but money is not lost. Please follow following steps to get access to your coins:
1. Open new wallet (PoS). Copy this address. Open console and type 'dumpprivkey [address]'. You should see private key. Copy this private key somewhere - notepad?
2. Close new wallet (PoS).
3. Open old wallet (non-PoS) go to console and type 'importprivkey [address]'. You should see your balance back to normal now. 