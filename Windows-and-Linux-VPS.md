![](https://i.imgur.com/lEyR9Lo.png)

**Windows + Cold Control Wallet with Hot Linux VPS Masternode**

The wallet containing the coins does not have to be exposed and can run on your local computer. It does not have to run all the time and you are not vulnerable to someone hacking your VPS.

We will create an address, private key and transaction for each masternode (MN in the following) and show the necessary steps for configuration.

Download and run your Windows control wallet.

Open Console: Tools → Debug window

Type `getaccountaddress MN1` and press Enter. This is the address your masternode will be affiliated to.

Send exactly 5,000 coins to the created MN address. Click on `add recipient` to add lines so you can send to all nodes in one transaction.

**masternodeprivkey**

Open the debug console and type `masternode genkey` and press enter.

Copy the output key to a notepad for use when you build your VPS server.  The private keys are used for voting and identify you as the real owner so don’t share them.

**Getting a VPS**

For the cold wallets you first need a linux VPS. We have a free $100 offer from [Digital Ocean](https://try.digitalocean.com/performance/?utm_source=facebook&utm_medium=paid_social&utm_campaign=Zammo_US_Paid_Social_LAL_PricePerf).  You can use their $5/month 

![](https://i.imgur.com/bK5YsCp.png)

Choose **Ubuntu 16.04.4 x64**

Connect to the Server using [PuTTY](https://putty.org/)

You can find username [root] and password in the email Digital Ocean sends you after creating the instance.

_Note: pasting your clipboard is “right click” in PuTTY_

**Automatic server installation and setup**

Download and execute script on VPS:

`wget https://raw.githubusercontent.com/Graphcoin/source/master/script/ubuntu_setup.sh`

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

The status should be `Masternode is Running` This is the indicator the network acknowledged it. Check below to see if its running on the MN wallets.

To check on your masternode status: `graphcoind masternode status`

The correct status you should see is `9`.  If you see anything else, allow it to run for an hour, and check back.  If you still see a status that's not `9`, find us on [Discord](https://discord.gg/WaFrPCj) and we'll help you troubleshoot.

**Back to Windows - masternode.conf**

Now create (or open) `masternode.conf` located under %appdata%\Roaming\Graphcoin on the Windows machine you're running your cold control wallet on.

We will now add a Line for each MN with the following Format:

Begin by entering and alias IP:port

Alias: The name of the MN receiving address (we named them MN1, MN2, …)

IP: The static IP of your server (If you don’t have one scroll down to find out where to get one!)

Port: A port the MN will connect to. The port is fixed to 7119 and you need a separate IP (VPS) for each running node!

You cannot have more than one node per IP make sure the port is 7119.

**masternodeprivkey**

Add the private key you used earlier for the VPS server.

**txhash and outputindex**

Next we'll add `txhash` and `outputindex`. Go to the debug console again, type `masternode outputs` and press enter.

If you send the coins in one transaction the “txhash” will be the same. If you add a masternode later, another tuple will be added. So every masternode has a unique pair of `txhash` and `outputindex`.

Copy the `txhash` and `outputindex` (either 0 or 1) to the config file.  Save the file and restart the wallet.

**Start your Masternode**

Verify your MN is shown in the Masternodes tab of your wallet. If they don’t appear press the "start all" or “update” button below. The status may say “Not in Masternode list” for a few hours until the network validates your MN and propagates the updates to the list.


**Adding more Masternodes**

If you want to setup more masternodes just repeat all the steps. Remember that as the port is fixed to 7119 you will need another VPS instance for each node. On the GUI you can just repeat all the steps and add a new line into the masternode.conf. The controller wallet can hold any number of masternodes as its just a remote. The masternodes actually run in the wallets you setup on the linux instances!

**Staking and Masternodes**

You can unlock your GUI wallet for staking if you want. This gives some extra rewards but the wallet has to run all the time for that to happen. If you don’t want additional staking rewards you can close the GUI wallet after the MNs are in a running state.

***

**You can set up monitoring for your new masternode here:  https://masternodes.online/monitoring**

For assistance, please swing by our [#masternode-help](https://discord.gg/WaFrPCj) channel on Discord.