# Inspector

## Commands

### Inspect

**Requires Device**

Inspect a packaged channel. It will print out several lines of information
about the pkg that is sometimes required when submitting an update to a live
channel.

Must use two options, [[ in | Core#in ]] to specify the pkg file, and
[[ password | Inspector#password ]] to specify the password of the key used to
sign the pkg.

    $ roku --inspect --in /tmp/channel.pkg --password "password"

### Screencapture

**Requires Device**

Take and download a screencapture from a roku device. Will save the
screencapture to the file/folder defined in the [[ out | Core#out ]] options or
defaults to /tmp/dev\_<timestamp>.<ext>

    $ roku --screencapture --out /tmp/dev.png

## Options

### Password

Supplies the password to be used to [[ inspect | Inspector#inspect ]] a signed
package.

    $ roku --inspect --in /tmp/channel.pkg --password "password"
