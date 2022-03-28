tldr: Join the [Agoric discord](https://agoric.com/discord) and make your request in the [#validator-1-bld](https://discord.com/channels/585576150827532298/946137891023777802) channel.

# Request 1 BLD

The Agoric blockchain is increasingly decentralized. Anyone can start a node that follows the chain, but in order to get into the market for top 100 validators that participate in consensus, they have to have at least 1 BLD so they can execute a `create-validator` transaction. Agoric encourages node operators to Request 1 BLD for this purpose.

_**Note that the process takes a few days to a week.**_

## How to request ?

[Setup your mainnet node](https://github.com/Agoric/agoric-sdk/wiki/Validator-Guide#mainnet-phase-0), make sure it's fully synced, once done, please hop on to the [#validator-1-bld](https://discord.com/channels/585576150827532298/946137891023777802) channel and provide the output of the below command

First install `jq` which is needed to run the command
```bash
sudo apt-get install jq
```
Run:
```bash
echo YOUR_DISCORD_USER_NAME `ag0 keys show YOUR_KEY_NAME --output json | jq -r .address` `ag0 keys show YOUR_KEY_NAME --bech val --output json | jq -r .address` `date` `curl http://localhost:26657/status | jq -r .result.node_info.id` `curl http://localhost:26657/status | jq -r .result.sync_info.latest_block_height` `curl http://localhost:26657/status | jq -r .result.sync_info.catching_up`
```
- [ ] Change `YOUR_DISCORD_USER_NAME` and `YOUR_KEY_NAME` in the above command.
- [ ] Paste the text output, tag @mod-1-bld 

## Thanks to our reviewers

 - [KingSuper](https://github.com/aditya-manit/validator-profiles/blob/7a67ad706f1227b74bf14332cdc98c49efab7d7e/KingSuper/README.md)  - <small>[agoricvaloper1fy8r6zq3dde6n7ak6eqy5zsrp3s7sz833dmv32](https://agoric.bigdipper.live/validators/agoricvaloper1fy8r6zq3dde6n7ak6eqy5zsrp3s7sz833dmv32)</small>
 - [pathrocknetwork](https://github.com/Agoric/validator-profiles/blob/3e6291df7ba31720566abf2d39f0611b09f9f2ec/pathrocknetwork-README.md) - <small>[agoricvaloper1uemhjcameshyrts58p38rkd7vmmfsry4z4xn3m](https://agoric.bigdipper.live/validators/agoricvaloper1uemhjcameshyrts58p38rkd7vmmfsry4z4xn3m)</small>
 - 01node
 - stakely
 - _...your name here?_

## Processed Requests

1. 2022-02-26 [NodeStake.top](https://agoric.bigdipper.live/transactions/57CA6F320F0CC448E122B709E4D3FC596CEECD075107AA6A23F037932FDB5306)
1. 2022-03-07 [ItalyBLD | HWL](https://agoric.bigdipper.live/transactions/9605F848D0977AE13155271411267271CC664FE1AF481D2A0F84DC97E58E8AE0)
1. 2022-03-10 [MonkeyDao](https://agoric.bigdipper.live/transactions/D49E3CD946D5E7987D8C52EB9827BEA71ED8350DFE2BB9110A925980A6F362F2)
1. 2022-03-14 [GWtest](https://agoric.bigdipper.live/transactions/63C9F6850A4F7F94DAA561C3008901AE0E60CE84F6C7D0FC552A2580B54C6CC4)
1. 2022-03-14 [agoric10mtu...](https://agoric.bigdipper.live/transactions/C36557479992D5017001D6CE914051EE121F582B878C0E0160AE742FFABD5535)
1. 2022-03-14 [agoric19a7pwd...](https://agoric.bigdipper.live/transactions/C0755C0E0A5A85B11303294B508DD9A3E703A325FE4021ACFE46F70982DCBF06)
1. ...

_these typically come from [agoric15qxmfuf...](https://agoric.bigdipper.live/accounts/agoric15qxmfufeyj4zm9zwnsczp72elxsjsvd0vm4q8h)_

status page, in progress: https://submit.agoric.app/community/request1bld


## References

_see also: [review Request 1 BLD requests · Issue \#80 · Agoric/validator\-profiles](https://github.com/Agoric/validator-profiles/issues/80)_