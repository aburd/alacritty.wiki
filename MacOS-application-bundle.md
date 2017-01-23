If you'd like to have a nice MacOS application bundle, this worked best for me: (thanks [@zaius](https://github.com/zaius) for [the inspiration](https://github.com/zaius/alacritty/commit/a6d39836cac7405acdf20c584b9ed44959ad4d8c))

```bash
mkdir -p /Applications/Alacritty.app/Contents/MacOS
cp target/release/alacritty /Applications/Alacritty.app/Contents/MacOS
cat > /Applications/Alacritty.app/Contents/MacOS/Info.plist <<INFO_PLIST
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>NSHighResolutionCapable</key>
    <true/>
    <key>CFBundlePackageType</key>
    <string>APPL</string>
    <key>LSApplicationCategoryType</key>
    <string>public.app-category.developer-tools</string>
    <key>LSEnvironment</key>
    <dict>
      <key>HOME</key>
      <string>$HOME</string>
      <key>PATH</key>
      <string>$PATH</string>
   </dict>
  </dict>
</plist>
INFO_PLIST