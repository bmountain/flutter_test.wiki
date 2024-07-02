- Code Signing Error: No profiles for 'com.xxx.yourApp' were found

iOS App Development provisioning profileがない． Xcodeから一度ビルドすると作成されて以降VSCodeからでも起動できる

- Target of URI doesn't exist 'package:flutter/material.dart'

追加パッケージがインストールされていない．[インストール](https://stackoverflow.com/questions/44909653/visual-studio-code-target-of-uri-doesnt-exist-packageflutter-material-dart)する．

- `require': cannot load such file
ffiがインストールされていない可能性あり
```
sudo gem install ffi
```

- wrong argument type String (expected Regexp)
[これ](https://github.com/CocoaPods/CocoaPods/issues/12407#issuecomment-2161794791)でなぜかなおった