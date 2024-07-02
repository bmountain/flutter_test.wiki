- Code Signing Error: No profiles for 'com.xxx.yourApp' were found

iOS App Development provisioning profileがない． Xcodeから一度ビルドすると作成されて以降VSCodeからでも起動できる

- Target of URI doesn't exist 'package:flutter/material.dart'

追加パッケージがインストールされていない．インストールする：
```
flutter packages get
flutter packages upgrade
```

- `require': cannot load such file
ffiがインストールされていない可能性あり
```
sudo gem install ffi
```

- wrong argument type String (expected Regexp)
[これ](https://github.com/CocoaPods/CocoaPods/issues/12407#issuecomment-2161794791)でなぜかなおった

-  Automatically assigning platform `iOS` with version `12.0` on target `Runner` because no platform was specified.
https://zenn.dev/junki555/articles/8d0b962d2e6c1fa4d8ca