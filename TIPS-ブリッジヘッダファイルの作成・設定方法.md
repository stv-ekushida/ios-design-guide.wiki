## 設定
※Xcodeのブリッジヘッダファイル作成ダイアログからから作成した場合は不要

1. Xcodeの TARGETS > Build Settings を選択
2. Swift Compiler – Code Generation > Objective-C Bridging Header
3. `$(SRCROOT)/$(PRODUCT)/<ブリッジヘッダファイル名>.h` をセットする