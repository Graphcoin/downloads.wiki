![](https://i.imgur.com/eMPaLgM.png)

**STEP 1 : Make the Masternode Collateral Deposit**

Open and Run the Graphcoin wallet.

Disable staking by typing `staking=0` in your graphcoin.conf file in the main GraphcoinCore directory.

Go to Tools -> Debug Console.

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

Go to Tools -> "Open Masternode Configuration File"

Create an alias. This can be anything, i.e. "MN1".

Enter the IP and Port (22629) of your Windows machine, i.e. 159.148.2.1:22629

Add your Masternode Private Key.

Finish with the txhash and

outputindex (0 or 1)

Example: MN1 159.148.2.1:22629 93HaYBVUCYjEMeeH1Y4sBGLALQZE1Yc1K64xiqgX37tGBDQL8Xg 2bcd3c84c84f87eaa86e4e56834c92927a07f9e18718810b92e0d0324456a67c 0

Once you've added the new line containing your masternode information, save the notepad file and restart your wallet.


**STEP 5 : Start your Masternode**

Click the "Masternodes" button, select your new masternode and click the "Start alias" button. The status should now say "ENABLED". You will start receiving MN rewards once your masternode information has fully propagated the masternode list which should take a few hours. If it's been more than a day, your status says ENABLED but you still haven't received any rewards, please visit us in Discord for Tech Support.

Congratulations, your masternode is now running.

***

**You can set up monitoring for your new masternode here:  https://masternodes.online/monitoring**

For assistance, please swing by our [#masternodes](https://discord.gg/WaFrPCj) channel on Discord.