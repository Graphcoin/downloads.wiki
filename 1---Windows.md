![](https://i.imgur.com/aIkTxII.png)

Open and Run the Graphcoin wallet for the first time. In the lower left hand corner of the User Interface, you will see “Synchronizing with network” and other sync messages each time you open your Graphcoin Wallet. If there is a problem synchronizing, it may say “No Block Source Available” instead. If this happens, just close and re-open the wallet until it synchronizes

Go to Help -> Debug Console.

In the Console window enter getaccountaddress 0 and copy the result.

This is your MASTERNODE DEPOSIT ADDRESS, where you will deposit the coins to create a masternode.

Pay 5,000 GRPH exactly into this address. Verify the transaction fees are in addition to your 5,000 GRPH being sent.  The transaction should look something like "5,00

Go to RUN -> %appdata% -> Common Files -> Graphcoin Folder -> Open Wallet Configuration File. Open the file in Note and paste the following two lines.Config file is located as graphcoin.conf

masternode=1

masternodeprivkey=

rpcuser=user

rpcpassword=ytoi0s3xuTqrVrF

rpcallowip=127.0.0.1

daemon=1

server=1

listen=1

port=7119

rpcport=7119

In the Console Debug window enter "masternode genkey" and copy the result. This is your MASTERNODE PRIVKEY. This is your MASTERNODE PRIVKEY.

Go back to the config file in Notepad and paste your privkey after the equals sign of “masternodeprivkey=”. Now save and close the file. Close the wallet by going to File -> Exit. Go to firewall settings and add 7118 in the incoming port list. windows firewall -> Advance settings -> Inbound Rules -> NewRule(Right side) -> Port -> 7119

Open the Graphcoin Wallet again by running Graphcoin-qt.exe. This is how you will always start the wallet going forward.

Go to Help -> Debug Console. Enter "masternode start". You will see the response “Masternode started successfully”.

Congratulations, your masternode is now running.

Now click the Masternodes tab that is now visible. All masternodes need to be active for a certain amount of blocks before they are recognized by the network and eligible for rewards.