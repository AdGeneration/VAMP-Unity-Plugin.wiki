# Unity Plugin 実装マニュアル / 動画リワード広告（VAMP）
## はじめに
Unityでの開発に必要な環境がインストールされていることを前提としています。

### 対応バージョン
|platform|version|
|---|---|
|Unity|5.6+|
|iOS|7.1+|
|Android|4.1+|

## 1. Unity PluginとVAMPを含めた各社アドネットワークのSDKをダウンロードする
Unity Plugin  
https://github.com/AdGeneration/VAMP-Unity-Plugin/releases

※VAMP最新SDKでの動作を保証しておりません。下記のリンクのバージョンをご使用ください。
Android SDK v1.2.0
https://github.com/AdGeneration/VAMP-Android-SDK/releases/tag/1.2.0

iOS SDK v1.2.1
https://github.com/AdGeneration/VAMP-iOS-SDK/releases/tag/1.2.1    

## 2. プロジェクトにpackageをインポートする
#### 2.1 Assets > Import Package > Custom Package を選択します。
<a href="images/man_2_1.png" target="unity_man"><kbd><img src="images/man_2_1.png" width="480" alt="packageのインポート画面呼び出し"></kbd></a>  

#### 2.2 VAMP_UnityPluginフォルダの中のvamp_for_unity.unitypackageを選択し、インポートします。
<a href="images/man_2_2.png" target="unity_man"><kbd><img src="images/man_2_2.png" width="480" alt="packageのインポート"></kbd></a>  

※ Androidのみ  
AndroidManifest.xmlが既にプロジェクト内に存在している場合、packageに含まれているAndroidManifest.xmlはインポートせず、以下のページの「AndroidManifest.xmlの設定」を参考にActivityとpermissionの設定を追加してください。  
https://github.com/AdGeneration/VAMP-Android-SDK/wiki/VAMP-Android-SDK-Manual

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

## 4. Android用SDKをプロジェクトに追加する
ダウンロードしたVAMP_Android_vx.x.xフォルダの中に入っているVAMP-vx.x.x.jar、ADGPlayer-x.x.x.jarを、UnityプロジェクトのAndroid配下のlibsフォルダに配置してください。（libsフォルダがない場合は作成してください。）  
その他、利用されるアドネットワークのSDKも同様に配置してください。  
<a href="images/man_4.png" target="unity_man"><kbd><img src="images/man_4.png" width="480" alt="AndroidのSDKインポート"></kbd></a>  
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
AdSupport  
AVFoundation  
CoreGraphics  
CoreLocation  
CoreTelephony  
MediaPlayer  
QuartzCore  
StoreKit  
SystemConfiguration  
libz.tbd or libz.dylib  

## 10. iOS用xcode設定
iOSアプリでは、Xcodeにて以下の設定が必要です。  
Targets > Build Settings > Linking > Other Linker Flagsに「-ObjC」を追加してください。  
<a href="images/man_9.png" target="unity_man"><kbd><img src="images/man_9.png" width="480" alt="iOSのOtherLinkerFlags設定"></kbd></a>  
