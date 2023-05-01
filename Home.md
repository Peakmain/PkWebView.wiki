Welcome to the PkWebView wiki!
- WebView组件的封装，实现秒开
- 项目地址：https://github.com/Peakmain/PkWebView
- **使用文档链接:** https://github.com/Peakmain/PkWebView/wiki


### 怎样使用
**Step 1. Add the JitPack repository to your build file**

Add it in your root build.gradle at the end of repositories:
```
	allprojects {
		repositories {
			...
			maven { url 'https://jitpack.io' }
		}
	}
```
but If it is a new version of Android studio,Add it in your root setting.gradle at the end of repositories:
```
dependencyResolutionManagement {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}
```
**Step 2. Add the dependency**
```
	dependencies {
	        implementation 'com.github.Peakmain:PkWebView:+'
	}
```
### 功能列表
#### 一、Application中初始化WebView参数
```
class App : Application() {
    override fun onCreate() {
        PkWebViewInit.Builder(this)
            //设置WebViewSetting
            .setWebViewSetting(DefaultInitWebViewSetting())
            //设置WebViewClient
            .setWebViewClient(DefaultWebViewClientCallback())
            //设置WebViewChromeClient
            .setWebViewChromeClient(DefaultWebViewChromeClientCallback())
            //设置LoadingView
            .setLoadingWebViewState(LoadingWebViewState.HorizontalProgressBarLoadingStyle)
            .setLoadingView(ReplaceLoadingConfigImpl())
            //设置没有网络View
            .setNoNetWorkView(com.peakmain.webview.R.layout.webview_no_network, null)
            .setNoNetWorkView(FrameLayout(this), null)
            //设置userAgent
            .setUserAgent(BuildConfig.config.userAgent)
            //设置WebView的数量
            .setWebViewCount(5)
            //设置接收H5通信的协议
            .registerEntities(OnlineServiceHandle::class.java, PageActionHandle::class.java)
            //设置解析url中的params的key
            .setEventParamsKey("param")
            //创建WebView
            .build()
        super.onCreate()
    }
}
```
##### 1、
#### 关于我
- 简书([https://www.jianshu.com/u/3ff32f5aea98](https://www.jianshu.com/u/3ff32f5aea98))
- 我的GitHub地址([https://github.com/Peakmain](https://links.jianshu.com/go?to=https%3A%2F%2Fgithub.com%2FPeakmain))

