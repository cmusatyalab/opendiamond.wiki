Simple protocol based on stdin and stdout.  Filter executable will execute against objects passed into stdin after an initialization phase.  The filter requests/pulls objects and does not manage its own queue.  In addition, it must be initialized.

Shutdown just means closing `stdin` and `stdout`.  The filter should exit when its stdin is closed, but in case it does not, `diamondd` will send it SIGKILL (if cgroups are configured).  `stderr` receives no special processing and may be used for printing debug messages to `diamondd`'s terminal.

Blackboxing the execution of filters allows them to be run anywhere by anything---any programming language, any environment.

# Definitions and Conventions

Format of the described protocol is:

`[stream].<message name>`

where stream is the stream from the filter's point of view, and the message name is an arbitrary name for a method of sending data over the wire.

Stream `stdin` refers to the set of messages we can send to the filter.

Stream `stdout` refers to the set of messages the filter can send to us.

Most complex messages are composed of less complex messages in this protocol.  Thus, in describing the possible messages and their formats, we will describe them in order from least complex to most complex reusing earlier definitions.

# Attribute Map

The filter expects to be able to access, create, and modify key-value attributes.  This will normally be backed by a map-like data structure in the peer (the program launching the filter).

Attributes are accesssed with:

`stdout.<get>`

and they are created or modified with:

`stdout.<set>`

There is one special attribute with key "".  This attribute should always point to the binary data of the current object.

Attributes can also be flagged as "omit" with

`stdout.<omit>`

but this is only useful when a user client is requesting data (this means that attribute should not be passed onto a client).

When the filter sends

`stdout.<result>`

it is done processing the current object.  Future attribute requests will refer to the next object.

# `stdin` Protocol Messages -- To Filter

**** No spaces in actual messages. No standard int sizes.[[BR]]
**** Strings are not transmitted with '`\0`' guard.

	
	stdin.<blank>()
		[\n]
	
	stdin.<string>(string s)
		[length(s) as string] stdin.<blank> [s] stdin.<blank>
	
	stdin.<string[]>(string s[])
		[stdin.<string>(s) for all s in s[]] stdin.<blank>
	
	stdin.<int>(int i)
		stdin.<string>(i as string)
	
	stdin.<double>(double d)
		stdin.<string>(d in string form)
	
	stdin.<binary>(byte b[])
		[length(b) as string] stdin.<blank> [b[]] stdin.<blank>
	



# `stdout` Protocol Messages - From Filter
-------------------------------------------------------------

**** No spaces in actual messages. No standard int sizes.[[BR]]
**** Strings are not transmitted with '`\0`' guard.

	
	stdout.<blank>()
		[\n]
	
	stdout.<string>(string s)
		[length(s) as string] stdout.<blank> [s] stdout.<blank>
	
	stdout.<string[]>(string s[])
		[stdout.<string>(s) for all s in s[]] stdout.<blank>
	
	stdout.<int>(int i)
		stdout.<string>(i as string)
	
	stdout.<double>(double d)
		stdout.<string>(d as string)
	
	stdout.<binary>(byte b[])
		[length(b) as string) stdout.<blank> [b[]] stdout.<blank>
	
	stdout.<tag>(string s)
		[s] stdout.<blank>
	
	stdout.<init>
		stdout.<tag>("init-success")
	
	stdout.<get>
		stdout.<tag>("get-attribute") stdout.<string>
	
	stdout.<set>
		stdout.<tag>("set-attribute") stdout.<string> stdout.<binary>
	
	stdout.<omit>
		stdout.<tag>("omit-attribute") stdout.<string>
	
	stdout.<sessionGet>
		stdout.<tag>("get-session-variables") stdout.<string[]>
	
	stdout.<sessionUpdate>
		stdout.<tag>("update-session-variables") stdout.<string[]> [stdout.<double> for each string]
	
	stdout.<log>
		stdout.<tag>("log") stdout.<int> stdout.<string>
	
	stdout.<stdout>
		stdout.<tag>("stdout") stdout.<string>
	
	stdout.<result>
		stdout.<tag>("result") stdout.<double>
	



# `eval` Loop Procedure

Basically, just loop forever after initialization until either

1. There are no more objects left
	- Close streams to the filter runner
	- Wait for it to finish executing, or kill it
2. The filter runner quits executing
	- Normally an error condition has occurred
	- If the filter has previously sent `stdout.<init>`, the object should be dropped and the filter restarted
	- If the filter has not sent `stdout.<init>`, this is a fatal condition

In your loop, loop over the `stdout` of the filter processing these messages and taking the following actions:

1. message = `stdout.<tag>`[[BR]]
2. `stdout.<get>`
	a) key			= `stdout.<string>`[[BR]]
	b) `stdin.<blank>` if no value[[BR]]
	c) `stdin.<binary>` if value (binary = value)
3. `stdout.<set>`
	a) key			= `stdout.<string>`[[BR]]
	b) value		= `stdout.<binary>`
4. `stdout.<omit>`
	a) key			= `stdout.<string>`[[BR]]
	b) `stdin.<string>` = "true" if attribute exists[[BR]]
	c) `stdin.<string>` = "false" if attribute does not exist
5. `stdout.<sessionGet>`
	a) variables		= `stdout.<string[]>`[[BR]]
	b) `stdin.<double>` for all requested variables[[BR]]
	c) `stdin.<blank>` finally
6. `stdout.<sessionUpdate>`
	a) variables		= `stdout.<string[]>`[[BR]]
	b) `stdout.<double>` for all requested variables[[BR]]
	c) `stdout.<blank>`
7. `stdout.<log>`
	a) level		= `stdout.<int>`[[BR]]
	b) message		= `stdout.<string>`
8. `stdout.<result>`
	a) result		= `stdout.<int>`
9. `stdout.<init>`[[BR]]

Each number represents messages from the filter, any `stdin` sub-messages represent acknowledgements or returns that must be sent back.

# Initialization Routine

Immediately after the filter starts executing, send these `stdin` messages in order.  No acknowledgements will be returned until after all have been received.

1. `stdin.<int>`	-> protocol version (1)[[BR]]
2. `stdin.<string>`	-> filter name[[BR]]
3. `stdin.<string[]>`	-> filter arguments[[BR]]
4. `stdin.<binary>`	-> blob[[BR]]

Acknowledgement:

1. `stdout.<init>`	-> initialization has succeeded

[Optional]: You may start seeing `stdout.<log>` messages from the filter you are running as well.  These may occur before `stdout.<init>`.

# Running Filter

Just execute the filter program, capture the `stdin` and `stdout` streams in your parent process, initiliaze the filter with the proper parameters, then loop evaluating its messages.  It will poll for objects to run the filter on and return results via its stdout stream.