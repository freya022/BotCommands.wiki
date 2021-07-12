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
* Have [SlashEvent](https://github.com/freya022/BotCommands/blob/master/src/main/java/com/freya02/botcommands/slash/SlashEvent.java) or [GuildSlashEvent](https://github.com/freya022/BotCommands/blob/master/src/main/java/com/freya02/botcommands/slash/GuildSlashEvent.java) (for guild-only slash commands, if not specified explicitly, a slash command is guild-only) as first parameter
* Be annotated [@JdaSlashCommand](https://github.com/freya022/BotCommands/blob/master/src/main/java/com/freya02/botcommands/slash/annotations/JdaSlashCommand.java)

## Examples
<details>
<summary>Basic /ping command</summary>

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
			guildOnly = false,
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
</details>

<details>
<summary>Example with choices</summary>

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
	                }) String text) { //Only choices here are "Hi" and "Hello" and gets translated to their respective values
		//Your code here
	}
}
```
</details>

## Adding command privileges / Add or remove slash commands from certain Guilds

You can specify user / role whitelists and blacklists (using JDA's [CommandPrivilege](https://github.com/DV8FromTheWorld/JDA/blob/development/src/main/java/net/dv8tion/jda/api/interactions/commands/privileges/CommandPrivilege.java)) and which slash commands are available on a per-guild basis by using a [PermissionProvider](https://github.com/freya022/BotCommands/blob/master/src/main/java/com/freya02/botcommands/PermissionProvider.java)

You do need to set the `PermissionProvider` with `CommandsBuilder#setPermissionProvider`

Suppose you have a slash command `info`:
<details>
<summary>The `/info` command</summary>

```java
import com.freya02.botcommands.slash.GuildSlashEvent;
import com.freya02.botcommands.slash.SlashCommand;
import com.freya02.botcommands.slash.annotations.JdaSlashCommand;

public class SlashInfo extends SlashCommand {
	@JdaSlashCommand(name = "info", subcommand = "user")
	public void userInfo(GuildSlashEvent event) {
		//...
	}

	@JdaSlashCommand(name = "info", subcommand = "channel")
	public void channelInfo(GuildSlashEvent event) {
		//...
	}

	@JdaSlashCommand(name = "info", subcommand = "role")
	public void roleInfo(GuildSlashEvent event) {
		//...
	}
}
```
</details>

You then want this command to be disabled by default in every guild (so require a later manual activation by Guild moderators for example):
<details>
<summary>The `BasicPermissionProvider` class</summary>

```java
import com.freya02.botcommands.BContext;
import com.freya02.botcommands.CommandList;
import com.freya02.botcommands.Logging;
import com.freya02.botcommands.PermissionProvider;
import net.dv8tion.jda.api.entities.Guild;
import net.dv8tion.jda.api.interactions.commands.privileges.CommandPrivilege;
import org.jetbrains.annotations.NotNull;
import org.slf4j.Logger;

import javax.annotation.Nonnull;
import java.io.IOException;
import java.util.*;

public class BasicPermissionProvider implements PermissionProvider {
	private static final Logger LOGGER = Logging.getLogger();
	private final Map<Long, List<String>> disabledCommandsMap = new HashMap<>();
	private final BContext context;

	public BasicPermissionProvider(BContext context) {
		this.context = context;
	}

	@Override
	@NotNull
	public CommandList getGuildCommands(Guild guild) {
		return CommandList.notOf(getBlacklist(guild));
	}

	@Nonnull
	private List<String> getBlacklist(Guild guild) {
		//Blacklist filter - the ArrayList is created only if the guild's ID was not already in the map.
		return disabledCommandsMap.computeIfAbsent(guild.getIdLong(), x -> {
			final ArrayList<String> disabledCommands = new ArrayList<>();

			//Let's say the info command is disabled by default
			disabledCommands.add("info");

			return disabledCommands;
		});
	}

	@Override
	@NotNull
	public Collection<CommandPrivilege> getPermissions(String commandName, Guild guild) {
		//Default permissions, everyone can use everything
		return Collections.emptyList();
	}

	//This is for the part where you want to update the command list later
	public void addCommand(Guild guild, String commandName) {
		getBlacklist(guild).remove(commandName); //Removes the command from the blacklist

		try {
			context.tryUpdateGuildCommands(Collections.singleton(guild));
		} catch (IOException e) { //Should not happen unless it can't write the cached commands on the disk
			LOGGER.error("An error occurred while updating guild commands manually", e);
		}
	}
}
```
</details>

You can then simply set the `PermissionProvider` in `CommandsBuilder`:

<details>
<summary>How to set the permission provider</summary>

```java
CommandsBuilder.withPrefix(...)
	...
	.setPermissionProvider(BasicPermissionProvider::new)
	...
	.build(...);
```
</details>

## Updating existing commands on the fly

Lets say a Guild moderator decides to enable the /info command in his Guild, you would need to take your `BasicPermissionProvider` (from `BContext#getPermissionProvider`), cast it to your class and then use a method to remove the command from the Guild's blacklist, then finally call `BContext#tryUpdateGuildCommands` to update the commands and the slash commands local cache

<details>
<summary>How to enable back the command and update the slash commands list - Using a regular command</summary>

```java
import com.freya02.botcommands.BContext;
import com.freya02.botcommands.prefixed.Command;
import com.freya02.botcommands.prefixed.CommandEvent;
import com.freya02.botcommands.prefixed.annotation.JdaCommand;
import com.freya02.botcommands.test.BasicPermissionProvider;
import net.dv8tion.jda.api.Permission;

@JdaCommand(
		name = "enableinfocommand",
		category = "Moderation",
		description = "Enables the /info command",
		userPermissions = Permission.MANAGE_ROLES
)
public class EnableInfoCommand extends Command {
	public EnableInfoCommand(BContext context) {
		super(context);
	}

	@Override
	protected void execute(CommandEvent event) {
		if (event.getMember().canInteract(event.getGuild().getSelfMember())) {
			final BasicPermissionProvider basicPermissionProvider = (BasicPermissionProvider) event.getContext().getPermissionProvider();
			
			basicPermissionProvider.addCommand(event.getGuild(), "info");

			event.reactSuccess().queue();
		} else {
			event.indicateError("You cannot do this").queue();
		}
	}
}
```
</details>