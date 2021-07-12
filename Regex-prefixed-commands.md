# Writing regex prefixed commands

Regex prefixed commands are a way to automate command parsing, if all you need is a few mentionables and a few numbers, then this is for you !

**Be aware that variable length strings are a common way of making these commands not work, depending on how many there are and where they are placed in your parameters**

**Be aware of the ordering of your functions**, the implementation looks at each Executable method and tries to match the pattern against the arguments, if it works, it gets executed, if it doesn't, it goes to the next one.

If a command invocation does not call the correct function during testing, you can enable debug logs to print the order in which the executables are loaded.

Changing the order of the methods at a source code level is not reliable, **to fix this, specify the `order` value in the Executable annotation on each method**

## A few keywords

* [@Executable](https://github.com/freya022/BotCommands/blob/master/src/main/java/com/freya02/botcommands/prefixed/annotation/Executable.java) - marks your method as a regex based command
* [BaseCommandEvent](https://github.com/freya022/BotCommands/blob/master/src/main/java/com/freya02/botcommands/prefixed/BaseCommandEvent.java) - provides several helper methods (reply, respond, indicate errors / success, reporting exceptions...) and stronger guarantees (like never null member)
* Some annotations to construct help content:
  * [@AddExecutableHelp](https://github.com/freya022/BotCommands/blob/master/src/main/java/com/freya02/botcommands/prefixed/annotation/AddExecutableHelp.java) - Construct help for your regex based commands inside the annotated class, it will show the method parameters and an example
  * [@ID](https://github.com/freya022/BotCommands/blob/master/src/main/java/com/freya02/botcommands/prefixed/annotation/ID.java) - Specifies that this `long` parameter is an ID (such as a message ID), this modifies the help example
  * [@ArgName](https://github.com/freya022/BotCommands/blob/master/src/main/java/com/freya02/botcommands/prefixed/annotation/ArgName.java) - Forces the argument name, this means the parameter name won't be used
  * [@ArgExample](https://github.com/freya022/BotCommands/blob/master/src/main/java/com/freya02/botcommands/prefixed/annotation/ArgExample.java) - Forces the argument example, this means the default example won't be used

## Making a regex prefixed command

A regex prefixed command is almost the same as a regular prefixed command - You must extend `Command` and annotate your class with `JdaCommand`
Only difference is, you make the methods yourself.

Your method has to:
* Be public
* Have [BaseCommandEvent](https://github.com/freya022/BotCommands/blob/master/src/main/java/com/freya02/botcommands/prefixed/BaseCommandEvent.java) as first parameter
* Be annotated [@Executable](https://github.com/freya022/BotCommands/blob/master/src/main/java/com/freya02/botcommands/prefixed/annotation/Executable.java)

Note that if your command is not resolved, then the default help content will be sent, unless you override `#execute(CommandEvent)`

Example:
```java
package com.freya02.bot.commands;

import com.freya02.botcommands.BContext;
import com.freya02.botcommands.prefixed.BaseCommandEvent;
import com.freya02.botcommands.prefixed.Command;
import com.freya02.botcommands.prefixed.annotation.AddExecutableHelp;
import com.freya02.botcommands.prefixed.annotation.Executable;
import com.freya02.botcommands.prefixed.annotation.JdaCommand;
import net.dv8tion.jda.api.entities.Role;
import net.dv8tion.jda.api.entities.TextChannel;
import net.dv8tion.jda.api.entities.User;

@AddExecutableHelp
@JdaCommand(
		name = "info",
		description = "Gives information about a mentionable",
		category = "Utils"
)
public class Info extends Command {
	public Info(BContext context) {
		super(context);
	}

	@Executable
	public void userInfo(BaseCommandEvent event, User user) {
		//...
	}

	@Executable
	public void roleInfo(BaseCommandEvent event, Role role) {
		//...
	}

	@Executable
	public void textChannelInfo(BaseCommandEvent event, TextChannel textChannel) {
		//...
	}
}
```