# Packager

## Commands

### Package

**Requires Source and Device**

Sideloads and signs a channel. This needs to be done using a stage
[[ source option | Core#source-options ]] and the stage must have a
[[ key configured | Configuration#key-configuration ]]. This command will
automatically [Rekey](https://github.com/rokudev/docs/blob/master/develop/guides/packaging.md#rekeying)
the device before packaging.

    $ roku --package --stage production

Adding the `--verbose` option will cause the command to print out the path of the pkg.

### Key

**Requires Source and Device**

Rekeys the device to a configured key. This needs to be done using a
stage [[ source option | Core#source-options ]] and the stage must have a
[[ key configured | Configuration#key-configuration ]].

    $ roku --key --stage production

### Genkey

**Requires Device**

Generates a new key using the device. Prints out the password of the new key
and saves a signed package to the [[ out file | Core#out ]] or to
`/tmp/key_<dev id>.pkg` by default.

    $ roku --genkey

## Options

### Inspect Package

Option for [[ package command | Packager#package ]] that will cause the command
tp print out the [[ inspector | Inspector ]] information after packaging.

    $ roku --package --stage production --inspect-package
