You might have a use case where your command needs specific objects from other instances (such as a database connection perhaps), normally you could pass them to your command constructors, but here your commands are constructed automatically, so manually doing it is not an option.

That's why you can [register constructor parameter suppliers](https://github.com/freya022/BotCommands/blob/ef2fdc2bfabc0eb9f171e968598f2d9c256b66de/src/main/java/com/freya02/botcommands/CommandsBuilder.java#L245) and also [instance suppliers](https://github.com/freya022/BotCommands/blob/ef2fdc2bfabc0eb9f171e968598f2d9c256b66de/src/main/java/com/freya02/botcommands/CommandsBuilder.java#L260)

## How to use them

Let's suppose you have a slash command class which looks like this:

Bear in mind that **this is instantiated** but does not load any actual slash command

```java
import com.freya02.botcommands.BContext;
import com.freya02.botcommands.slash.SlashCommand;

import java.sql.Connection;

public class SlashCtorInjectionTest extends SlashCommand {
	private final BContext context;
	private final Connection connection;

	public SlashCtorInjectionTest(BContext context, Connection connection) {
		this.context = context;
		this.connection = connection;
	}
}
```

You can make these types of constructors possible by using either of the two methods described above:

Using an instance supplier:
```java
CommandsBuilder.withPrefix(":", 222046562543468545L)
	.registerInstanceSupplier(SlashCtorInjectionTest.class, context -> new SlashCtorInjectionTest(context, /* the existing connection */))
	//other options...
	.build(jda, "com.freya02.botcommands.test.commands");
```

Or using a constructor parameter supplier:
```java
CommandsBuilder.withPrefix(":", 222046562543468545L)
	.registerConstructorParameter(Connection.class, ignored -> /* give the existing connection */)
	//other options...
	.build(jda, "com.freya02.botcommands.test.commands");
```

## Notes
* The constructor parameters can be in any order
* The constructor must **be accessible** (public)
* The constructor has to have a BContext passed if the class extends `Command`