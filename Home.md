# How to integrate ShareSDK easily

## Step 1：Import the ShareSDK to your project

1、Download the latest version of the ShareSDK, then you will get the following files.

![img](http://www.mob.com/html/images/github/sharesdk-integrate-1.png)

2、Select the ShareSDK file and drag into your project (or just holding down the Control key on your keyboard and click your project,namely right-click your project, and choose “Add Files to …”).

then you will see the following window, check the "Copy items into destination group's folder (if needed)" and click "Finish" button.

![img](http://www.mob.com/html/images/github/sharesdk-integrate-2.png)

3、Now you have added the ShareSDK file to your project and it will look like this:

![img](http://www.mob.com/html/images/github/sharesdk-integrate-3.png)

## Step 2：add the necessary Framework

**Indispensable Framework：**

SystemConfiguration.framework  
QuartzCore.framework  
CoreTelephony.framework  
libicucore.dylib 
libz.1.2.5.dylib

**Optional Framework：**
Social.framework     necessary for the SSO Login Tencent weibo（iOS6.0+）
Accounts.framework   necessary for the SSO Login Tencent weibo（iOS6.0+）

libstdc++.dylib       necessary for the SSO Login of QZone or QQ Friend share 
libsqlite3.dylib      necessary for the SSO Login of QZone or QQ Friend share 
Security.framework    necessary for the SSO Login of QZone or QQ Friend share or Google+ platform

CoreMotion.framework        necessary for Google+ platform
CoreLocation.framework      necessary for Google+ platform 
MediaPlayer.framework       necessary for Google+ platform 
CoreText.framework          necessary for Google+ platform
AssetsLibrary.framework     necessary for Google+ platform 
MessageUI.framework         necessary for Mail or SMS 

The steps of adding the framework:

![img](http://www.mob.com/html/images/github/sharesdk-integrate-4.png)


## Step3: import the header files and register for a Appkey

1、Log in to http://reg.sharesdk.cn/ to register to be a Mob developer , and click [here](http://dashboard.mob.com/ShareSDK#/) to create a Mob application, then you will get the Appkey.

2、Open AppDelegate.m to import the .h file 

```
#import <ShareSDK/ShareSDK.h>
```

and add the initialize code to the -(BOOL)application: didFinishLaunchingWithOptions: method 
```
-	(BOOL)application:(UIApplication )application didFinishLaunchingWithOptions:(NSDictionary )launchOptions 
{     
       [ShareSDK registerApp:@"***"]; // *** is the AppKey that you just got 
       //……     
       return YES; 
}

```

## Step 4：choose the platforms that you need and initialize them

Add the the initialized codes of platform that you need to the -(BOOL) application: didFinishLaunchingWithOptions: method

```
-	(BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions 
{     
[ShareSDK registerApp:@"***"];  //you just added it

//… … 

//Initialize SinaWeibo Application 
[ShareSDK connectSinaWeiboWithAppKey:@"3201194191"                              
appSecret:@"0334252914651e8f76bad63337b3b78f"                              
redirectUri:@"http://appgo.cn"];      
   
//Initialize QZone Application 
[ShareSDK connectQZoneWithAppKey:@"100371282"                              
appSecret:@"aed9b0303e3ed1e27bae87c33761161d"];   

//Initialize Facebook Application 
[ShareSDK connectFacebookWithAppKey:@"107704292745179"                              
appSecret:@"38053202e1a5fe26c80c753071f0b573"];   
  
//Initialize Twitter Application 
[ShareSDK connectTwitterWithConsumerKey:@"mnTGqtXk0TYMXYTN7qUxg"                              
consumerSecret:@"ROkFqr8c3m1HXqS3rm3TJ0WkAJuwBOSaWhPbZ9Ojuc"                              
redirectUri:@"http://www.sharesdk.cn"];    

//… … 
return YES;
}

}
```

> PS:the parameters of above connect… method are relevant with the social platform.If you don’t have the platform’ application, then you should go that platform and create one.

## Step 5：point out the rootViewController

If you create the project with storyboard ,then just ignore this step,
the system will set the rootViewController automatically.

Otherwise,you must set the rootViewController in the -(BOOL)application:
didFinishLaunchingWithOptions: method,or it may cause some error(s). The codes may look like this:

```
-	(BOOL)application:(UIApplication )application didFinishLaunchingWithOptions:(NSDictionary )launchOptions 
{     
//……      
self.window = [[[UIWindow alloc] initWithFrame:[[UIScreen    
mainScreen] bounds]] autorelease];      
self.viewController = [[[UINavigationController alloc] init]
autorelease];             
self.window.rootViewController = self.viewController;     
[self.window makeKeyAndVisible];
       return YES; 
}

```

## Step 6：construct the share content and share it

1、Create an object that conforms to ISSContent protocol. Please refer to ShareSDK.h in ShareSDK.framework or ShareSDKDemo to get the specific usage.

2、To show the share content view ,you need to call the showShareActionSheet… method.

3、Share content event usually goes after the ViewDidAppear event, in response to some action(such as a button is pressed). If you really would like to click the button and show the share content view,then you may add the following codes to the buttonPressed method.

```
NSString *imagePath = [[NSBundle mainBundle] pathForResource:@"ShareSDK"  ofType:@"jpg"];  //make sure you actually have the picture in your project

//Create a share content object
id<ISSContent> publishContent = [ShareSDK content:@"Share Content"                                           
          defaultContent:@" The default share content. No content displayed"                                                            
image:[ShareSDK imageWithPath:imagePath]                                              
title:@"ShareSDK"                                          
  url:@"http://www.sharesdk.cn"                                           
description:@"This is a test message"                                             
  mediaType:SSPublishContentMediaTypeNews];

//show share content view 
[ShareSDK showShareActionSheet:nil                     
                       shareList:nil                     
                         content:publishContent         
                  statusBarTips:YES                      
                    authOptions:nil                      
                   shareOptions: nil                     
                          result:^(ShareType type, SSResponseState state, id<ISSPlatformShareInfo> statusInfo, id<ICMErrorInfo> error, BOOL end) 
{                                                
if (state == SSResponseStateSuccess)                                                            
{                                         
             NSLog(@"Share Success!");                                        
       }                                         
else if (state == SSResponseStateFail)                                                      
{                                         
NSLog(@"Share Fail,Error code:%d,Error description:%@", [error  
errorCode], [error errorDescription]);                                                
       }                             
}];

```

Congratulations!you make it and the result may look like the following snapshop.

![img](http://www.mob.com/html/images/github/sharesdk-integrate-5.png)

![img](http://www.mob.com/html/images/github/sharesdk-integrate-6.png)


## Option 1：The way to share content for iPad 

1、If you need to use ShareSDK on the iPad,you need to use the +container method of ShareSDK class to create an object that conforms to ISSContainer protocol. 
and call setIPadContainer series method to set the iPad container.

2、In general, we recommend you to use a child view of ViewController as the "anchor" to be the container. It can be an button、custom view etc. Only in this way do the share view and authorization view display correctly.

3、Call the showShareActionSheet… method. And notice that the above container object should be one of the parameters. Here is an example:

```
//1,Create a container object
id<ISSContainer> container = [ShareSDK container]; 

//2,set the iPad container(in this example sender is a button)
[container setIPadContainerWithView:sender  
                          arrowDirect:UIPopoverArrowDirectionUp];

//3,Pop-up the share menu 
[ShareSDK showShareActionSheet:container                          
                   shareList:nil       
                     content:publishContent         
              statusBarTips:YES                         
                authOptions:authOptions                        
               shareOptions:shareOptions                          
                      result:^(ShareType type, SSResponseState state, id<ISSPlatformShareInfo> statusInfo, id<ICMErrorInfo> error, BOOL end) 
{                                 
     if (state == SSResponseStateSuccess)                                 
     {                                     
         NSLog(@"Share Success!");                                 
     }                                 
     else if (state == SSResponseStateFail)                                 
     {                                     
         NSLog(@"Share Fail,Error code:%d,Error description:%@", 
         [error errorCode], [error errorDescription]);                                 
     }                             
}]; 
```

## Option 2：Use “The Sever Hosting” Mode to initialize SDK

1、The Sever Hosting mode is a way that never need to initialize the social platform information in code any more.You can just set the social platform informations(such as Appkey、AppSecret etc) in mob management background system(http://dashboard.mob.com/). And it looks like this:

![img](http://www.mob.com/html/images/github/sharesdk-integrate-7.png)

2、Here are the codes that replace the Step 3 and Step 4 to initialize the ShareSDK and social platforms:

```
#import <ShareSDK/ShareSDK.h>
```

```
-	(BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions 
{     
//[ShareSDK registerApp:@"***"]; // *** is the Appkey of Mob app

// Here is the way of using The Sever Hosting mode
//the parameter YES means use The Sever Hosting mode
      [ShareSDK registerApp:@"***" useAppTrusteeship:YES];    
      //……      
      return YES; 
}
```
3、When changing the configuration information of Mob application in The Server Hosting mode, it needs some time(about 15 minutes) to really get worked. 
SDK provides a waitAppSettingComplete methods to make sure the change is getting works.You can use it like this: 

```
[ShareSDK waitAppSettingComplete:^{          
      // Calls the ShareSDK API  
}];
```

## Option 3：the specific way to integrate WeChat

There is a [WeChat platform integration examples](https://github.com/ShareSDKPlatform/ShareSDKWeChatIntegrationSample) available for download.

Login WeChat open platform (http://open.weixin.qq.com/). Registration application and obtain the AppID, open *-Info.plist (* represents your project name). Add a WeChat callback URL Scheme, The format is: WeChat AppID (eg: wx4868b35061f87885). Procedure as shown:

![img](http://getsharesdk.com/doc/images/7/75/ios_doc_009.png)

Open * AppDelegate.m (* represents your project name), import WeChat SDK header file:

```
#import "WXApi.h"
```

Check whether the handleOpenURL method added, if not then add the following code:

```
- (BOOL)application:(UIApplication *)application  handleOpenURL:(NSURL *)url
{
    return [ShareSDK handleOpenURL:url
                            wxDelegate:self];
}

- (BOOL)application:(UIApplication *)application
                openURL:(NSURL *)url
                sourceApplication:(NSString *)sourceApplication
                annotation:(id)annotation
{
    return [ShareSDK handleOpenURL:url
                   sourceApplication:sourceApplication
                   annotation:annotation
                   wxDelegate:self];
}
```

* Native code initialization

In - application: didFinishLaunchingWithOptions: method add the following statement:

```
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
       //...

       //Initialize WeChat Application
      [ShareSDK connectWeChatWithAppId:@"wx6dd7a9b94f3dd72a"  // This parameter is the AppID of WeChat Application
                             wechatCls:[WXApi class] ];
      //...
}
```

* Server hosting mode initialization

In this mode does not require initialize the application configuration by native code. Since need to rely on WeChat SDK to share, so you need to import the WeChat SDK classes. In - application: didFinishLaunchingWithOptions: method, add the following statement:

```
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
       //...

      // Importing WeChat SDK, if you do not share the WeChat can not call this method
      [ShareSDK importWeChatClass:[WXApi class] ];

       //...
}
```

## Option: Configure QQ Platform

Login QQ Connect website (http://connect.qq.com/). Registered as a developer and registration applications made AppId (can be used the configure QZone application Id). Open *-Info.plist(* represents your project name). Add a callback for QQ client URL Scheme. in the format: "QQ" + AppId hexadecimal number (hexadecimal number conversion is not enough if appId 8 in leading zeros, such as the conversion is: 5FB8B52, then eventually fill as: QQ05FB8B52). Procedure as shown:

![img](http://getsharesdk.com/doc/images/7/75/ios_doc_009.png)

Then open the project * AppDelegate.m (* represents your project name) file, import QQSDK header file:

```
#import <TencentOpenAPI/QQApiInterface.h>
#import <TencentOpenAPI/TencentOAuth.h>
```

Check whether the method handleOpenURL added, if not then add the following code:

```
- (BOOL)application:(UIApplication *)application  handleOpenURL:(NSURL *)url
{
    return [ShareSDK handleOpenURL:url
                            wxDelegate:self];
}

- (BOOL)application:(UIApplication *)application
                openURL:(NSURL *)url
                sourceApplication:(NSString *)sourceApplication
                annotation:(id)annotation
{
    return [ShareSDK handleOpenURL:url
                   sourceApplication:sourceApplication
                   annotation:annotation
                   wxDelegate:self];
}
```

* Native code initialization:

In - (BOOL)application: didFinishLaunchingWithOptions: method, Add the following statement:

```
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
        //...

        //Initialize QQ Platform
        [ShareSDK connectQQWithQZoneAppKey:@"100371282"                 //Fill in the application of QQ AppId
                         qqApiInterfaceCls:[QQApiInterface class]
                           tencentOAuthCls:[TencentOAuth class] ];

        //...
}
```

* Server hosting mode initialization

In this mode does not require initialize the application configuration by native code. Since need to rely on QQ SDK to share, so you need to import the QQ SDK classes. In - application: didFinishLaunchingWithOptions: method, add the following statement:

```
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
        //...

        //Importing QQ Connect and QQ friends require external libraries type, and if you do not QZone SSO and QQ friends to share can not call this method
        [ShareSDK importQQClass:[QQApiInterface class] 
                tencentOAuthCls:[TencentOAuth class] ];


        //...
}
```

> Note: The mobile QQ developer platform registered appId, when initializing need to use -connectQQWithAppId:qqApiCls: method.

## Option: Configure Google+ Platform

Login Google+ Developer Platform (https://code.google.com/apis/console/) Register the application and get the ClientID.

Confirm whether GoogleOpenSource.framework and GooglePlus.framework have been added to the project. if not, from ShareSDK package Extend directory to GooglPlusSDK dragged into the project directory. As shown:

![img](http://getsharesdk.com/doc/images/3/39/ios_doc_010.png)

Open the Build Settings, add -ObjC to Other linker flags. Procedure as shown:

![img](http://getsharesdk.com/doc/images/c/c1/ios_doc_011.jpg)

Open (* represents your project name) *-Info.plist. Add a URL Scheme for Google+ callback client, in the format: BundleID (eg cn.appgo.sharebyone). Meanwhile URL identifier also need to fill BundleID. Procedure as shown:

![img](http://getsharesdk.com/doc/images/a/a6/ios_doc_012.jpg)

Then open the project * AppDelegate.m (* represents your project name) file. Importing Google+ header files:

```
#import <GoogleOpenSource/GoogleOpenSource.h>
#import <GooglePlus/GooglePlus.h>
```

Check whether the method handleOpenURL added, if not then add the following code:

```
- (BOOL)application:(UIApplication *)application  handleOpenURL:(NSURL *)url
{
    return [ShareSDK handleOpenURL:url
                            wxDelegate:self];
}

- (BOOL)application:(UIApplication *)application
                openURL:(NSURL *)url
                sourceApplication:(NSString *)sourceApplication
                annotation:(id)annotation
{
    return [ShareSDK handleOpenURL:url
                   sourceApplication:sourceApplication
                   annotation:annotation
                   wxDelegate:self];
}
```

* Native code initialization:

In - application: didFinishLaunchingWithOptions: method Add the following statement:

```
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
       //...

       //Initialize Google+ Platform
       [ShareSDK connectGooglePlusWithClientId:@"232554794995.apps.googleusercontent.com"        //Fill in the ClientID of application 
                                             clientSecret:@"PEdFgtrMw97aCvf0joQj7EMk"                                          //Fill in the ClientSecret of application
                                             redirectUri:@"http://localhost"                                                               //Redirect uri
                                             signInCls:[GPPSignIn class]
                                             shareCls:[GPPShare class] ];

       //...
}
```

* Server hosting mode initialization

In this mode does not require initialize the application configuration by native code. Since need to rely on Google+ SDK to share, so you need to import the Google+ SDK classes. In - application: didFinishLaunchingWithOptions: method, add the following statement:

```
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
       //……

       [ShareSDK importGooglePlusClass:[GPPSignIn class]
                            shareClass:[GPPShare class] ];

       //……
}
```

> Note: integration of this platform, the system can only run on iOS 5.0 version above.

## Option: Configure Pinterest Platform

Login Pinterest Developer Platform (http://developers.pinterest.com/) registration application and get the ClientID.

Confirm whether Pinterest.framework been added to the project, if not from ShareSDK package Extend directory to Pinterest.embeddedframework dragged into the project directory. Figure:

![img](http://getsharesdk.com/doc/images/f/f9/ios_doc_013.png)

Open *-Info.plist (* represents your project name). Find the URL types configuration items (if not then add), in the URL types -- URL Schemes add a Scheme for Pinterest's (if not add will cause not return application). The format is: pin + clientID (which you are applying in Pinterest clientID). Such as: pin1432928. As shown:

![img](http://getsharesdk.com/doc/images/e/e5/ios_doc_014.jpg)

Then open *AppDelegate.m (* represents your project name) file, import Pinterest header files:

```
#import <Pinterest/Pinterest.h>
```

Check whether the method handleOpenURL added, if not then add the following code:

```
- (BOOL)application:(UIApplication *)application  handleOpenURL:(NSURL *)url
{
    return [ShareSDK handleOpenURL:url
                            wxDelegate:self];
}

- (BOOL)application:(UIApplication *)application
                openURL:(NSURL *)url
                sourceApplication:(NSString *)sourceApplication
                annotation:(id)annotation
{
    return [ShareSDK handleOpenURL:url
                   sourceApplication:sourceApplication
                   annotation:annotation
                   wxDelegate:self];
}
```

* Native code initialization:

In - application: didFinishLaunchingWithOptions: method add the following statement:

```
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
       //...

       //Initialize Pinterest
       [ShareSDK connectPinterestWithClientId:@"1432928"       //This parameter is the application ClientID
                                pinterestCls:[Pinterest class] ];


       //...
}
```

* Server hosting mode initialization

In this mode does not require initialize the application configuration by native code. Since need to rely on Pinterest SDK to share, so you need to import the Pinterest SDK classes. In - application: didFinishLaunchingWithOptions: method, add the following statement:

```
[ShareSDK importPinterestClass:[Pinterest class] ];
```

## Option: Configure YiXin Platform

Login YiXin open platform (http://open.yixin.im/) registration application and get the AppID, open *-Info.plist (* represents your project name). Add a URL Scheme for the client callback, in the format: YiXin AppID (eg: yx0d9a9f9088ea44d78680f3274da1765f). Procedure as shown:

![img](http://getsharesdk.com/doc/images/7/75/ios_doc_009.png)

Open * AppDelegate.m (* represents your project name) file, import YiXin SDK header file:

```
#import "YXApi.h"
```

Check whether the method handleOpenURL added, if not then add the following code:

```
- (BOOL)application:(UIApplication *)application  handleOpenURL:(NSURL *)url
{
    return [ShareSDK handleOpenURL:url
                            wxDelegate:self];
}

- (BOOL)application:(UIApplication *)application
                openURL:(NSURL *)url
                sourceApplication:(NSString *)sourceApplication
                annotation:(id)annotation
{
    return [ShareSDK handleOpenURL:url
                   sourceApplication:sourceApplication
                   annotation:annotation
                   wxDelegate:self];
}
```

* Native code initialization:

In - application: didFinishLaunchingWithOptions: method add the following statement:

```
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
       //……

       //Initialize YiXin Platform
       [ShareSDK connectYiXinWithAppId:@"yx0d9a9f9088ea44d78680f3274da1765f"
                             yixinCls:[YXApi class] ];

      //……
}
```

* Server hosting mode initialization

In this mode does not require initialize the application configuration by native code. Since need to rely on YiXin SDK to share, so you need to import the YiXin SDK classes. In - application: didFinishLaunchingWithOptions: method, add the following statement:

```
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions
{
       //……

      //Importing YiXin needs external library type, if you do not share the YIXin can not call this method
      [ShareSDK importYiXinClass:[YXApi class] ];

       //……
}
```