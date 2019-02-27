# Unity Plugin 実装マニュアル / 動画リワード広告（VAMP）
## はじめに
Unityでの開発に必要な環境がインストールされていることを前提としています。  

### 対応バージョン
|platform|version|
|---|---|
|iOS|9.0+|
|Android|4.4+|

### 動作確認環境
|             |ver.          |
|:-----------:|:------------:|
|Unity        |2018.3.5f1|
|Xcode        |10.1   |

## 1. Unity PluginとVAMPを含めた各社アドネットワークのSDKをダウンロードする
Unity Plugin  
https://github.com/AdGeneration/VAMP-Unity-Plugin/releases/tag/v3.1.0

iOS SDK  
https://github.com/AdGeneration/VAMP-iOS-SDK/releases/tag/3.1.0

Android SDK  
https://github.com/AdGeneration/VAMP-Android-SDK/releases/tag/v3.1.2

## 2. プロジェクトにpackageをインポートする
#### 2.1 Assets > Import Package > Custom Package を選択します。
<a href="images/man_2_1.png" target="unity_man"><kbd><img src="images/man_2_1.png" width="480" alt="packageのインポート画面呼び出し"></kbd></a>  

#### 2.2 VAMP_UnityPluginフォルダの中のvamp_for_unity.unitypackageを選択し、インポートします。
<a href="images/man_2_2.png" target="unity_man"><kbd><img src="images/man_2_2.png" width="354" alt="packageのインポート"></kbd></a>  


#### 2.3 Assets配下に以下の構成でファイルが格納されます。

```
・Plugins
├ VAMPUnitySDK.cs
└・iOS
　└VAMPNI.mm
```
※ 同名のファイルが存在する場合は上書きされます。

※ VAMPMonoBehaviour.csはv2.0.3から不要となりました。

※ pluginsからPluginsにv3.0.6からフォルダ名を変更しました。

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
~~ダウンロードしたforUnity/assetsフォルダの中に入っているhtmlファイルをUnityプロジェクトのAndroid配下のassetsフォルダに配置してください。（assetsフォルダがない場合は作成してください。）~~  
※v3.0.5からは不要です。

<a href="images/man_4_3.png" target="unity_man"><kbd><img src="images/man_4_3.png" width="480" alt="Androidのhtmlインポート"></kbd></a>  
ダウンロードしたforUnity/resフォルダの中に入っているファイルをUnityプロジェクトのAndroid配下のresフォルダに配置してください。（resフォルダがない場合は作成してください。）

<a href="images/man_4_4.png" target="unity_man"><kbd><img src="images/man_4_4.png" width="480" alt="Androidのresインポート"></kbd></a>  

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

※MoPubはXcodeのEmbedded BinariesにMoPubSDKFramework.framewrokを追加する必要があります。

## 7. 【Android】Google Play Servicesを設定する
本SDKでは提携DSPの追跡型広告を表示するためGoogle Advertising IDを使用します。 Google Advertising IDを利用するにはGoogle Play Servicesの導入が必須となります。  

UnityでGoogle Play Serviceを導入するには[PlayServicesResolver](https://github.com/googlesamples/unity-jar-resolver)等を使用してください。

## 8. 【Android】その他のライブラリを追加する
環境に合わせたバージョンで、以下のAndroidライブラリをAndroidディレクトリ配下に追加します。  
こちらも[PlayServicesResolver](https://github.com/googlesamples/unity-jar-resolver)を使用して追加することも可能です。

- support-annotations-x.x.x.jar
- support-compat-x.x.x.aar
- support-core-ui-x.x.x.aar
- support-core-utils-x.x.x.aar
- support-fragment-x.x.x.aar
- support-media-compat-x.x.x.aar
- support-v4-x.x.x.aar
- constraint-layout-x.x.x.aar
- ~~parcent-x.x.x.aar~~
- recyclerview-v7-x.x.x.aar

※ x.x.xはバージョン番号  
※ parcentは**nend SDK 4.0.4**からは不要になりました。代わりにconstraint-layoutが必須となります  
※ 格納場所

```
[Android SDKディレクトリ]/extras/android/m2repository/com/android/support/[ライブラリ名]/x.x.x/[ライブラリ名]-x.x.x.aar  
[Android SDKディレクトリ]/extras/m2repository/com/android/support/constraint/constraint-layout/x.x.x/constraint-layout-x.x.x.aar
```

## 9. 【Android】AndroidManifest.xmlを設定する
Androidアプリでは、使用するAdnetworkによってAndroidManifest.xmlに、以下のように設定を追加します。

### AdGeneration(VAMP)
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" android:maxSdkVersion="18" />
```

### 接続先アドネットワーク

#### AdMob
```xml
<meta-data
	android:name="com.google.android.gms.ads.APPLICATION_ID"
	android:value="[ADMOB_APP_ID]"/>
```
[ADMOB_APP_ID]にAdMobのAppIDを指定してください。  
この\<meta-data\>タグはAdMob 17.0.0から必須です。  
この設定に失敗した場合は以下のメッセージがログに表示され、アプリはクラッシュします。  
"The Google Mobile Ads SDK was initialized incorrectly."

#### AppLovin

```xml
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```

```xml
<activity android:name="com.applovin.adview.AppLovinInterstitialActivity"
	android:configChanges="orientation|screenSize" />
<activity android:name="com.applovin.adview.AppLovinConfirmationActivity"
	android:configChanges="orientation|screenSize" />
```

#### FAN
```xml
<activity
	android:name="com.facebook.ads.AudienceNetworkActivity"
	android:hardwareAccelerated="true"
	android:configChanges="keyboardHidden|orientation|screenSize"/>
```

#### maio

新たに追加するpermissionはありません。

#### nend

```xml
<meta-data
	android:name="NendDebuggable"
	android:value="true" />
```

#### Tapjoy

```xml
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
```

#### UnityAds

特に追加するpermissionはありません。

#### Mintegral

```xml
<!--Required Permission-->
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.REQUEST_INSTALL_PACKAGES"/>
<!-- Required for the Mintegral SDK in China -->
<uses-permission android:name="android.permission.READ_PHONE_STATE"/>

<!--Optional Permission-->
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
```

```xml
<activity
	android:name="com.mintegral.msdk.activity.MTGCommonActivity"
	android:configChanges="keyboard|orientation"
	android:screenOrientation="portrait"
	android:exported="true"
	android:theme="@android:style/Theme.Translucent.NoTitleBar"
	>
</activity>
<receiver android:name="com.mintegral.msdk.click.AppReceiver" >
	<intent-filter>
		<action android:name="android.intent.action.PACKAGE_ADDED" />
		<data android:scheme="package" />
	</intent-filter>
</receiver>
<activity
	android:name="com.mintegral.msdk.reward.player.MTGRewardVideoActivity"
	android:configChanges="orientation|keyboardHidden|screenSize"
	android:theme="@android:style/Theme.NoTitleBar.Fullscreen" />
<service android:name="com.mintegral.msdk.shell.MTGService" >
	<intent-filter>
		<action android:name="com.mintegral.msdk.download.action" />
	</intent-filter>
</service>
<provider
	android:name="com.mintegral.msdk.base.utils.MTGFileProvider"
	android:authorities="${applicationId}.mtgFileProvider"
	android:exported="false"
	android:grantUriPermissions="true">
	<meta-data
		android:name="android.support.FILE_PROVIDER_PATHS"
		android:resource="@xml/mtg_provider_paths"/>
</provider>
```

mtg_provider_paths.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<paths xmlns:android="http://schemas.android.com/apk/res/android">
	<external-path name="external_files" path="."/>
</paths>
```

#### MoPub
```xml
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
*revised on 2018-11-07 v3.0.6*

#### Vungle
```xml
<!--Required Permissions-->
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" android:maxSdkVersion="18" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<!--Optional Permissions-->
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
```

```xml
 <activity
	android:name="com.vungle.warren.ui.VungleActivity"
	android:configChanges="keyboardHidden|orientation|screenSize|screenLayout|smallestScreenSize"
	android:launchMode="singleTop"
	android:theme="@android:style/Theme.NoTitleBar.Fullscreen" />
<activity
	android:name="com.vungle.warren.ui.VungleFlexViewActivity"
	android:configChanges="keyboardHidden|orientation|screenSize|screenLayout|smallestScreenSize"
	android:hardwareAccelerated="true"
	android:launchMode="singleTop"
	android:theme="@android:style/Theme.Translucent.NoTitleBar" />
```

## 10. 広告表示を実装する

### 実装例
~~~cs
public class SDKTest : MonoBehaviour, VAMPUnitySDK.IVAMPListener, VAMPUnitySDK.IVAMPAdvancedListener 
{
#if UNITY_IOS
	//iOS用のページIDをセット
	private const string placementID = "*****";
#elif UNITY_ANDROID
	//Android用のページIDをセット
	private const string placementID = "*****";
#endif

	void Start()
	{
		// ~~~ VAMP初期化 ~~~
		// trueを指定すると収益が発生しないテスト広告が配信されるようになります。
		// ストアに申請する際は必ずfalseを設定してください
		VAMPUnitySDK.setTestMode(false);

		// trueを指定するとログを詳細に出力するデバッグモードになります
		VAMPUnitySDK.setDebugMode(false);

		// VAMPを初期化します。必ずLoadより先に実行してください
		VAMPUnitySDK.initialize(placementID);

		// リスナーを設定します
		VAMPUnitySDK.setVAMPListener(this);
		VAMPUnitySDK.setAdvancedListener(this);

		// 動画広告がまだ準備されていないときはロードを開始します
		VAMPUnitySDK.load();
	}

	// IVAMPListener
	public void VAMPDidReceive(string placementId, string adnwName)
	{
		// 広告表示の準備完了
		Debug.LogFormat("[VAMPUnitySDK] VAMPDidReceive: {0} {1}", placementId, adnwName);
		// 広告表示
		VAMPUnitySDK.show();
	}

	public void VAMPDidFailToLoad(VAMPUnitySDK.VAMPError error, string placementId)
	{
		// 広告準備に失敗
		Debug.LogFormat("[VAMPUnitySDK] VAMPDidFailToLoad: {0} {1}", error, placementId);
	}

	public void VAMPDidFailToShow(VAMPUnitySDK.VAMPError error, string placementId)
	{
		// 動画の表示に失敗
		Debug.LogFormat("[VAMPUnitySDK] VAMPDidFailToShow: {0} {1}", error, placementId);
	}

	public void VAMPDidComplete(string placementId, string adnwName)
	{
		// 動画再生正常終了（インセンティブ付与可能）
		Debug.LogFormat("[VAMPUnitySDK] VAMPDidComplete: {0} {1}", placementId, adnwName);
	}

	public void VAMPDidClose(string placementId, string adnwName)
	{
		// 動画プレーヤーやエンドカードが表示終了
		// ＜注意：ユーザキャンセルなども含むので、インセンティブ付与はonCompleteで判定すること＞
		Debug.LogFormat("[VAMPUnitySDK] VAMPDidClose: {0} {1}", placementId, adnwName);
	}

	public void VAMPDidExpired(string placementId)
	{
		// 有効期限オーバー
		// ＜注意：onReceiveを受けてからの有効期限が切れました。showするには再度loadを行う必要が有ります＞
		Debug.LogFormat("[VAMPUnitySDK] VAMPDidExpired: {0}", placementId);
	}

	// IVAMPAdvancedListener
	public void VAMPLoadStart(string placementId, string adnwName)
	{
		// 優先順位順にアドネットワークごとの広告取得を開始
		Debug.LogFormat("[VAMPUnitySDK] VAMPLoadStart: {0} {1}", placementId, adnwName);
	}

	public void VAMPLoadResult(string placementId, bool success, string adnwName, string message)
	{
		// アドネットワークごとの広告取得結果
		Debug.LogFormat("[VAMPUnitySDK] VAMPLoadResult: {0} {1} {2} {3}", placementId, success, adnwName, message);
	}

}
~~~

## 11. 既知の不具合
- MintegralではtargetAPILevelを28にするとAndroid 9においてクラッシュする不具合が確認されております。Mintegralを使用する場合にはtargetAPILevelを27以下でビルドすることを推奨します。

- VungleではtargetAPILevelを27以上にするとAndroid 8においてクラッシュする不具合が確認されております。Vungleを使用する場合にはtargetAPILevelを26以下でビルドすることを推奨します。

- FANでは広告再生中に画面の向きを変更して、広告を閉じた後に画面の向きが元に戻らない不具合が確認されております。以下のような処理を追加することで回避することが可能です。

```C#
// 予めアプリの設定値を取得しておく
private static bool autorotateToPortrait;
private static bool autorotateToPortraitUpsideDown;
private static bool autorotateToLandscapeLeft;
private static bool autorotateToLandscapeRight;

// アプリのorientation
private static ScreenOrientation applicationOrientation;
...

public void VAMPDidClose(string placementId, string adnwName)
{
	// 動画プレーヤーやエンドカードが表示終了
	// ＜注意：ユーザキャンセルなども含むので、インセンティブ付与はonCompleteで判定すること＞
	Debug.LogFormat("[VAMPUnitySDK] VAMPDidClose: {0} {1}", placementId, adnwName);
	StartCoroutine(FixScreenOrientation());
}

public IEnumerator FixScreenOrientation()
{
	Screen.orientation = applicationOrientation;

	// orientationの設定が反映されるまで待機
	yield return new WaitWhile(Screen.orientation != applicationOrientation);

	Screen.orientation = ScreenOrientation.AutoRotation; 
	Screen.autorotateToPortrait = autorotateToPortrait; 
	Screen.autorotateToPortraitUpsideDown = autorotateToPortraitUpsideDown; 
	Screen.autorotateToLandscapeLeft = autorotateToLandscapeLeft; 
	Screen.autorotateToLandscapeRight = autorotateToLandscapeRight; 
}
```

## 12. FAQ
その他不明点や各アドネットワークの最新の対応OSバージョンは下記からご確認ください。  
https://ad-generation.jp/support/help/faqs/rewardedvideoad
