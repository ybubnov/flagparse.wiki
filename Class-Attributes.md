Flagparse allows to specify meta-information through the command class attributes to configure the CLI command. These meta-information is accessing through `__meta__` attribute of both command and sub-command classes.

Design of Flagparse defines two primary classes `Command` and `SubCommand`. Class `Command` is an entry-point of the application, additional functionality can be extended with sub-commands - instances `SubCommand` classes.

NOTE: _arguments for both command and sub-command are completely compatible with [argparse](https://docs.python.org/3/library/argparse.html)._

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

## Usage Example:
Here is an hypothetical example of `git` command with usage of the previously mentioned attributes:
```py
class Status(flagparse.SubCommand):

    name = "status"
    aliases = ["s", "stat"]
    arguments = [
        (["-s", "--short"],
         dict(action="store_true",
              help="give the output in the short-format.")),
        (["-u", "--untracked-files"],
         dict(metavar="METHOD",
              type="str",
              help="show untracked files."))]
    description = "show the working tree status."
    help = "displays paths that have differences between the file index..."

    def handle(self, args: flagparse.Namespace) -> None:
        # Process the status.


class Git(flagparse.Command):

    name = "git"
    help = "the stupid content tracker"


Git([Status]).parse()
```