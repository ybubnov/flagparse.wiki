## Basic Usage
Create a class with appropriate attributes and automatically map a class to command.

Declare the application through inheritance of the `flagparse.Command` class and let the application be named and recognized in console output.
```py
import flagparse

class Calc(flagparse.Command):
    """A simple calculator that sums numbers."""

    name = "calc"
```

Declare optional sub-command for the main command through inheritance of the `flagparse.SubCommand` class and provide all necessary command options.

Override the `handle` method to specify how the command will be handler by the application.
```py
class Sum(flagparse.SubCommand):
    """Sub-command to handle numbers summation."""

    name = "sum"
    arguments = [
        (["integers"],
         dict(metavar="INT",
              type=int,
              nargs="+",
              help="integers to be summed")),
    ]

    def handle(self, args: flagparse.Namespace) -> None:
        print(sum(args.integers))
```

Create an instance of the command by specifying a list of available sub-commands:
```py
Calc([Sum]).parse("sum 1 2 3")
# with Namespace(integers=[1, 2, 3]) as args object.
```

The declared command will be automatically mapped to a command:
```text
usage: calc [-h] {sum} ...

positional arguments:
  {sum}
    sum

optional arguments:
  -h, --help  show this help message and exit
```

```sh
calc sum 1 2 3
```

## Further Reading
More details of constructing more complex command can be found in the next pages of this wiki. See [class attributes](https://github.com/ybubnov/flagparse/wiki/Class-Attributes) for more details on available options for commands.