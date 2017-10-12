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
https://github.com/AdGeneration/VAMP-Unity-Plugin/releases

iOS SDK  
https://github.com/AdGeneration/VAMP-iOS-SDK/releases

Android SDK  
https://github.com/AdGeneration/VAMP-Android-SDK/releases/tag/v1.2.5  
※Unity対応の最新バージョンはv1.2.5です。

## 2. プロジェクトにpackageをインポートする
#### 2.1 Assets > Import Package > Custom Package を選択します。
<a href="images/man_2_1.png" target="unity_man"><kbd><img src="images/man_2_1.png" width="480" alt="packageのインポート画面呼び出し"></kbd></a>  

#### 2.2 VAMP_UnityPluginフォルダの中のvamp_for_unity.unitypackageを選択し、インポートします。
<a href="images/man_2_2.png" target="unity_man"><kbd><img src="images/man_2_2.png" width="480" alt="packageのインポート"></kbd></a>  


#### 2.3 Assets配下に以下の構成でファイルが格納されます。

```
・plugins
├ VAMPUnitySDK.cs
├ VAMPMonoBehaviour.cs
├・Android
│└AndroidManifest.xml
└・iOS
　└VAMPNI.mm
```
※ 同名のファイルが存在する場合は上書きされます。

## 3. iOS用SDKをプロジェクトに追加する
ダウンロードしたiOS_vx.x.xフォルダの中に入っているVAMP.framework、ADGPlayer.frameworkを、UnityプロジェクトのiOS配下のsdkフォルダに配置してください。（sdkフォルダがない場合は作成してください。）  
その他、利用されるアドネットワークのSDKも同様に配置してください。 
<a href="images/man_3.png" target="unity_man"><kbd><img src="images/man_3.png" width="480" alt="iOSのSDKインポート"></kbd></a>  
※ ファイルは最新版のみ置いてください。  

## 4. Android用SDK、jsをプロジェクトに追加する
ダウンロードしたforUnity/SDK_forUnityフォルダの中に入っているVAMP-vx.x.x.jar、ADGPlayer-x.x.x.aar、その他アドネットワークSDKをUnityプロジェクトのAndroid配下のlibsフォルダに配置してください。（libsフォルダがない場合は作成してください。）  
<a href="images/man_4.png" target="unity_man"><kbd><img src="images/man_4.png" width="480" alt="AndroidのSDKインポート"></kbd></a>  
ダウンロードしたforUnity/jsフォルダの中に入っているjsファイルをUnityプロジェクトのAndroid配下のassets/jsフォルダに配置してください。（assets/jsフォルダがない場合は作成してください。）  
<a href="images/man_4.png" target="unity_man"><kbd><img src="images/man_4_2.png" width="480" alt="Androidのjsインポート"></kbd></a>  
※ x.x.xにはAndroid向けSDKのバージョン番号が含まれます。  
※ ファイルは最新版のみ置いてください。  

## 5. Google Play Servicesを設定する
本SDKでは提携DSPの追跡型広告を表示するためGoogle Advertising IDを使用します。 Google Advertising IDを利用するにはGoogle Play Servicesの導入が必須となります。  
  
UnityでGoogle Play Serviceを導入するには[PlayServicesResolver](https://github.com/googlesamples/unity-jar-resolver)等を使用してください。  


## 6. 広告表示を実装する

### 実装例
~~~java
public class SDKTest : MonoBehaviour {
	#if UNITY_IPHONE
	//iOS用のページIDをセット
	private string placementID = "*****";
	#elif UNITY_ANDROID
	//Android用のページIDをセット
	private string placementID = "*****";
	#endif

	// VAMP初期化
	VAMPUnitySDK.setTestMode (true);
	VAMPUnitySDK.setDebugMode (true);
	VAMPUnitySDK.initVAMP(GameObject.Find("SDKTest"), placementID);

	// LOAD
	if (!VAMPUnitySDK.isReady()) {
		VAMPUnitySDK.load ();
	}

	// SHOW
	if (VAMPUnitySDK.isReady ()) {
		VAMPUnitySDK.show ();
	}
}
~~~

### 広告の表示と終了
VAMPUnitySDKクラスの準備を行います。（リスナーセットなど）
~~~java
VAMPUnitySDK.initVAMP(GameObject obj, string _placementID);
~~~
***
再生する動画を準備します。  
~~~java
VAMPUnitySDK.load();
~~~
***
広告を表示します。※動画が再生されます。  
~~~java
VAMPUnitySDK.show();
~~~
***

### メッセージの受け取り
動画表示の準備完了
~~~java
void VAMPDidReceive(string msg){
    //動画表示の準備完了時の処理を記述する
}
~~~
***
動画準備or表示失敗
~~~java
void VAMPDidFail(string msg){
    //動画準備or表示失敗時の処理を記述する
}
~~~
***
動画再生正常終了（インセンティブ付与可能）
~~~java
void VAMPDidComplete(string msg){
    //動画再生正常終了（インセンティブ付与可能）時の処理を記述する
}
~~~
***
動画プレーヤーやエンドカードが表示終了  
＜注意：ユーザキャンセルなども含むので、インセンティブ付与はonCompleteで判定すること＞  
~~~java
void VAMPDidClose(string msg){
    //動画プレーヤーやエンドカードが表示終了時の処理を記述する
}
~~~
***



## 7. テストモード

テストモードをONにすることで、テスト広告による表示確認が可能です。  
RTB案件は配信されません。  
（アプリをリリースするときは必ず本コードは削除してください）  
※連携可能なアドネットワークに限ります
~~~java
VAMPUnitySDK.setTestMode (true);
~~~

## 8. デバッグモード
デバッグモードをONにすることで、デバッグレベルのログを確認することが可能になります。  
同時に、連携可能なアドネットワーク各社のSDKデバッグモードも連携してONにすることができます。  
~~~java
VAMPUnitySDK.setDebugMode (true);
~~~

## 9. iOS用xcodeライブラリ設定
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

## 10. iOS用xcode設定
iOSアプリでは、Xcodeにて以下の設定が必要です。  
Targets > Build Settings > Linking > Other Linker Flagsに「-ObjC」を追加してください。  
<a href="images/man_9.png" target="unity_man"><kbd><img src="images/man_9.png" width="480" alt="iOSのOtherLinkerFlags設定"></kbd></a>  

## 11. Android用AndroidManifest.xml設定
Androidアプリでは、使用するAdnetworkによってAndroidManifest.xmlに、以下のように設定を追加します。

```
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" android:maxSdkVersion="18" />
```
```
<!--applovin-->
<activity android:name="com.applovin.adview.AppLovinInterstitialActivity"
	android:configChanges="orientation|screenSize" />
<activity android:name="com.applovin.adview.AppLovinConfirmationActivity" />

<!-- FAN -->
<activity android:name="com.facebook.ads.AudienceNetworkActivity"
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
<activity android:name="com.vungle.publisher.VideoFullScreenAdActivity"
	android:configChanges="keyboardHidden|orientation|screenSize|screenLayout|smallestScreenSize"
	android:theme="@android:style/Theme.NoTitleBar.Fullscreen"/>
<activity android:name="com.vungle.publisher.MraidFullScreenAdActivity"
	android:configChanges="keyboardHidden|orientation|screenSize|screenLayout|smallestScreenSize"
	android:theme="@android:style/Theme.Translucent.NoTitleBar.Fullscreen"/>
```

## 12. Androidライブラリ追加
環境に合わせたバージョンで、以下のAndroidライブラリをAndroidディレクトリ配下に追加します。  
cardview-v7-x.x.x.aar  
parcent-x.x.x.aar  
※ x.x.xはバージョン番号  
※ 格納場所　　
```
[Android SDKディレクトリ]/extras/android/m2repository/com/android/support/cardview-v7/XX.X.X/cardview-v7-XX.X.X.aar  
[Android SDKディレクトリ]/extras/android/m2repository/com/android/support/parcent/XX.X.X/parcent-XX.X.X.aar
```