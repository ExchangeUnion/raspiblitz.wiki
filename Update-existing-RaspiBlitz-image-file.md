```bash
#!/bin/bash

set -euo pipefail

if [[ $# -ne 1 ]]; then
    echo "Usage: $0 <image>"
    exit 1
fi

MNTDIR=/mnt/pi

if [[ ! -e $MNTDIR ]]; then
    sudo mkdir "$MNTDIR"
fi

sudo mount -o loop,offset=272629760 $1 "$MNTDIR"

sudo wget -O "$MNTDIR/home/admin/00settingsMenuServices.sh" \
https://raw.githubusercontent.com/ExchangeUnion/raspiblitz/xud/home.admin/00settingsMenuServices.sh

sudo wget -O "$MNTDIR/home/admin/config.scripts/bonus.xud.sh" \
https://raw.githubusercontent.com/ExchangeUnion/raspiblitz/xud/home.admin/config.scripts/bonus.xud.sh

sudo chown 1001:1001 "$MNTDIR/home/admin/config.scripts/bonus.xud.sh"
sudo chmod a+x "$MNTDIR/home/admin/config.scripts/bonus.xud.sh"

sudo umount "$MNTDIR"
```