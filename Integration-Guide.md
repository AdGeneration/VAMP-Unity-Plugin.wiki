# Unity Plugin 実装マニュアル / 動画リワード広告（VAMP）
## はじめに
Unityでの開発に必要な環境がインストールされていることを前提としています。

### 対応バージョン
|platform|version|
|---|---|
|Unity|5.6+|
|iOS|8.0+|
|Android|4.3+|

## 1. Unity PluginとVAMPを含めた各社アドネットワークのSDKをダウンロードする
Unity Plugin  
https://github.com/AdGeneration/VAMP-Unity-Plugin/releases/tag/v3.0.4

iOS SDK  
https://github.com/AdGeneration/VAMP-iOS-SDK/releases/tag/3.0.4

Android SDK  
https://github.com/AdGeneration/VAMP-Android-SDK/releases/tag/v3.0.4

## 2. プロジェクトにpackageをインポートする
#### 2.1 Assets > Import Package > Custom Package を選択します。
<a href="images/man_2_1.png" target="unity_man"><kbd><img src="images/man_2_1.png" width="480" alt="packageのインポート画面呼び出し"></kbd></a>  

#### 2.2 VAMP_UnityPluginフォルダの中のvamp_for_unity.unitypackageを選択し、インポートします。
<a href="images/man_2_2.png" target="unity_man"><kbd><img src="images/man_2_2.png" width="354" alt="packageのインポート"></kbd></a>  


#### 2.3 Assets配下に以下の構成でファイルが格納されます。

```
・plugins
├ VAMPUnitySDK.cs
├・Android
│└AndroidManifest.xml
└・iOS
　└VAMPNI.mm
```
※ 同名のファイルが存在する場合は上書きされます。

※ VAMPMonoBehaviour.csはv2.0.3から不要となりました。

## 3. iOS用SDKをプロジェクトに追加する
ダウンロードしたiOS_vx.x.xフォルダのforUnity/SDK_forUnityフォルダの中に入っているVAMP.embeddedframeworkを、UnityプロジェクトのiOS配下のsdkフォルダに配置してください。（sdkフォルダがない場合は作成してください。）  
その他、アドネットワークのSDKも同様に配置してください。

<a href="images/man_3.png" target="unity_man"><kbd><img src="images/man_3.png" width="480" alt="iOSのSDKインポート"></kbd></a>  
※ ファイルは最新版のみ置いてください。  

## 4. Android用SDK、jsをプロジェクトに追加する
ダウンロードしたforUnity/SDK_forUnityフォルダの中に入っているVAMP-vx.x.x.aar、その他アドネットワークSDKをUnityプロジェクトのAndroid配下のlibsフォルダに配置してください。（libsフォルダがない場合は作成してください。）  
<a href="images/man_4_1.png" target="unity_man"><kbd><img src="images/man_4_1.png" width="480" alt="AndroidのSDKインポート"></kbd></a>  
ダウンロードしたforUnity/assets/jsフォルダの中に入っているjsファイルをUnityプロジェクトのAndroid配下のassets/jsフォルダに配置してください。（assets/jsフォルダがない場合は作成してください。）

<a href="images/man_4_2.png" target="unity_man"><kbd><img src="images/man_4_2.png" width="480" alt="Androidのjsインポート"></kbd></a>  
ダウンロードしたforUnity/assetsフォルダの中に入っているhtmlファイルをUnityプロジェクトのAndroid配下のassetsフォルダに配置してください。（assetsフォルダがない場合は作成してください。）

<a href="images/man_4_3.png" target="unity_man"><kbd><img src="images/man_4_3.png" width="480" alt="Androidのhtmlインポート"></kbd></a>  
ダウンロードしたforUnity/resフォルダの中に入っているファイルをUnityプロジェクトのAndroid配下のresフォルダに配置してください。（resフォルダがない場合は作成してください。）

<a href="images/man_4_4.png" target="unity_man"><kbd><img src="images/man_4_4.png" width="480" alt="Androidのhtmlインポート"></kbd></a>  

※ x.x.xにはAndroid向けSDKのバージョン番号が含まれます。  
※ ファイルは最新版のみ置いてください。  

## 5. 【iOS】その他のフレームワークをXcodeプロジェクトに追加する
以下のライブラリを Xcode プロジェクトに追加します。  
AdSupport.framework  
AVFoundation.framework  
CoreGraphics.framework  
CoreLocation.framework  
CoreTelephony.framework  
MediaPlayer.framework  
QuartzCore.framework  
StoreKit.framework  
SystemConfiguration.framework  
libz.tbd or libz.dylib  
AudioToolbox.framework  
CFNetwork.framework  
CoreMedia.framework  
Foundation.framework  
UIKit.framework  
WebKit.framework  
libsqlite3.dylib or libsqlite3.tbd  
GLKit.framework  
MessageUI.framework  
libxml2.tbd  
CoreMotion.framework  
Security.framework  
ImageIO.framework  
CoreData.framework  
MapKit.framework  
MobileCoreServices.framework  
PassKit.framework  
libc++.tbd  

## 6. 【iOS】Xcodeプロジェクトに設定を追加する
iOSアプリでは、Xcodeにて以下の設定が必要です。  
Targets > Build Settings > Linking > Other Linker Flagsに「-ObjC」を追加してください。  
<a href="images/man_9.png" target="unity_man"><kbd><img src="images/man_9.png" width="480" alt="iOSのOtherLinkerFlags設定"></kbd></a>  

## 7. 【Android】Google Play Servicesを設定する
本SDKでは提携DSPの追跡型広告を表示するためGoogle Advertising IDを使用します。 Google Advertising IDを利用するにはGoogle Play Servicesの導入が必須となります。  

UnityでGoogle Play Serviceを導入するには[PlayServicesResolver](https://github.com/googlesamples/unity-jar-resolver)等を使用してください。

以下のライブラリをAndroidディレクトリ配下に追加します。

- play-services-ads-base-x.x.x.aar
- play-services-ads-lite-x.x.x.aar
- play-services-ads-identifier-x.x.x.aar
- play-services-base-x.x.x.aar
- play-services-basement-x.x.x.aar
- play-services-location-x.x.x.aar

※ x.x.xはバージョン番号

## 8. 【Android】その他のライブラリを追加する
環境に合わせたバージョンで、以下のAndroidライブラリをAndroidディレクトリ配下に追加します。

- support-annotations-x.x.x.jar
- support-compat-x.x.x.aar
- support-core-ui-x.x.x.aar
- support-core-utils-x.x.x.aar
- support-fragment-x.x.x.aar
- support-media-compat-x.x.x.aar
- support-v4-x.x.x.aar
- cardview-v7-x.x.x.aar
- constraint-layout-x.x.x.aar
- ~~parcent-x.x.x.aar~~

※ x.x.xはバージョン番号  
※ parcentは**nend SDK 4.0.4**からは不要になりました。代わりにconstraint-layoutが必須となります  
※ 格納場所

```
[Android SDKディレクトリ]/extras/android/m2repository/com/android/support/[ライブラリ名]/x.x.x/[ライブラリ名]-x.x.x.aar  
[Android SDKディレクトリ]/extras/m2repository/com/android/support/constraint/constraint-layout/x.x.x/constraint-layout-x.x.x.aar
```

## 9. 【Android】AndroidManifest.xmlを設定する
Androidアプリでは、使用するAdnetworkによってAndroidManifest.xmlに、以下のように設定を追加します。

```
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" android:maxSdkVersion="18" />

<!-- for Vungle -->
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
<uses-permission android:name="android.permission.WAKE_LOCK" />
```
```
<!--applovin-->
<activity
	android:name="com.applovin.adview.AppLovinInterstitialActivity"
	android:configChanges="orientation|screenSize" />
<activity android:name="com.applovin.adview.AppLovinConfirmationActivity"
	android:configChanges="orientation|screenSize" />

<!-- FAN -->
<activity
	android:name="com.facebook.ads.AudienceNetworkActivity"
	android:hardwareAccelerated="true"
	android:configChanges="keyboardHidden|orientation|screenSize"/>

<!-- Tapjoy -->
<activity
	android:name="com.tapjoy.TJAdUnitActivity"
	android:configChanges="orientation|keyboardHidden|screenSize"
	android:hardwareAccelerated="true"
	android:theme="@android:style/Theme.Translucent.NoTitleBar.Fullscreen" />
<activity
	android:name="com.tapjoy.mraid.view.ActionHandler"
	android:configChanges="orientation|keyboardHidden|screenSize" />
<activity
	android:name="com.tapjoy.mraid.view.Browser"
	android:configChanges="orientation|keyboardHidden|screenSize" />
<activity
	android:name="com.tapjoy.TJContentActivity"
	android:configChanges="orientation|keyboardHidden|screenSize"
	android:theme="@android:style/Theme.Translucent.NoTitleBar"
	android:hardwareAccelerated="true" />

<!-- Vungle -->
<activity
	android:name="com.vungle.warren.ui.VungleActivity"
	android:configChanges="keyboardHidden|orientation|screenSize|screenLayout|smallestScreenSize"
	android:launchMode="singleTop"
	android:theme="@android:style/Theme.Translucent.NoTitleBar" />

<!-- android-job for Vungle -->
<service
	android:name="com.evernote.android.job.v21.PlatformJobService"
	android:exported="false"
	android:permission="android.permission.BIND_JOB_SERVICE" />
<service
	android:name="com.evernote.android.job.v14.PlatformAlarmService"
	android:exported="false"
	android:permission="android.permission.BIND_JOB_SERVICE" />
<service
	android:name="com.evernote.android.job.v14.PlatformAlarmServiceExact"
	android:exported="false" />
<receiver
	android:name="com.evernote.android.job.v14.PlatformAlarmReceiver"
	android:exported="false" >
	<intent-filter>
		<!-- Keep the filter for legacy intents -->
		<action android:name="com.evernote.android.job.v14.RUN_JOB" />
		<action android:name="net.vrallev.android.job.v14.RUN_JOB" />
	</intent-filter>
</receiver>
<receiver
	android:name="com.evernote.android.job.JobBootReceiver"
	android:exported="false" >
	<intent-filter>
		<action android:name="android.intent.action.BOOT_COMPLETED" />
		<action android:name="android.intent.action.QUICKBOOT_POWERON" />
		<action android:name="com.htc.intent.action.QUICKBOOT_POWERON" />
		<action android:name="android.intent.action.MY_PACKAGE_REPLACED" />
	</intent-filter>
</receiver>
<service
	android:name="com.evernote.android.job.JobRescheduleService"
	android:exported="false"
	android:permission="android.permission.BIND_JOB_SERVICE" />

<!-- Mintegral -->
<activity
	android:name="com.mobvista.msdk.reward.player.MVRewardVideoActivity"
	android:configChanges="orientation|keyboardHidden|screenSize"
	android:theme="@android:style/Theme.NoTitleBar.Fullscreen" />

<!-- MoPub -->
<activity
	android:name="com.mopub.common.MoPubBrowser"
	android:configChanges="keyboardHidden|orientation|screenSize" />
<activity
	android:name="com.mopub.mobileads.RewardedMraidActivity"
	android:configChanges="keyboardHidden|orientation|screenSize" />
<activity
	android:name="com.mopub.mobileads.MraidVideoPlayerActivity"
	android:configChanges="keyboardHidden|orientation|screenSize" />

```

## 10. 広告表示を実装する

### 実装例
~~~C#
public class SDKTest : MonoBehaviour {
	#if UNITY_IPHONE
	//iOS用のページIDをセット
	private string placementID = "*****";
	#elif UNITY_ANDROID
	//Android用のページIDをセット
	private string placementID = "*****";
	#endif

	~~~ VAMP初期化 ~~~

	// trueを指定すると収益が発生しないテスト広告が配信されるようになります。
	// ストアに申請する際は必ずfalseを設定してください
	VAMPUnitySDK.setTestMode(false);

	// trueを指定するとログを詳細に出力するデバッグモードになります
	VAMPUnitySDK.setDebugMode(false);

	// VAMPを初期化します。必ずLoadより先に実行してください
	VAMPUnitySDK.initialize(placementID);

	~~~ LOAD ~~~

	// 動画広告がまだ準備されていないときはロードを開始します
	if (!VAMPUnitySDK.isReady()) {
		VAMPUnitySDK.load();
	}

	~~~ SHOW ~~~

	// 動画広告が準備できているときは広告を表示します
	if (VAMPUnitySDK.isReady()) {
		VAMPUnitySDK.show();
	}
}
~~~

## 11. FAQ
その他不明点や各アドネットワークの最新の対応OSバージョンは下記からご確認ください。  
https://ad-generation.jp/support/help/faqs/rewardedvideoad#q9
