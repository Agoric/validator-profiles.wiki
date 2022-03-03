tldr: Join the [Agoric discord](https://agoric.com/discord) and make your request in the [#validator-1-bld](https://discord.com/channels/585576150827532298/946137891023777802) channel.

# Request 1 BLD

The Agoric blockchain is increasingly decentralized. Anyone can start a node that follows the chain, but in order to get into the market for top 100 validators that participate in consensus, they have to have at least 1 BLD so they can execute a `create-validator` transaction. Agoric encourages node operators to Request 1 BLD for this purpose.

## How to request ?

[Setup your mainnet node](https://github.com/Agoric/agoric-sdk/wiki/Validator-Guide#mainnet-phase-0), make sure it's fully synced, once done, please hop on to the [#validator-1-bld](https://discord.com/channels/585576150827532298/946137891023777802) channel and provide a screenshot of the below command

First install `jq` which is needed to run the command
```bash
sudo apt-get install jq
```
Run:
```bash
echo YOUR_DISCORD_USER_NAME `ag0 keys show YOUR_KEY_NAME --output json | jq -r .address` `ag0 keys show YOUR_KEY_NAME --bech val --output json | jq -r .address` `date` `curl http://localhost:26657/status | jq -r .result.node_info.id` `curl http://localhost:26657/status | jq -r .result.sync_info.earliest_block_height` `curl http://localhost:26657/status | jq -r .result.sync_info.catching_up`
```
- [ ] Change `YOUR_DISCORD_USER_NAME` and `YOUR_KEY_NAME` in the above command.
- [ ] Paste a screenshot of the above command along with its output in the channel, tag **@mod-1-bld**  if you want to

## Thanks to our reviewers

 - [KingSuper](https://github.com/aditya-manit/validator-profiles/blob/7a67ad706f1227b74bf14332cdc98c49efab7d7e/KingSuper/README.md)  - [agoricvaloper1fy8r6zq3dde6n7ak6eqy5zsrp3s7sz833dmv32](https://agoric.bigdipper.live/validators/agoricvaloper1fy8r6zq3dde6n7ak6eqy5zsrp3s7sz833dmv32)
 - [pathrocknetwork](https://github.com/Agoric/validator-profiles/blob/3e6291df7ba31720566abf2d39f0611b09f9f2ec/pathrocknetwork-README.md) - [agoricvaloper1uemhjcameshyrts58p38rkd7vmmfsry4z4xn3m](https://agoric.bigdipper.live/validators/agoricvaloper1uemhjcameshyrts58p38rkd7vmmfsry4z4xn3m)
 - 01node
 - stakely
 - _...your name here?_

## Processed Requests
```bash
```

_see also: [review Request 1 BLD requests · Issue \#80 · Agoric/validator\-profiles](https://github.com/Agoric/validator-profiles/issues/80)_