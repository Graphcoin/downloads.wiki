![](https://i.imgur.com/KDmDpVO.png)

We have recommended best practices for staking GRPH, but this approach also applies to most Proof-of-Stake coins.

**STEP 1 : Download the GRPH wallet**  

The wallet has staking enabled by default.  You can verify this by going to Tools -> Debug Console -> and type `getstakingstatus`.  You should see `"staking status": true` as a result.

**STEP 2 : Create your staking address**

Under the "File" menu, click on "Receiving addresses...".  Create a new address for staking.

**STEP 3 : Configure Staking Split Threshold**

Under "Tools -> Debug Console" type `setstakesplitthreshold 100`


You should now see your coin inputs split with 100 GRPH under each input. This approach will allow your group of coins to come up more often in the staking rounds which will lead to more rewards per day. The wallet will self-balance the coin inputs as the rewards come in, and you can simply leave the wallet open and running to continue staking.

***

For assistance, please swing by our [#staking](https://discord.gg/MxpYB2t) channel on Discord.