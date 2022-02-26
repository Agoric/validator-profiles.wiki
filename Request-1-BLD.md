Join the [Agoric discord](https://agoric.com/discord) and make your request in the [#validator-1-bld](https://discord.com/channels/585576150827532298/946137891023777802) channel.


## How to request ?

[Setup your mainnet node](https://github.com/Agoric/agoric-sdk/wiki/Validator-Guide#mainnet-phase-0), make sure it's fully synced, once done, please hop on to the discord channel as mentioned above and provide a screenshot of the below command

First install `jq` which is needed to run the command
```bash
sudo apt-get install jq
```
Run:
```bash
echo YOUR_DISCORD_USER_NAME `ag0 keys show wallet --output json | jq -r .address` `ag0 keys show YOUR_KEY_NAME --bech val --output json | jq -r .address` `date` `curl http://localhost:26657/status | jq -r .result.node_info.id` `curl http://localhost:26657/status | jq -r .result.sync_info.earliest_block_height` `curl http://localhost:26657/status | jq -r .result.sync_info.catching_up`
```
- [ ] Change `YOUR_DISCORD_USER_NAME` and `YOUR_KEY_NAME` in the above command.
- [ ] Paste a screenshot of the above command along with its output in the channel, tag @mod-1-bld  if you want to

## Thanks to our reviewers

 - [aditya-manit](https://github.com/aditya-manit) / KingSuper
 - 01node
 - stakely
 - pathrock

## Processed Requests
```bash
```

_see also: [administer 1 BLD decentralization grants · Issue \#80 · Agoric/validator\-profiles](https://github.com/Agoric/validator-profiles/issues/80)_