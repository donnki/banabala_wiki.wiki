###起因
每次在xcode中选择achieve时，均需要完整重新编译一遍整个工程。对于普通IOS工程还好，但是对于打包cocos2dx时，由于源文件众多，导致每打一次包可能需要花上十几分钟甚至更长。因此花了点时间研究下如何才能不重新编译直接打包。

###思路
避免重新编译，将已经编译好的app使用adhoc.mobileprovision和distribution重新签名后打包。

###预备
1. 已编译好的.app包，通常在~/Library/Xcode/DerivedData/XXXX/Build/Products/Debug-iphoneos/里，也可以直接在xcode工程的Products里右键Show In Finder里直接打开
2. 在developer.apple.com的provision profile里生成产品的Adhoc证书，并手动下载到本地目录

###过程
1. 从Build/Products/Debug-iphoneos/中拷出XXXX.app至一个临时目录Payload
1. 删除Payload/XXXX.app/_CodeSignature/目录
1. 新建一个entitlements.plist文件，内容如下
<code>
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
<key>application-identifier</key>
<string>3E63L19TVQ.my.test.app</string>
<key>get-task-allow</key>
<false/>
</dict>
</plist>
</code>
1. 使用证书进行签名：`codesign -f -s "$SIGNATURE" --entitlements entitlements.plist "Payload/$APP_NAME.app"`
