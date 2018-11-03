![](https://i.imgur.com/QmNo54Y.png)

Step-by-step guide for starting multiple masternodes (3 masternodes in this example)


**Requirements**

Graphcoin wallet running on your local computer with at least 5,000 GRPH for every masternode
with static IP with open ports for masternodes.  Disable staking by typing `staking=0` in your graphcoin.conf files for each MN directory.

GRPH Masternode port: 22629


**STEP 1 : Preparing your masternodes**

1 - Choose the place where you will hold your masternode directories (you need 1Gb free space for every masternode)

2 - Create folder `GraphcoinMN1`

3 - Copy file `Graphcoin-qt.exe` in folder `GraphcoinMN1`

4 - Create in folder `GraphcoinMN1` new folder `data`

5 - Copy file in blocks -> `blk0001.dat` and folder `database` in created folder `data`

6 - Rename `Graphcoin-qt.exe` to the `Graphcoin-mn1.exe`

7 - Press Win+R and type `cmd` and press Enter

8 - Now type

`echo start Graphcoin-mn1.exe -datadir=./data > %homepath%/Desktop/startmn1.cmd`

9 - Move file `startmn1.cmd` from Desktop to the `GraphcoinMN1` folder

10 - Repeat the process from step 2 for each masternode you want to create, changing mn1 to mn2, mn3

11 - Run startmn1.cmd, startmn2.cmd and startmn3.cmd, wait for all wallets to completely load and sync with the blockchain

12 - You can exit from each running masternode wallet

**STEP 2 : Preparing the controller wallet**

1 - Open your main wallet where you have your GRPH coins

2 - Go to the Receive tab

3 - Press the button "New address" and enter "Masternode 1" in Label (do not check "Stealth address")

4 - Press the button "New address" and enter "Masternode 2" in Label (do not check "Stealth address")

5 - Press the button "New address" and enter "Masternode 3" in Label (do not check "Stealth address")

6 - Send to each new masternode address exactly 5,000 GRPH with a single transaction.  There will be a nominal transaction fee in addition to the 5,000 GRPH - it'll look something like `5,000.0023 GRPH`.

7 - Wait for 15 confirmations of the 5,000 GRPH transaction and then go to the Debug console.

8 - Type the command `masternode genkey` and write down the generated key (this is your masternode private key).

9 - Type the command `masternode outputs` and write down the txhash (this is your masternode tx) and digit after ":" (this is the output index, either a "0" or "1").

You will get 3 outputs that look something like - 

`{ "60835a7d867d335434925c32f38902268e131e99a5821557d3e77f8ca3829fd8" : "0", "60835a7d867d335434925c32f38902268e131e99a5821557d3e77f8ca3829fd8" : "1", "60835a7d867d335434925c32f38902268e131e99a5821557d3e77f8ca3829fd8" : "2" }`

10 - Go to the Masternodes tab and switch to the "My Masternodes" section

11 - Press the "Create" button 

12 - Enter "Alias" - "MN1" (do not use spaces and special charatcers)

13 - Enter "Address" - "YOUREXTERNALIP:PORT" (your external ip and port 22629 for the masternode)

14 - Enter "Privkey" - masternode private key you generated with `masternode genkey`

15 - Enter "TxHash" - masternode tx from the `masternode outputs` command

16 - Enter "Output Index" - outputindex from the `masternode outputs` command (either "0" or "1")

17 - Press "Ok"

18 - Repeat the process from step 6 for MN2 and MN3 renaming MN1 to MN2 and MN3 and changing port When you get to step 7 `masternode outputs` in second time you will see 2 lines with txhash and index. You must choose the First line with txhash for MN1 second for MN2 third for MN3.

19 - Press "Update" and you will see all three masternodes in the list with status `Not in the masternode list`. Steps 8-18 creates `masternode.conf`. You can skip this steps and create it by yourself. The contents of the conf file look like - 

ALIAS IP:PORT PRIVKEY TXHASH OUTPUTINDEX One line - one masternode config


**STEP 3 : Configuring your masternodes**

1 - Go to "GraphcoinMN1/data" folder

2 - Open `graphcoin.conf` in Notepad

3 - Type:

`port=PORT masternode=1 masternodeaddr=IP:PORT masternodeprivkey=PRIVKEY`

4 - Replace PORT with port for your Masternode 1, IP:PORT with your external white ip and the same port for you Masternode 1

5 - Replace PRIVKEY with masternode private key you generated with `masternode genkey` in controller wallet for Masternode 1

6 - Save it and repeat process for Masternode 2 and Masternode 3.


**STEP 4 : Starting masternodes**

1 - Now you can restart all your masternodes by executing the file "startmn1.cmd", "startmn2.cmd" and "startmn3.cmd"

2 - Go to controller wallet, check that your coins in Masternode 1, 2 and 3 addresses have at least 15 confirmations.

3 - Go to Masternodes

4 – Press "Start All"


***

**You can set up monitoring for your new masternode here:  https://masternodes.online/monitoring**

For assistance, please swing by our [#masternodes](https://discord.gg/WaFrPCj) channel on Discord.