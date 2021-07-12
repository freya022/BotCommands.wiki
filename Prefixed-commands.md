# Writing prefixed commands

Once you have setup the framework, and decided where your command package is, you can start making any kind of commands, including prefixed commands, regex based prefixed commands and slash commands

## A few keywords

* Command - Your newly created file for the command must extend [Command](https://github.com/freya022/BotCommands/blob/master/src/main/java/com/freya02/botcommands/prefixed/Command.java)
* BContext - The BotCommands context, it can help you get the JDA instance, check if someone is a bot (co)owner, get the default embeds and add/remove filters
* CommandEvent - The event object received when a command is used, it extends GuildMessageReceivedEvent and provides more functions to help parsing the command arguments
  * #hasNext(Class<T>), #peekArgument(Class<T>) and #nextArgument(Class<T>) accepts classes such as strings and mentionables (user/member/text channel/role)
  * #resolveNext(Class<?>...) tries to resolve mentionables either from the full mention or from just a given ID, throwing an exception if it is not resolvable
* @Hidden - Hides a command from help content and from being used by non-owners
* @RequireOwner - Makes a command usable only by bot (co)owners

## Making a prefixed command
To make a valid prefixed command, you need to extend Command - which also gives you a constructor with a BContext parameter, and annotate your class with [@JdaCommand](https://github.com/freya022/BotCommands/blob/master/src/main/java/com/freya02/botcommands/prefixed/annotation/JdaCommand.java)

You can then override the #execute(CommandEvent) method and put your code in

Example:
```java
package com.freya02.bot.commands;

import com.freya02.botcommands.BContext;
import com.freya02.botcommands.prefixed.Command;
import com.freya02.botcommands.prefixed.CommandEvent;
import com.freya02.botcommands.prefixed.annotation.JdaCommand;

@JdaCommand(
		name = "ping",
		description = "Pong !",
		category = "Misc"
)
public class Ping extends Command {
	public Ping(BContext context) {
		super(context);
	}

	@Override
	protected void execute(CommandEvent event) {
		long sent = System.nanoTime();
		event.reply("Pong !").queue(m -> {
			long received = System.nanoTime();

			long pingNs = (received - sent) / 2;
			double pingMs = pingNs / 1000000.0;

			m.editMessage(String.format("Pong ! in %.2f ms", pingMs)).queue();
		});
	}
}
```