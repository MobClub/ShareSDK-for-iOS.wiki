# iOS Getting Started Guide

## Step1: The ShareSDK into your project. 

* Login ShareSDK official website to download and extract the latest version of the SDK. If you have not downloaded yet, please [click here](http://sharesdk.cn/Download) to download or access http://sharesdk.cn/Download. After extracting the following diagram

![img](http://getsharesdk.com/doc/images/c/ca/ios_doc_001.png)

* Put the ShareSDK framework directory into your project

Decompress the SDK download archive. Directly drag ShareSDK directory to the project, as shown:

![img](http://getsharesdk.com/doc/images/c/cc/ios_doc_002.png)

After dragging the project, the following dialog box, check the "Copy items into destination group's folder (if needed)", and click "Finish" button, as

![img](http://getsharesdk.com/doc/images/4/4b/ios_doc_003.png)

After importing the final results as shown below:

![img](http://getsharesdk.com/doc/images/e/e6/ios_doc_004.png)

> Note: Be sure to select "Create groups for any added folders" radio button group in the steps above. If you choose the "Create folder references for any added folders", a reference to a blue folder will be added to the project and can not find its resources.

## Step2: Add dependency

Add the following framework to your project:

```
SystemConfiguration.framework

QuartzCore.framework

CoreTelephony.framework

libicucore.dylib

libz.1.2.5.dylib

libstdc++.dylib        if not use the SSO Login of QZone or QQ Friend share can not add.

libsqlite3.dylib        if not use the SSO Login of QZone or QQ Friend share can not add.

Security.framework        if not use the SSO Login of QZone or QQ Friend share or Google+ can not add.

CoreMotion.framework        if not use Google+ can not add

CoreLocation.framework        if not use Google+ can not add

MediaPlayer.framework        if not use Google+ can not add

CoreText.framework        if not use Google+ can not add

AssetsLibrary.framework        if not use Google+ can not add

MessageUI.framework        if not use Mail or SMS can not add
```

Adding steps shown below:

![img](http://getsharesdk.com/doc/images/6/63/ios_doc_005.jpg)

## Step3: Import the header files and registry ShareSDK AppKey

* Login ShareSDK official website add applications and get AppKey. If you have not yet registered, please click here to register

* Initialization ShareSDK

Open *AppDelegate.m (* represents your project name), import ShareSDK.h header file:

```
#import <ShareSDK/ShareSDK.h>
```

In the - (BOOL) application: didFinishLaunchingWithOptions: method calls registerApp method to initialize the SDK

```
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
    [ShareSDK registerApp:@"api20"];     // Parameter is the AppKey that added ShareSDK application from the official website
    
    //……
    return YES;
}
```
