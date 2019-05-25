This tutorial will explain the basics of the lib, recreating the example of the `README.md`

# Step 1 - Learn Bash and Jq
To use the lib, you will need to know the basics of Bash scripting, and the usage of the `jq` tool
- https://stedolan.github.io/jq/manual/ - Jq manual
- https://www.tldp.org/LDP/Bash-Beginners-Guide/html/ - A beginner guide for Bash
- https://ryanstutorials.net/bash-scripting-tutorial/ - A beginner tutorial for Bash
- http://www.tutorialspoint.com/unix_commands/bash.htm - Mostly everything about Bash

# Step 2 - Start to code
Bash scripts always start with this
```bash
#!/bin/bash
```  

That defines what shell will run the script, in our case, Bash  
Now you need to set the Environment variables
```bash
# You need to change PATH to use the tools as `message` instead of `mash/bin/message`
PATH="$PATH:$(realpath ./mash/bin)"

# Insert your token and if the user is a bot
# The variables need to be exported to be used by `dapi` and `ws-connect`
MASH_AUTH_TOKEN='TOKEN'; export MASH_AUTH_TOKEN
MASH_AUTH_BOT=1; export MASH_AUTH_BOT
```

With everything done, you can start to define functions that will be called by the main loop  
Like a simple READY and RESUME
```bash 
# On ready will get its first argument and parse it
# The first argument will be the event data, so we will parse the user object
# and then, the username and id from it, for printing purposes
on-ready(){ echo -e "$(echo "$1" | jq -r '.user | .username,.id')"; }
on-resume(){ echo "Resumed"; }
```

Or a bit more complex on-message
```bash
on-message(){
	# Defining a prefix variable to be used later
	prefix=">"

	# Here we get multiple useful variables on one call
	# Reducing `jq` and other external calls will improve the script speed
	context=$(echo "$1"| jq -r '.id,(.author|.id),.channel_id,.guild_id,(.author|.bot)')
	mapfile -t context <<< "$context"
	message=${context[0]}; author=${context[1]}; channel=${context[2]}
	guild=${context[3]}; bot=${context[4]}

	# But we will get `content` alone, without -r (raw string) flag
        # as we want it escaped as a JSON text
	# Every user input should be escaped, or it can cause security issues
	content=$(echo "$1" | jq '.content')
	# And for usage purposes, we need to remove the double quotes around JSON strings
	content=${content#'"'}; content=${content%'"'}

	# If the message don't start with the prefix -> exit the function
	# If the message comes from a bot -> exit the function
	[[ "$content" != "$prefix"* ]] && exit
	[ "$bot" == "true" ] && exit

	# Now the prefix will be removed from the message content
	# And then, the content will be splitted to become args
	content=${content#$prefix}
	IFS=' ' read -r -a args <<< "$content"

	# Here we define a case for the arg[0]
	# The bot will send hello to the channel, if it receives a >hi
	# The output of this command will be ignored and sent to /dev/null
	case ${args[0]} in
	'hi') echo "{\"channel\": \"$channel\", \"content\": \"hello\"}" | message send >> /dev/null;;
	esac
}
```
After you finished to write your functions, you need to write the event loop  
```bash
# Its a good idea to limit the background jobs
# So here we initialize an array containing all actual jobs
JOBS=($(jobs -p))
# Now we start to read from ws-connect
# With the -r option to not mangle the backslashes
while read -r EVENT; do
	# If there are 100 or more jobs running
	# we will wait before starting another one
	while (( ${#JOBS[*]} >= 100 )); do
		sleep 0.5; JOBS=($(jobs -p))
	done

	# Now we just parse the event name, and its data
	T=$(echo "$EVENT" | jq -r '.t')
	D=$(echo "$EVENT" | jq -cM '.d')

	# And we can make a case to link our functions to the events
	# Note that their first arguments are the data `$D`, and they will
	# run on background
	case $T in
	'READY') on-ready "$D" & ;;
	'RESUMED') on-resume "$D" & ;;
	'MESSAGE_CREATE') on-message "$D" & ;;
	esac
done < <(ws-connect)
```
Then, we may finally execute our script  
```bash 
# Making it executable
chmod +x script
# And finally executing it
./script
```
The bot should start and connect to the gateway, and now you can make complex functions and commands for it
