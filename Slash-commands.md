# Writing slash commands

Slash commands are the new way of defining commands, even though Discord provides limitations about them, we do have some advantages such as auto completion and easier parsing - things that regular commands can't do, unless you use a argument style like `-option=value`

## A few keywords

* [@Choices](https://github.com/freya022/BotCommands/blob/master/src/main/java/com/freya02/botcommands/slash/annotations/Choices.java) - An array of [Choice](https://github.com/freya022/BotCommands/blob/master/src/main/java/com/freya02/botcommands/slash/annotations/Choice.java), only available for `String` and `long` parameters, they are forced upon users to choose from.
* [@Option](https://github.com/freya022/BotCommands/blob/master/src/main/java/com/freya02/botcommands/slash/annotations/Option.java) - Allows you to set the parameter name and description, by default the name is the parameter name (of the method) and description is `No description`
* [@JdaSlashCommand](https://github.com/freya022/BotCommands/blob/master/src/main/java/com/freya02/botcommands/slash/annotations/JdaSlashCommand.java) - Annotation for methods which marks slash commands

## Making a slash command

A slash command is similar to a regex prefixed command - You extend [SlashCommand](https://github.com/freya022/BotCommands/blob/master/src/main/java/com/freya02/botcommands/slash/SlashCommand.java) on your class and use [@JdaSlashCommand](https://github.com/freya022/BotCommands/blob/master/src/main/java/com/freya02/botcommands/slash/annotations/JdaSlashCommand.java) on every method you want to be a slash command

Your method has to:
* Be public
* Have [SlashEvent](https://github.com/freya022/BotCommands/blob/master/src/main/java/com/freya02/botcommands/slash/SlashEvent.java) or [GuildSlashEvent](https://github.com/freya022/BotCommands/blob/master/src/main/java/com/freya02/botcommands/slash/GuildSlashEvent.java) (for guild-only slash commands) as first parameter
* Be annotated [@JdaSlashCommand](https://github.com/freya022/BotCommands/blob/master/src/main/java/com/freya02/botcommands/slash/annotations/JdaSlashCommand.java)

*Please note that message sent with the interaction hook are ephemeral by default*

## Adding command privileges

You can add user / role whitelists and blacklists on a per slash command basis, for this you can use a [RegistrationListener](https://github.com/freya022/BotCommands/blob/master/src/main/java/com/freya02/botcommands/RegistrationListener.java) to register them each time a command gets registered

## Examples
```java
package com.freya02.bot.commands;

import com.freya02.botcommands.buttons.ButtonId;
import com.freya02.botcommands.slash.SlashCommand;
import com.freya02.botcommands.slash.SlashEvent;
import com.freya02.botcommands.slash.annotations.JdaSlashCommand;
import com.freya02.botcommands.utils.EmojiUtils;
import net.dv8tion.jda.api.interactions.components.Button;

public class SlashPing extends SlashCommand {
	@JdaSlashCommand(
			name = "ping",
			description = "Pong !",
			category = "Misc"
	)
	public void onPing(SlashEvent event) {
		event.deferReply().queue();

		final long gatewayPing = event.getJDA().getGatewayPing();
		event.getJDA().getRestPing()
				.queue(l -> event.getHook()
						.sendMessageFormat("Gateway ping: **%d ms**\nRest ping: **%d ms**", gatewayPing, l)
						.queue());
	}
}
```

## Example with choices
```java
package com.freya02.bot.commands;

import com.freya02.botcommands.slash.SlashCommand;
import com.freya02.botcommands.slash.GuildSlashEvent
import com.freya02.botcommands.slash.annotations.Choice;
import com.freya02.botcommands.slash.annotations.Choices;
import com.freya02.botcommands.slash.annotations.JdaSlashCommand;
import com.freya02.botcommands.slash.annotations.Option;
import net.dv8tion.jda.api.events.interaction.SlashCommandEvent;

public class SayCommand extends SlashCommand {
	@JdaSlashCommand(
			//This command is guild-only by default
			name = "say",
			description = "Says what you type"
	)
	public void say(GuildSlashEvent event,
	                @Option(name = "text", description = "What you want to say") @Choices({
			                @Choice(name = "Hi", value = "Greetings, comrad"),
			                @Choice(name = "Hello", value = "Oy")
	                }) String text) { //Only choices here are "Hi" and "Hello" and respectively gets translated to their values
		//Your code here
	}
}
```