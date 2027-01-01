# Linux fundamentals

## Compare symbolic and hard links

Use a temporary directory so the experiment only affects the files you create.

```bash
work=$(mktemp -d)
cd "$work" || exit 1
printf 'sample\n' > original.txt
ln original.txt hard.txt
ln -s original.txt soft.txt
ls -li
mv original.txt renamed.txt
cat hard.txt
readlink soft.txt
test -L soft.txt && test ! -e soft.txt && echo 'Dangling symbolic link'
```

The hard link shares the original inode and still reads the data after the rename. The symbolic link stores the old pathname. Hard links must stay within one filesystem.

## Users and logs

On Debian-based systems, `adduser` provides an interactive account setup. The lower-level `useradd` is useful in scripts where options such as the home directory and login shell are explicit. Inspect local settings with `id`, `getent passwd "$USER"` and `useradd -D`.

On a machine running systemd, inspect the current boot with `journalctl -b -p warning --no-pager`. Narrow the search to a unit and time window with `journalctl -u ssh.service --since '15 minutes ago'`. Unit names vary by distribution.

## Capture a snapshot

Run `bash shell-scripting/script.sh` from this directory. It prompts for a name and run label, prints disk usage and saves a process list in the ignored result_file directory. Review the logs before sharing them.
