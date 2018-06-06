![](https://i.imgur.com/aIkTxII.png)

**STEP 1 : Make the Masternode Collateral Deposit**

Open and Run the Graphcoin wallet.

Go to Help -> Debug Console.

In the Console window enter `getaccountaddress 0` and copy the result.

This is your MASTERNODE DEPOSIT ADDRESS, where you will deposit the coins to create a masternode.

Pay exactly 5,000 GRPH to this address. Verify the transaction fees are in addition to your 5,000 GRPH being sent.  The transaction should look something like `Total Amount = 5,000.0023 GRPH`

**STEP 2 : Create your masternodeprivkey**

Open the debug console and type `masternode genkey` and press enter.

Copy the key to a notepad for use when you build your masternode.  The private keys are used for voting and identify you as the real owner so don’t share them.

**STEP 3 : txhash and outputindex**

Wait until your 5,000 GRPH transaction has 15 confirmations.

Go to the debug console and type `masternode outputs` and press enter.

Copy the `txhash` and `outputindex` ("0" or "1") to a notepad.


**STEP 4 : Creating the Masternode**

Go to the "Masternodes" tab, and click on the "Create" button at the top.

Create an alias.  This can be anything, i.e. "MN1".

Enter the IP and Port (7119) of your Windows machine, i.e. 159.148.2.1:7119

Add your Masternode Private Key

Finish with the `txhash` and `outputindex` (0 or 1)


**STEP 5 : Start your Masternode**

Click the "Start All" button in the Masternodes tab of your wallet. If they don’t appear press the "start all" or “update” button below. The status may say “Not in Masternode list” for a few hours until the network validates your MN and propagates the updates to the list.


Congratulations, your masternode is now running.

Now click the Masternodes menu item.  All masternodes need to be active for a certain amount of blocks before they are recognized by the network and eligible for rewards.  I would give it a few hours.

***

**You can set up monitoring for your new masternode here:  https://masternodes.online/monitoring**

For assistance, please swing by our [#masternode-help](https://discord.gg/WaFrPCj) channel on Discord.