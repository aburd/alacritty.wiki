## Introduction

To reset your terminal, you can call `reset` from your shell, which is generally included with the target operating systems.

If you want to reset when you are _not_ at a shell prompt (i.e., inside some other application), we can send an escape sequence in another way.

As an example, we  can send a special escape sequence to the Nth tty:

```bash
echo -e "\ec" > /dev/pts/$N
```

Since Alacritty supports keybindings to execute arbitrary scripts, it is possible to map this reset action to some key combination.

This can be wrapped into a script, which Alacritty can be configured to execute.

## Configure alacritty

In your `alacritty.yml` config, [add a keybind](https://github.com/alacritty/alacritty/blob/dea7a0890a724c50bc5767039f45a2e3d071ee1c/alacritty.yml#L417-L638) to the script. For example, to bind `CTRL+K` to the reset action, add the following to the `key_bindings` section:

```yml
- { key: K,  mods: Ctrl,  command: path/to/reset-alacritty }
```

## Create script

You can use a script to send the desired escape code.

Place the script  in some well known location, for example `bin` in your home directory.

## Script

This script extracts the PID of Alacritty from a known environment variable, [`ALACRITTY_LOG`](https://github.com/alacritty/alacritty/blob/768f9e22854231a95b96fea58c9e1a56bbc5ec89/alacritty/src/logging.rs#L23).

`ALACRITTY_LOG` has the form `/tmp/Alacritty-1234.log`, where `1234` corresponds to the process ID of Alacritty.

```sh
#!/bin/sh
if [ -z "${ALACRITTY_LOG}" ]; then exit 1; fi

TERM_PID="${ALACRITTY_LOG//[^0-9]/}"
tty=$(ps o tty= --ppid $TERM_PID)

echo -e "\ec" > /dev/$tty
```

# References

 1. https://github.com/alacritty/alacritty/pull/4152#issuecomment-677782181
 2. https://github.com/alacritty/alacritty/issues/4199#issuecomment-685393323

## Discussions

 1. https://github.com/alacritty/alacritty/pull/4494
 2. https://github.com/alacritty/alacritty/issues/3997