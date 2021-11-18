# Slash commands - Updating option choices

See [here](https://github.com/freya022/BotCommands/wiki/Slash-commands#examples) 
the example on how to add predefined choices to your slash commands

You can also change the `GuildApplicationSettings#getOptionChoices` to provide dynamic values, 
for example if you have a command that adds choices,
you would add the choice to the list and then call 
`BContext#scheduleApplicationCommandsUpdate` to update the application commands with the new choices

### Example - How to make a dynamic choice list, having a command to add choices

```java
public class SlashChoices extends ApplicationCommand {
	private static final Logger LOGGER = Logging.getLogger();

	private final List<SlashCommand.Choice> valueList = new ArrayList<>();

	@Override
	@NotNull
	public List<SlashCommand.Choice> getOptionChoices(@Nullable Guild guild, @NotNull CommandPath commandPath, int optionIndex) {
		if (optionIndex == 0) {
			return valueList;
		}

		return List.of();
	}

	@JDASlashCommand(name = "choices", subcommand = "choose")
	public void choose(GuildSlashEvent event,
	                   @AppOption(description = "The value you choose") String value) {
		event.reply("Your choice: " + value)
				.setEphemeral(true)
				.queue();
	}

	@JDASlashCommand(name = "choices", subcommand = "add")
	public void addChoice(GuildSlashEvent event,
	                   @AppOption(description = "The name of the choice") String name,
	                   @AppOption(description = "The value of the choice") String value) {
		event.deferReply(true).queue();

		valueList.add(new SlashCommand.Choice(name, value));

		try {
			event.getContext().scheduleApplicationCommandsUpdate(List.of(event.getGuild()));

			event.getHook().sendMessage("Choice added successfully").queue();
		} catch (IOException e) {
			LOGGER.error("Unable to update guild commands", e);

			event.getHook().sendMessage("Could not add the choice").queue();
		}
	}
}
```