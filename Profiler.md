# Profiler

## Commands

### Profile

**Requires Device**

This command will run different profiling tasks on the device to provide
profiling information about the currently sideloaded channel. Can run the
following tasks:

#### stats

Runs the `sgnodes all` command on the device and prints out counts of each type
of node.

    $ roku --profile stats

#### all

Runs the `sgnodes all` command on the device and prints out all of the response

    $ roku --profile all

#### images

Runs the `r2d2_bitmaps` command on the device and prints out all of the response

    $ roku --profile images

#### textures

Runs the `loaded_textures` command on the device and prints out all of the response

    $ roku --profile textures
