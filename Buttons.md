# Using buttons

Buttons are a new way of interacting with bots, for example buttons lets you have confirm/cancel buttons.

## How can i use them ?
You'll first need to have some experience using [JDA's buttons](https://github.com/DV8FromTheWorld/JDA/wiki/Interactions#buttons) directly

Next, you need to set up a ID manager for your bot, so it can create new **unique** button IDs and store them persistently (so even if your bot restarts, buttons should still work), you can either:
* Use the default ID manager ([DefaultIdManager](https://github.com/freya022/BotCommands/blob/master/src/main/java/com/freya02/botcommands/buttons/DefaultIdManager.java)) and pass the directory in which the database should be
* Implement your own ID Manager by implementing the [IdManager interface](https://github.com/freya022/BotCommands/blob/master/src/main/java/com/freya02/botcommands/buttons/IdManager.java)

You can then register your ID Manager with **CommandsManager#setIdManager**

<details>
<summary>Example of ID manager</summary>

```java
import com.freya02.botcommands.CommandsBuilder;
import com.freya02.botcommands.buttons.DefaultIdManager;
import net.dv8tion.jda.api.JDA;
import net.dv8tion.jda.api.JDABuilder;

import java.io.InputStream;
import java.nio.file.Files;
import java.nio.file.Path;

public class WikiButtonsExample {
	public static void main(String[] args) {
		try (InputStream stream = WikiButtonsExample.class.getResourceAsStream("Token.txt")) {
			final JDA jda = JDABuilder.createLight(new String(stream.readAllBytes()))
					.build()
					.awaitReady();

			//Creates a folder called "TestDB" in the working directory of your bot, if it does not exists
			final Path dbDirectory = Path.of("TestDB");
			Files.createDirectories(dbDirectory);

			CommandsBuilder.withPrefix(":", 222046562543468545L)
					//Set the ID manager to be the default one, with the database stored in the provided directory
					.setIdManager(new DefaultIdManager(dbDirectory))
					.build(jda, "com.freya02.botcommands.test.commands");
		} catch (Exception e) {
			e.printStackTrace();

			System.exit(-2);
		}
	}
}
```

</details>

## How to listen to button clicks

You have to make a method annotated with @JdaButtonListener and have their first parameter be a ButtonClickEvent, the next parameters needs to be supported as stated in [@JdaButtonListener](https://github.com/freya022/BotCommands/blob/master/src/main/java/com/freya02/botcommands/buttons/annotation/JdaButtonListener.java)

```java
@JdaButtonListener(name = "test")
public void testButtonListener(ButtonClickEvent event) {
	event.reply("test").setEphemeral(true).queue();
}
```

## How to make button IDs

To make button IDs you have to use **ButtonId#of(String, Object...)**, the first parameter accepts the handler name, it must be the same name as your handler method (the one annotated with @JdaButtonListener)

## A more complete example

<details>
<summary>Example - /ban + confirm + cancel listeners</summary>

```java
import com.freya02.botcommands.annotation.CommandMarker;
import com.freya02.botcommands.annotation.Optional;
import com.freya02.botcommands.buttons.ButtonId;
import com.freya02.botcommands.buttons.annotation.JdaButtonListener;
import com.freya02.botcommands.slash.GuildSlashEvent;
import com.freya02.botcommands.slash.SlashCommand;
import com.freya02.botcommands.slash.annotations.JdaSlashCommand;
import com.freya02.botcommands.slash.annotations.Option;
import net.dv8tion.jda.api.Permission;
import net.dv8tion.jda.api.entities.User;
import net.dv8tion.jda.api.events.interaction.ButtonClickEvent;
import net.dv8tion.jda.api.interactions.components.Button;

@CommandMarker
public class SlashBan extends SlashCommand {
	private static final String BAN_BUTTON_NAME = "confirmBan";
	private static final String CANCEL_BUTTON_NAME = "cancelBan";

	@JdaSlashCommand(
			name = "ban",
			category = "Moderation",
			description = "Bans a user",
			botPermissions = Permission.BAN_MEMBERS,
			userPermissions = Permission.BAN_MEMBERS
	)
	public void exec(GuildSlashEvent event,
	                 @Option(name = "user", description = "The to-be banned user") User user,
	                 @Optional @Option(name = "del_days", description = "How many days of messages are to be deleted") long delDays,
	                 @Optional @Option(description = "The reason of the ban") String reason) {

		if (reason == null) {
			reason = "No reason provided";
		}

		event.reply("Are you sure to ban " + user.getAsMention() + " ?")
				.setEphemeral(true)
				.addActionRow(
						Button.danger(ButtonId.of(BAN_BUTTON_NAME, //Name of the button listener, must be the same as the one given in JdaButtonListener
								user.getId(), //Arguments to pass, they must be mappable to the types of the method "ban" below
								delDays,
								"Banned by " + event.getUser().getAsTag() + " : '" + reason + "'"), "Confirm"),
						Button.secondary(ButtonId.of(CANCEL_BUTTON_NAME), "Cancel")
				)
				.queue();
	}

	@JdaButtonListener(name = BAN_BUTTON_NAME)
	public void ban(ButtonClickEvent event, User user, long delDays, String reason) {
		System.out.println("Ban");
		System.out.println(user);
		System.out.println(delDays);
		System.out.println(reason);

		//Do actual ban logic
		event.reply("Banned " + user.getAsMention()).setEphemeral(true).queue();
	}

	@JdaButtonListener(name = CANCEL_BUTTON_NAME)
	public void cancel(ButtonClickEvent event) {
		event.reply("Ban cancelled").setEphemeral(true).queue();
	}
}
```

</details>