# Unity Plugin 実装マニュアル / 動画リワード広告（VAMP）
## はじめに
Unityでの開発に必要な環境がインストールされていることを前提としています。

### 対応バージョン
|platform|version|
|---|---|
|Unity|5.6+|
|iOS|8.0+|
|Android|4.1+|

## 1. Unity PluginとVAMPを含めた各社アドネットワークのSDKをダウンロードする
Unity Plugin  
https://github.com/AdGeneration/VAMP-Unity-Plugin/releases/tag/v2.0.4

iOS SDK  
https://github.com/AdGeneration/VAMP-iOS-SDK/releases/tag/2.0.4

Android SDK  
https://github.com/AdGeneration/VAMP-Android-SDK/releases/tag/v2.0.4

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
ダウンロードしたiOS_vx.x.xフォルダの中に入っているVAMP.embeddedframeworkを、UnityプロジェクトのiOS配下のsdkフォルダに配置してください。（sdkフォルダがない場合は作成してください。）  
その他、利用されるアドネットワークのSDKも同様に配置してください。 

<a href="images/man_3.png" target="unity_man"><kbd><img src="images/man_3.png" width="480" alt="iOSのSDKインポート"></kbd></a>  
※ ファイルは最新版のみ置いてください。  

## 4. Android用SDK、jsをプロジェクトに追加する
ダウンロードしたforUnity/SDK_forUnityフォルダの中に入っているVAMP-vx.x.x.aar、その他アドネットワークSDKをUnityプロジェクトのAndroid配下のlibsフォルダに配置してください。（libsフォルダがない場合は作成してください。）  
<a href="images/man_4.png" target="unity_man"><kbd><img src="images/man_4.png" width="480" alt="AndroidのSDKインポート"></kbd></a>  
ダウンロードしたforUnity/jsフォルダの中に入っているjsファイルをUnityプロジェクトのAndroid配下のassets/jsフォルダに配置してください。（assets/jsフォルダがない場合は作成してください。）
  
<a href="images/man_4.png" target="unity_man"><kbd><img src="images/man_4_2.png" width="480" alt="Androidのjsインポート"></kbd></a>  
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

## 8. 【Android】その他のライブラリを追加する
環境に合わせたバージョンで、以下のAndroidライブラリをAndroidディレクトリ配下に追加します。

- cardview-v7-x.x.x.aar
- constraint-layout-x.x.x.aar
- ~~parcent-x.x.x.aar~~

※ x.x.xはバージョン番号  
※ parcentは**nend SDK 4.0.4**からは不要になりました。代わりにconstraint-layoutが必須となります  
※ 格納場所

```
[Android SDKディレクトリ]/extras/android/m2repository/com/android/support/cardview-v7/x.x.x/cardview-v7-x.x.x.aar  
[Android SDKディレクトリ]/extras/m2repository/com/android/support/constraint/constraint-layout/x.x.x/constraint-layout-x.x.x.aar
```

## 9. 【Android】AndroidManifest.xmlを設定する
Androidアプリでは、使用するAdnetworkによってAndroidManifest.xmlに、以下のように設定を追加します。

```
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" android:maxSdkVersion="18" />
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

<!--maio-->
<activity
	android:name="jp.maio.sdk.android.AdFullscreenActivity"
	android:configChanges="orientation|screenLayout|screenSize|smallestScreenSize"
	android:hardwareAccelerated="true"
	android:label="maiosdk"
	android:theme="@android:style/Theme.NoTitleBar.Fullscreen">
	<intent-filter>
		<data android:scheme="jp.maio.sdk.android" />
		<action android:name="android.intent.action.VIEW" />
		<category android:name="android.intent.category.DEFAULT" />
		<category android:name="android.intent.category.BROWSABLE" />
	</intent-filter>
</activity>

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
	android:name="com.vungle.publisher.VideoFullScreenAdActivity"
	android:configChanges="keyboardHidden|orientation|screenSize|screenLayout|smallestScreenSize"
	android:theme="@android:style/Theme.NoTitleBar.Fullscreen"/>
<activity
	android:name="com.vungle.publisher.MraidFullScreenAdActivity"
	android:configChanges="keyboardHidden|orientation|screenSize|screenLayout|smallestScreenSize"
	android:theme="@android:style/Theme.Translucent.NoTitleBar.Fullscreen"/>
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
	VAMPUnitySDK.initVAMP(gameObject, placementID);
	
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

### 広告の表示と終了
VAMPUnitySDKクラスの準備を行います。（リスナーセットなど）

~~~C#
VAMPUnitySDK.initVAMP(GameObject obj, string placementID);
~~~
***

再生する動画を準備します。
  
~~~C#
VAMPUnitySDK.load();
~~~
***

広告を表示します。※動画が再生されます。  

~~~C#
VAMPUnitySDK.show();
~~~
***

### メッセージの受け取り
VAMPからのメッセージを受け取る場合は以下のメソッドを実装してください。
***

ロードが完了し、広告表示できる状態になった時に通知されます。

~~~C#
void VAMPDidReceive(string msg) {
	// 動画表示の準備完了時の処理を記述する
}
~~~
***

広告のロード時や表示時にエラーが発生した時に通知されます。

~~~C#
void VAMPDidFail(string msg) {
	// 動画準備or表示失敗時の処理を記述する
}
~~~
***

インセンティブ付与可能になったタイミングで通知されます。

~~~C#
void VAMPDidComplete(string msg) {
	// 動画再生正常終了（インセンティブ付与可能）時の処理を記述する
}
~~~
***

広告が閉じられた時に通知されます。
ユーザキャンセルなども含まれるのため、インセンティブ付与はVAMPDidCompleteで判定してください。

~~~C#
void VAMPDidClose(string msg) {
	// 表示終了時の処理を記述する
}
~~~
***

広告準備完了から55分経つと取得した広告の表示はできてもRTBの収益は発生しません。
この通知を受け取ったら、もう一度Loadからやり直す必要があります。

~~~C#
void VAMPDidExpired(string msg) {
	// 有効期限切れ時の処理を記述する
}
~~~
***

## 11. テストモード

テストモードをONにすることで、テスト広告による表示確認が可能です。  
RTB案件は配信されません。  
（アプリをリリースするときは必ず本コードは削除してください）  
※連携可能なアドネットワークに限ります

~~~C#
VAMPUnitySDK.setTestMode(true);
~~~

## 12. デバッグモード
デバッグモードをONにすることで、デバッグレベルのログを確認することが可能になります。  
同時に、連携可能なアドネットワーク各社のSDKデバッグモードも連携してONにすることができます。  

~~~C#
VAMPUnitySDK.setDebugMode(true);
~~~

## 13. ユーザ属性ターゲティング
アドネットワークSDKのユーザ属性ターゲティング機能と連携することが可能です。

~~~C#
var targeting = new VAMPUnitySDK.Targeting();

// 性別をセットします (UNKNOWN/MALE/FEMALE)
targeting.Gender = VAMPUnitySDK.Gender.FEMALE;

// 誕生日をセットします (年(西暦), 月, 日)
targeting.Birthday = new VAMPUnitySDK.Birthday(1980, 2, 20);

VAMPUnitySDK.setTargeting(targeting);
~~~
対応アドネットワーク: AdMob, nend(v4.0.3以降)