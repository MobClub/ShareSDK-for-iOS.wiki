1．导入SDK
  将ShareSDK文件夹到项目文件夹中夹并拖入项目中。然后打开项目设置中的Build Phases页，在“Link Binary With Libraries”一栏中，点击左下角的“＋”号；在弹出窗口里面分别将SystemConfiguration.framework、QuartzCore.framework、MessageUI.framework以及libicucore.dylib加入到项目中。如图所示：
![image](http://www.sharesdk.cn/media/attached/t1.png)

2. 配置URL Scheme
  打开*-Info.plist（*代表你的工程名字）。在配置文件中新增一项URL types
（如果存在可以不创建），展开URL types – URL Schemes，在URL Schemes下新增一项用于新浪微博授权的Scheme（如果不添加则会导致新浪微博的SSO授权方式无法返回应用）。其填写格式为：sinaweibosso.2279784657，其中后面的数字段为你在新浪微博申请的AppKey。如下图所示：
![image](http://www.sharesdk.cn/media/attached/t2.png)
  另外，如果需要使用微信或者QQ平台接口也需要在此项下面添加相应的Scheme。

3．嵌入代码
   打开*AppDelegate.h(*代表你的工程名字)。导入头文件ShareSDK.h。实现代码如下：
`
`#import <ShareSDK/ShareSDK.h>`
`- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions`
`{`
`    [AGShareSDK registerApp:@"520520test"];`
`    //省略代码`
`    ⋯⋯`
`}`
`
   然后，在处理请求URL的委托方法中加入ShareSDK的处理方法，如下：
`- (BOOL)application:(UIApplication *)application handleOpenURL:(NSURL *)url
{
    return [ShareSDK handleOpenURL:url wxDelegate:self];
}

- (BOOL)application:(UIApplication *)application openURL:(NSURL *)url sourceApplication:(NSString *)sourceApplication annotation:(id)annotation
{
    return  [ShareSDK handleOpenURL:url wxDelegate:self];
}`
   此处理方法已包括微信和QQ的回复处理，如果使用ShareSDK内置提示功能可以不需要再实现消息的微信和QQ的回复消息捕获。

4．配置社区应用信息
   打开main.m文件，导入头文件ShareConfig.h（P.S. 此头文件必须在此文件下导入，否则会导致编译不通过）。如下：
`#import <UIKit/UIKit.h>
#import <ShareSDK/ShareConfig.h>
#import "AGAppDelegate.h"

int main(int argc, char *argv[])
{
    @autoreleasepool {
        return UIApplicationMain(argc, argv, nil, NSStringFromClass([AGAppDelegate class]));
    }
}`
   打开ShareSDKConfig.h文件，根据需求设置各个平台的App相关信息（每个平台的App都需要到相应平台上进行应用登记后来取的相关信息）。


5. 用户授权
   要想操作相关平台提供的方法必须要先取得用户授权。ShareSDK提供了单独的授权接口来实现用户的登录授权。其代码如下：
`[ShareSDK authWithType:ShareTypeSinaWeibo result:^(SSAuthState state, id<ICMErrorInfo> error) {
        if (state == SSAuthStateSuccess)
        {
            NSLog(@"成功");
        }
        else if (state == SSAuthStateFail)
        {
            NSLog(@"失败");
        }
}];`

   第一个参数为需要进行授权的平台类型。第二个参数则是授权返回结果的处理方法。需要注意的是ShareSDK中提供的各种需要进行授权的接口（包括分享、获取用户信息等）都已经在内部进行授权检测判断，不需要开发者单独进行授权。
授权界面效果如下所示：
![image](http://www.sharesdk.cn/media/attached/t3.png)

   如果需要取消授权可以调用ShareSDK的cancelAuthWithType接口，如下：
[ShareSDK cancelAuthWithType:ShareTypeSinaWeibo];