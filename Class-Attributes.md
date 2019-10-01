Flagparse allows to specify meta-information through the command class attributes to configure the CLI command. These meta-information is accessing through `__meta__` attribute of both command and sub-command classes.

Design of Flagparse defines two primary classes `Command` and `SubCommand`. Class `Command` is an entry-point of the application, additional functionality can be extended with sub-commands - instances `SubCommand` classes.

## Command Attributes
- `name` — An application name, this value will be shown in the help message.
- `arguments` — Optional list of arguments of the application. Argument is a tuple of two elements: a list of aliases and argument options.
- `description` — Description of the application.

## Sub-command Attributes
- `name` — A sub-command name, this value will be shown in the help message.
- `aliases` — Optional list of aliases to command. Sub-command can be accessed using one of the given aliases.
- `arguments` — Optional list of arguments (flag parameters, positional arguments).
- `help` — A message that will be shown in the sub-command help screen.
- `description` — A sub-command description, short note to the sub-command.
- `subcommands` — A list of sub-command types for this sub-command. Entries of this list should be types inherited from `SubCommand` class.