![](https://i.imgur.com/lEyR9Lo.png)

**STEP 1 : Send the 5,000 GRPH Masternode Collateral**

The wallet containing the coins does not have to be exposed and can run on your local computer. It does not have to run all the time and you are not vulnerable to someone hacking your VPS.

We will create an address, private key and transaction for each masternode (MN in the following) and show the necessary steps for configuration.

Download and run your Windows control wallet.

Open : Tools → Debug Console

Type `getaccountaddress MN1` and press Enter. This is the address your masternode will be affiliated to.

Send exactly 5,000 coins to the created MN address. Click on `add recipient` to add lines so you can send to all nodes in one transaction.


**STEP 2 : masternodeprivkey**

Open the debug console and type `masternode genkey` and press enter.

Copy the output key to a notepad for use when you build your VPS server.  The private keys are used for voting and identify you as the real owner so don’t share them.


**STEP 3 : Getting a VPS**

For the cold wallets you first need a linux VPS. We have a free $100 offer from [Digital Ocean](https://try.digitalocean.com/performance/?utm_source=facebook&utm_medium=paid_social&utm_campaign=Zammo_US_Paid_Social_LAL_PricePerf).  You can use their $5/month 

![](https://i.imgur.com/bK5YsCp.png)

Choose **Ubuntu 16.04.4 x64**

Connect to the Server using [PuTTY](https://putty.org/)

You can find username [root] and password in the email Digital Ocean sends you after creating the instance.

_Note: pasting your clipboard is “right click” in PuTTY_

**Automatic server installation and setup**

Download and execute script on VPS:

`wget https://github.com/Graphcoin/source/tree/master/contrib/ubuntu_setup.sh`

`chmod 777 ubuntu_setup.sh`

`./ubuntu_setup.sh`

Enter your new server's IP address.

Enter the masternode key you configured in the desktop wallet.

If you made an error when typing the interactive stuff: `Ctrl+C` and restart the script!


**Controlling the Masternode**

The script from the last step already started the daemon on VPS.

To see if everything works type `graphcoind getinfo`

You can see the amount of blocks here. Wait till its fully synced till the next step

If sync is finished go to your desktop wallet and start MNs in the masternode tab (unlock wallet before).

The status should be `Masternode successfully started` This is the indicator the network acknowledged it. Check below to see if its running on the MN wallets.

To check on your masternode status: `./graphcoin-cli masternode status`

The correct status you should see is `4`.  Status `2`or `8` means the masternode is still syncing to the blockchain.  If you see anything else, allow it to run for an hour, and check back.  If you still see a status that's not `4`, find us on [Discord](https://discord.gg/WaFrPCj) and we'll help you troubleshoot.


**STEP 4 : Back to Windows - txhash and outputindex**

Next we'll find the `txhash` and `outputindex`. Go to the debug console again, type `masternode outputs` and press enter.

If you send the coins in one transaction the “txhash” will be the same. If you add a masternode later, another tuple will be added. So every masternode has a unique pair of `txhash` and `outputindex`.

Copy the `txhash` and `outputindex` to a notepad.


**STEP 5 : Creating the Masternode**

Go to Tools -> "Open Masternode Configuration File"

Create an alias.  This can be anything, i.e. "MN1".

Enter the IP and Port (22629) of your VPS server, i.e. 159.148.2.1:22629

Add your Masternode Private Key you used to set up the VPS server.

Finish with the `txhash` and 

`outputindex` (0 or 1)

Example: MN1 159.148.2.1:22629 93HaYBVUCYjEMeeH1Y4sBGLALQZE1Yc1K64xiqgX37tGBDQL8Xg 2bcd3c84c84f87eaa86e4e56834c92927a07f9e18718810b92e0d0324456a67c 0

Once you've added the new line containing your masternode information, save the notepad file and restart your wallet.

**STEP 6 : Start your Masternode**

Click the "Masternodes" button, select your new masternode and click the "Start alias" button. The status should now say "ENABLED".  You will start receiving MN rewards once your masternode information has fully propagated the masternode list which should take a few hours.  If it's been more than a day, your status says ENABLED but you still haven't received any rewards, please visit us in Discord for Tech Support.


**Adding more Masternodes**

If you want to setup more masternodes just repeat all the steps. Remember that as the port is fixed to 22629 you will need another VPS instance for each node. On the GUI you can just repeat all the steps and add a new line into the masternode.conf. The controller wallet can hold any number of masternodes as its just a remote. The masternodes actually run in the wallets you setup on the linux instances!


**Staking and Masternodes**

In order to stake the coins that are earned from your MN rewards, unlock the wallet and leave it running for at least 30 minutes.  The MN rewards will be generated when your control wallet is open OR closed, but staking requires you to leave your wallet on full-time.

***

**You can set up monitoring for your new masternode here:  https://masternodes.online/monitoring**

For assistance, please swing by our [#masternodes](https://discord.gg/WaFrPCj) channel on Discord.