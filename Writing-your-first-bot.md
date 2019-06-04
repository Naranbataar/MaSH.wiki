This tutorial will explain the basics of the lib, recreating the example of the `README.md`

# Step 1 - Learn Bash and Jq
To use the lib, you will need to know the basics of Bash scripting, and the usage of the `jq` tool
- https://stedolan.github.io/jq/manual/ - Jq manual
- https://www.tldp.org/LDP/Bash-Beginners-Guide/html/ - A beginner guide for Bash
- https://ryanstutorials.net/bash-scripting-tutorial/ - A beginner tutorial for Bash
- http://www.tutorialspoint.com/unix_commands/bash.htm - Mostly everything about Bash

# Step 2 - Create a ramfs .mash_tmp (Optional)
Disk access is slow, using a ram disk can significantly improve the bot speed
```bash
MASH_STATUS_DIR='.mash_tmp'; export MASH_STATUS_DIR
sudo mount -t tmpfs -o size=256m mash_tmp "$MASH_STATUS_DIR"
```

# Step 3 - Start to code
Bash scripts always start with this
```bash
#!/bin/bash
```  

That defines what shell will run the script, in our case, Bash  
Now you need to set the Environment variables
```bash
# You need to change PATH to use the tools as `message` instead of `mash/bin/message`
PATH="$PATH:$(realpath ./mash/bin)"
# We need to import functions from the `commands` script
source commands

# Insert your token and if the user is a bot
# The variables need to be exported to be used by `dapi` and `ws-*` commands
MASH_AUTH_TOKEN='TOKEN'; export MASH_AUTH_TOKEN
MASH_AUTH_BOT=1; export MASH_AUTH_BOT

# Now we can define the bot prefix, in this example, multiple prefixes splitted by spaces
prefix '> ! ? mash'
```

With everything done, you can start to define functions that will be called by the main loop  
Like a simple READY and RESUME
```bash 
# On ready will get its first argument and parse it
# The first argument will be the event data, so we will parse the user object
# and then, the username and id from it, for printing purposes
on-ready(){ echo -e "$(echo "$1" | jq -r '.user | .username,.id')"; }
on-resume(){ echo "Resumed"; }

# Now we set that these functions will be called on READY and RESUMED events
dispatch READY on-ready
dispatch RESUMED on-resume
```

Now we can start to define some commands
```bash
# Create the function for it
speak(){
	# Our jq query returned a custom CTX for us
	# The first element containing (.author|.id)
	content="<@${CTX[0]}> wants me to say: '$@'"
	# The second element containing .channel_id
	channel="${CTX[1]}"

	# Now we send the message, and capture the result on a variable
	result="$(set-args content channel | message send)"

	# Now we just send to get-args, that will return an evaluable string
	# And then we evaluate it, getting all variables that we need
	eval "$(echo "$result" | get-args id)"
	echo "$id"
}

# xcommand takes a function, names and a jq query
xcommand speak 'say speak tell' '(.author|.id),.channel_id'
```

And finally, the loop
```
bot-loop
```

Then, out of the script
```bash 
# Making it executable
chmod +x script
# And finally executing it
./script
```
The bot should start and connect to the gateway, and now you can make complex functions and commands for it
