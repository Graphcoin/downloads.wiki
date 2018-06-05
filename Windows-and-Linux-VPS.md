![](https://i.imgur.com/lEyR9Lo.png)

**Controller-Cold-Setup**

The wallet containing the coins does not have to be exposed and can run on your local computer. It does not have to run all the time and you are not vulnerable to someone hacking your VPS.

We will create an address, private key and transaction for each masternode (MN in the following) and show the necessary steps for configuration.

Download and run your Windows control wallet.

Open Console: Tools → Debug window

Type `getaccountaddress MN1` and press Enter. This is the address your masternode will be affiliated to.

Send exactly 5,000 coins to the created MN address. Click on `add recipient` to add lines so you can send to all nodes in one transaction.

Now create (or open) `the masternode.conf` located under %appdata%\Roaming\Graphcoin.

Make sure you have the right extension.

We will now add a Line for each MN with the following Format:

*Begin by entering and alias IP:port

*Alias: The name of the MN receiving address (we named them MN1, MN2, …)

*IP: The static IP of your server (If you don’t have one scroll down to find out where to get one!)

*Port: A port the MN will connect to. The port is fixed to 7118 and you need a separate IP (VPS) for each running node!



You cannot have more than one node per IP make sure the port is 7118. If you don’t have a linux VPS by now please scroll down to “Get a Linux VPS first”

Next we get the “masternodeprivkey“.

*Open debug console again, type “masternode genkey” and press enter.



*Copy the output keys to the config.
The private keys are used for voting and identify you as the real owner so don’t share them

Next we will add txhash and outputindex. Go to the debug console again, type “masternode outputs” and press enter.


*If you send the coins in one transaction the “txhash” will be the same. If you add a masternode later, another tuple 
 will be added. So every masternode has a unique pair of txhash and outputindex

*Copy the information to the config file (Make sure you don’t forget the index!)


 _This is what your config should finally look like_
Save the file and restart the wallet.


Verify now that your MN are shown in the Masternodes tab. If they don’t appear press the “update”-Button below. It will say “Not in Masternode list” for now.

Part 2
Getting a VPS
For the cold wallets you first need a linux VPS. You can get very cheap ones for 5$ here: https://www.vultr.com/. These can run around 3 different MNs so you can use them for other coins too! The more isolation you have the less likely you are hit big by a server outage so don’t put to many eggs in one basket. After registration you get to the Dashboard. You have to do the first payment with something else then Bitcoin. After the first payment you can pay the servers in BTC.

Deploy the server


Hit the plus top right to add new instances



Choose a region near you. It does not really matter.

*As “Server Type” choose Ubuntu and klick 16.04 (Important don’t take 17.10!)

*As Server Size choose the 5$ instance with 1GB Ram. If available you can choose the 2.50$ one if you only want to run only one node on it.

*Scroll down and give the node a name.

*After that click “Deploy now” in the overview you should see this:



Connect to the Server.

*You will need some SSH tool connect. I use “Royal-TS” to manage several connections at once. It’s a bit harder getting used too but has real value.

*To connect with “putty” a basic tool refer to this link

*You can find username (root) and password when you click on the newly created instance. The installation has to finish before!

*Note: pasting your clipboard is “right click”

Part 3
Automatic server installation and setup.
Download and execute script on VPS:

wget https://raw.githubusercontent.com/Realbityoda/Deviant/master/deviant_install.sh

chmod 777 deviant_install.sh

./deviant_install.sh


This process is interactive and takes several minutes. Enter y and press enter when you first setup the server. All dependencies and needed programs will be installed (takes ~10-30 minutes for compilation)



Enter the the servers IP address (199.247.18.186 in my case) This is the one you configured before and the IP address of the Linux server.



Enter masternode key which you configured before in the desktop wallet

If you made an error when typing the interactive stuff: ctrl+c and restart the script!

Part 4
Controlling the Masternode
The script from the last step already started the daemon on VPS.


To see if everything works type “Deviantd getinfo”

You can see the amount of blocks here. Wait till its fully synced till the next step

If sync is finished go to your desktop wallet and start MNs in the masternode tab (unlock wallet before).




The status should be “Masternode is Running.” now. This is only an indicator that the network acknowledged it. Check below to see if its running on the MN wallets!

See if node is running: “Deviantd masternode status”


If you see this status your node is successfully running and you can close the controller wallet! The not capable reason can be ignored. Its important you see status = 9

Any status that is not 9 means the node is NOT running correctly! If status is 9 you can ignore the error message there!

Part 5
Adding more Masternodes
If you want to setup more masternodes just repeat all the steps. Remember that as the port is fixed to 7118 you will need another VPS instance for each node. On the GUI you can just repeat all the steps and add a new line into the masternode.conf. The controller wallet can hold any number of masternodes as its just a remote. The masternodes actually run in the wallets you setup on the linux instances!

Part 6
Staking and Masternodes
You can unlock your GUI wallet for staking if you want. This gives some extra rewards but the wallet has to run all the time for that to happen. If you don’t want additional staking rewards you can close the GUI wallet after the MNs are in a running state.