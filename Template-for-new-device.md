There are four needed to add a new device. 

*NOTE*: `compile.sh` and `flashrom.sh` should pass [shellcheck](https://www.shellcheck.net)

* `README.md` - Basic read me with device specific prep work needed, how to compile and the files outputed from compiling
* `config` - A make config for the lastest commit from Coreboot master working for the device
* `compile.sh`
```sh
#!/bin/bash
# SPDX-License-Identifier: GPL-3.0+

# shellcheck disable=SC1091
source /home/coreboot/common_scripts/./variables.sh
source /home/coreboot/common_scripts/./download_coreboot.sh
source /home/coreboot/common_scripts/./config_and_make.sh


################################################################################
## MODEL VARIABLES
################################################################################
MAINBOARD=""
MODEL=""

STOCK_BIOS_ROM=""

################################################################################

###############################################
##   download/git clone/git pull Coreboot    ##
###############################################
downloadOrUpdateCoreboot



### !!!!! ADD PRECOMPILE COMMANDS HERE !!!!!
### Add any commands that are required to run before compiling CoreBoot.
### Example:  compile ifdtool and use output to parse stock rom (see x220/compile.sh)



##############################
##   Copy config and make   ##
##############################
configAndMake

#####################
##   Post build    ##
#####################
if [ ! -f "$DOCKER_COREBOOT_DIR/build/coreboot.rom" ]; then
  echo "Uh oh. Things did not go according to plan."
  exit 1;
else
  mv "$DOCKER_COREBOOT_DIR/build/coreboot.rom" "$DOCKER_COREBOOT_DIR/coreboot_$MAINBOARD-$MODEL-complete.rom"
  sha256sum "$DOCKER_COREBOOT_DIR/coreboot_$MAINBOARD-$MODEL-complete.rom" > "$DOCKER_COREBOOT_DIR/coreboot_$MAINBOARD-$MODEL-complete.rom.sha256"

  ### !!!!! ADD POST COMPILE COMMANDS HERE!!!!
  ### Add any commands that are required to run after compiling CoreBoot.
  ### Example:  splitting complete rom (see x230/compile.sh)
fi
```

* `flashrom.sh`

```sh
#!/bin/bash
# SPDX-License-Identifier: GPL-3.0+
set -e

flashrom -r "$1.backup" <REPLACE WITH -p INTERNAL FLASH COMMAND FOR DEVICE> && flashrom -w "$1" <REPLACE WITH -p INTERNAL FLASH COMMAND FOR DEVICE> 
```

