# Tester

## Commands

### Test

**Requires Device and Source**

This command is designed to work with the [roku unit testing framework](https://github.com/rokudev/unit-testing-framework).
It will sideload the channel then deeplink to the channel passing in parameters
"RunTests:true". It will then connect to the main telnet port and listen for
start and end tokens, printing out everythign in between them.

    $ roku --test --stage production
