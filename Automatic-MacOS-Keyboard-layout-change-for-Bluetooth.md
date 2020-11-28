For my international MacBook (US keyboard layout), I have bought a German Bluetooth Keyboard from Apple. Now the issue is, that every time I switch from/to Bluetooth Keyboard, the layout needs to change manually. Till now this was bearable. Just with installation of alacritty, this gets even more complicated, because some dead keys only work with key assignment in its config file.

Due to this I have come up with below solution. In order to make this work the keyboardSwitcher has to be installed using brew:
```
brew tap lutzifer/homebrew-tap
brew install keyboardSwitcher
```

Then in the alacritty config directory double the config files:
```sh
cd ~/.config/alacritty
cp alacritty.yml alacritty-EurKEY.yml
cp alacritty.yml alacritty-German.yml
```
BTW: I use EurKEY (https://eurkey.steffen.bruentjen.eu) instead of US layout.

The alacritty.yml will later be replaced by a symbolic link to the two different .yml files. In order to make this work, alacritty need live-config-reload enabled.

Next need the following script to be used for launchctl. Place it in a final location e.g. ~/bin/keyboard.sh and make it executable.
```sh
#!/bin/bash

PATH=/usr/bin:/bin:/usr/sbin:/sbin:/usr/local/bin:/opt/X11/bin

agent=com.jk.keyboard
p=`basename $0`
program=`pwd`/$p

if [ -f ~/Library/LaunchAgents/$agent.plist ]; then
    if [ "$1" == "REMOVE" ]; then
        echo "Uninstall $agent"
        launchctl unload ~/Library/LaunchAgents/$agent.plist
        rm ~/Library/LaunchAgents/$agent.plist
        exit
    fi
fi
if [ ! -f ~/Library/LaunchAgents/$agent.plist ]; then
    echo "Install $agent"
    cat <<EOF >~/Library/LaunchAgents/$agent.plist
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple Computer//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
      <key>Label</key>
          <string>$agent</string>
      <key>Program</key>
          <string>$program</string>
      <key>WatchPaths</key>
      <array>
        <string>/Library/Preferences/com.apple.Bluetooth.plist</string>
      </array>
  </dict>
</plist>
EOF
    launchctl load ~/Library/LaunchAgents/$agent.plist
    exit
fi

if [ $(system_profiler SPBluetoothDataType | grep -A 7 "Keyboard:$" | grep -c "Connected: Yes") -eq 1 ] ; then
    logger "Keyboard connected"
    keyboardSwitcher select "German"
    ln -sf alacritty-German.yml $HOME/.config/alacritty/alacritty.yml
else
    logger "Keyboard disconnected"
    keyboardSwitcher select "EurKEY v1.1"
    ln -sf alacritty-EurKEY.yml $HOME/.config/alacritty/alacritty.yml
fi
```

Finally install as launch agent by executing
```sh
./keyboard.sh
```
and enjoy auto-comfort.

If not happy with the result, just remove with
```sh
./keyboard.sh REMOVE
```
