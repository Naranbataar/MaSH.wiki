You can wait to an specific event to occur using `ewait`  
Ewait accepts JSON on stdin, and two arguments  
- {CONDITION}: a jq filter that should return true on the specific event
- [TIMEOUT]: after this time in seconds, if no event has occurred ewait will return nothing

A simple example on how to wait for user input:
```bash
# Lets use the preview example
# We can simplify this as we will use it some times
say(){ echo "{\"channel\": \"$channel\", \"content\": \"$1\"}" | message send >> /dev/null; }

case ${args[0]} in
'hi') say "hello";;
'say')
	say "What should i say?~"
	# Waiting for the event
	INPUT=$(ewait ".t==\"MESSAGE_CREATE\" and ( .d | .channel_id==\"$channel\" and ( .author | .id==\"$author\"))" 30)
	if [ -n "$INPUT" ]; then
        	# We need to get the content and sanitize it
		INPUT=$(echo "$INPUT" | jq '.d | .content'); INPUT=${INPUT#'"'}; INPUT=${INPUT%'"'}
		say "$INPUT" 
	else
		say "You didn't say anything!"
	fi
        ;;
esac
```
Lets focus on the `ewait` part
```bash
ewait ".t==\"MESSAGE_CREATE\" and ( .d | .channel_id==\"$channel\" and ( .author | .id==\"$author\"))" 30

# If the event is a MESSAGE_CREATE event
'.t==\"MESSAGE_CREATE\"' 
# Now we will test the data instead
'( .d | ...)' 
# If the channel is the same
'.channel_id==\"$channel\"' 
# If the author is the same
'( .author | .id==\"$author\"))' 
```
After the jq filter, we have an timeout of 30 seconds
Lets break the complex example of the overview
```bash
REACTION=$(ewait ".t==\"MESSAGE_REACTION_ADD\" and ( .d | .user_id==\"$author\" and .message_id==\"$MSG\" and (.emoji|.name as \$f | [$EMOJIS] | contains([\$f])))")

# If the event is a MESSAGE_REACTION_ADD event
'.t==\"MESSAGE_REACTION_ADD\"' 
# Now we will test the data instead
'( .d | ...)' 
# If the author and the message are the same
'.user_id==\"$author\" and .message_id==\"$MSG\"'

# If the emoji is on a list of emojis, this one is a bit tricky
'(.emoji|.name as \$f | ["⬅","➡"] | contains([\$f]))'
# First, it defines that, $f equals to the name value of the emoji object
'.emoji|.name as \$f'
# Then, it defines a list of emoji, now this jq pipeline don't have the event object anymore
'["⬅","➡"]'
# So we will test it against the variable instead
'contains([\$f])'
```
And after the jq filter, we don't have a timeout, so the event will wait forever