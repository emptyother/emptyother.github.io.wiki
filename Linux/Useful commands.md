# Useful commands

## List files with human-readable details

	ls -lh

## Copy all files including permissions

	cp -rp [source] [target]

To preserve permissions, use -p. To copy recursive, use -r. Should be done by root.

Source: http://unix.stackexchange.com/questions/43605/how-do-i-copy-a-folder-keeping-owners-and-permissions-intact

## Setting permissions

### Chmod

Setting permissions.

### Chown

Setting ownership. Can also set group.

### Chgrp

Setting group ownership.

## Unzip gzip files

Use guzip command as follows:

	$ gunzip file.gz

OR

	$ gzip -d file.gz