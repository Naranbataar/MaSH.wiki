Welcome to the MaSH wiki!
MaSH is an api wrapper for Discord. Here you can find additional information, explanation about some topics, and tutorials

The main objectives of this wrapper, is to be the most extensible and universal as possible

# Overview

## List of Commands
Most of the commands act similarly, and besides 
`ws-funnel` and `ws-connect`, every command have a help

- Commands for the REST API:
`dapi` `channel` `emoji` `guild` `integration` `invite` `member`  
`message` `moderation` `reaction` `role` `user` `webhook`
- Commands for the GATEWAY:
`ws-connect` `ws-funnel` `ws-send`
- Helper commands
`filter-args` `urify` `ewait`

## Code style
The lib sacrifices ease of use to be easier to integrate with another scripts, as an example:
```bash
# This is easier to write
message send --content "hello" --channel-id "123"
# Than this
echo '{"content": "hello", "channel_id": "123"}' | message send

# But, as we try to integrate one script with another
message delete --id "$(message send --content "hello" --channel-id "123" | jq -r '.id')" --channel_id 123
# This is more simpler
echo '{"content": "hello", "channel_id": "123"}' | message send | message delete
```
Every command can be piped on another, and every non-arg is discarded
```bash
# Any other keys than the command args are ignored
DATA='{"id": "123", "channel": "123", "emoji": "👍", "special_key": "very useful for me"}'
echo "$DATA" | reaction add
```
Mostly commands don't need to have their arguments changed, but some have differences to the API, this issues will be searched and fixed on the future, to make common cases easier to write
```bash
# In that case, message delete would require channel, but the API returns channel_id instead
echo "$DATA" | message send | jq '.channel=.channel_id' | message delete
```

## Rate limiting
The rate limits are automatically handled by the `dapi` command on the REST API, and by the `ws-funnel` command on the GATEWAY  
Both uses preventive ways  

## Gateway
Reconnections, Heartbeat and Events are automatically handled by the `ws-connect`  
A simple loop example:  
```bash
while read -r EVENT; do
	T=$(echo "$EVENT" | jq -r '.t')
	D=$(echo "$EVENT" | jq -cM '.d')
	case $T in
	'READY') on-ready "$D" & ;;
	'RESUMED') on-resume "$D" & ;;
	'MESSAGE_CREATE') on-message "$D" & ;;
	esac
done < <(ws-connect)
```
Scripts can wait for gateway events using `ewait {CONDITION} [TIMEOUT]`  
Every condition is possible, since ewait (and the entire lib) uses `jq`, that is Turing complete  
But it can get a bit advanced to filter some things  
A complex ewait example:  
```bash
EVENT=$(ewait ".t==\"MESSAGE_REACTION_ADD\" and ( .d | .user_id==\"$author\" and .message_id==\"$MSG\" and (.emoji|.name as \$f | [$EMOJIS] | contains([\$f])))" 60)
```

# Tutorials and Examples
[TODO]
