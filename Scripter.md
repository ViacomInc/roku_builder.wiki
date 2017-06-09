# Scripter

## Commands

### Print

**Requires Source**

Prints out various information about the channel. The following fields can be
printed:

  * root_dir - Root Directory
  * app_name - Application name from roku builder config
  * title - Channel title from manifest
  * build_version - Build version from manifest
  * app_version - Major and monior version from manifest (eg. 1.0)

Command needs to have a [[ source option | Core#source-options ]] as well.

    $ roku --print root_dir --working
