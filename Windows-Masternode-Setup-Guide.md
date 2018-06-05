![](https://i.imgur.com/aIkTxII.png)

**1.  Make the Masternode Collateral Deposit**

Open and Run the Graphcoin wallet.

Go to Help -> Debug Console.

In the Console window enter `getaccountaddress 0` and copy the result.

This is your MASTERNODE DEPOSIT ADDRESS, where you will deposit the coins to create a masternode.

Pay exactly 5,000 GRPH to this address. Verify the transaction fees are in addition to your 5,000 GRPH being sent.  The transaction should look something like `Total Amount = 5,000.0023 GRPH`

**2.  Configure your Masternode**

Go to RUN -> `[User]/AppData/Roaming/Graphcoin` -> Open Wallet Configuration File "graphcoin.conf" in Notepad.

Paste the following lines in the graphcoin.conf file -

`masternode=1
masternodeprivkey=
rpcuser=user
rpcpassword=ytoi0s3xuTqrVrF
rpcallowip=127.0.0.1
daemon=1
server=1
listen=1
port=7119
rpcport=7119`

In the Console Debug window enter `masternode genkey` and copy the result. This is your MASTERNODE PRIVATE KEY.

Go back to the config file in Notepad and paste your masternode private key after the equals sign of `masternodeprivkey=`. Now save and close the file. Close the wallet by going to File -> Exit. Go to firewall settings and add 7119 in the incoming port list.  Windows firewall -> Advance settings -> Inbound Rules -> New Rule(Right side) -> Port -> 7119

Open your Graphcoin Wallet.

Go to Help -> Debug Console. Enter `masternode start`. You will see the response `Masternode started successfully`.


Congratulations, your masternode is now running.

Now click the Masternodes menu item.  All masternodes need to be active for a certain amount of blocks before they are recognized by the network and eligible for rewards.  I would give it a few hours.

***

**You can set up monitoring for your new masternode here:  https://masternodes.online/monitoring**

For assistance, please swing by our [#masternode-help](https://discord.gg/WaFrPCj) channel on Discord.