Flagparse allows users to override method `handle` in order to attach processing operations for each command or sub-command. By default handler simply prints the command usage.

```py
class Cmd(flagparse.Command):

    def handle(self, args: flagparse.Namespace) -> None:
        # Handle the command.
```

## Accessing Options
Handler takes one argument: an object with specified command options. If you're familiar with `argparse` library, `Namespace` is quite the same in Flagparse.

```py
class Echo(flagparse.Command):

    arguments = [
        (["-c", "--count"],
         dict(metavar="COUNT",
              help="say 'echo' this amount of times"))]

    def handle(self, args: flagparse.Namespace) -> None:
        for _ in range(args.count):
            print("echo")
```

## Raising Errors

Flagparse provides ability to specify an exit code and optional message, when errors has occurred during processing of the command. By default exit code is `1`.

```py
class Cmd(flagparse.Command):

    def handle(self, args: flagparse.Namespace) -> None:
        # Program will exit with code 1 and the given message.
        raise flagparse.ExitError(message="something went wrong")
```
