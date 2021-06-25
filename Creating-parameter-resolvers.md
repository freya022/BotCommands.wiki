The reason why your commands with method signatures like `public void kick(GuildSlashEvent event, User user, String reason)` works is because there are default [parameter resolvers](https://github.com/freya022/BotCommands/blob/master/src/main/java/com/freya02/botcommands/parameters/UserResolver.java), they're registered automatically when [ParameterResolvers](https://github.com/freya022/BotCommands/blob/master/src/main/java/com/freya02/botcommands/parameters/ParameterResolvers.java) is loaded. They can resolve regex command parameters / slash command parameters and also button parameters

# Creating a new ParameterResolver
To create a new parameter resolver, you have the following steps:
* Create a new class
* Make it extend [ParameterResolver](https://github.com/freya022/BotCommands/blob/master/src/main/java/com/freya02/botcommands/parameters/ParameterResolver.java)
* Use the `super` constructor to indicate the type of the resolved object
* Implement one or more of these interfaces:
  * [RegexParameterResolver](https://github.com/freya022/BotCommands/blob/master/src/main/java/com/freya02/botcommands/parameters/RegexParameterResolver.java) for regex commands parameters
  * [SlashParameterResolver](https://github.com/freya022/BotCommands/blob/master/src/main/java/com/freya02/botcommands/parameters/SlashParameterResolver.java) for slash commands parameters
  * [ButtonParameterResolver](https://github.com/freya022/BotCommands/blob/master/src/main/java/com/freya02/botcommands/parameters/ButtonParameterResolver.java) for button handlers parameters
* Register the resolver with ParameterResolvers#register - Make sure to do it before using CommandsBuilder

## Example - How to add a ParameterResolver

```java
//Create the resolver
class DateTimeResolver extends ParameterResolver implements SlashParameterResolver {
	public DateTimeResolver() {
		super(LocalDateTime.class);
	}

	@Override
	public Object resolve(SlashCommandEvent event, OptionMapping optionData) {
		return LocalDateTime.ofEpochSecond(optionData.getAsLong(), 0, ZoneOffset.UTC);
	}
}

//Register it - Be sure to do it before using CommandsBuilder !
ParameterResolvers.register(new DateTimeResolver());

//You can now create commands like these
public void execute(SlashEvent event, LocalDateTime time) {
	System.out.println("time = " + time);
}
```

## Limitations
You cannot register additional parameter resolvers for regex commands