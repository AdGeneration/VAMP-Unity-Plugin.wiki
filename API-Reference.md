Version： v3.0.3

対応OS： Android4.3以降、iOS8.0以降

# API Reference
- VAMPUnitySDK Class
    - Methods
        - [VAMPUnitySDK.initVAMP](#vampunitysdkinitvamp)
        - [VAMPUnitySDK.setTestMode](#vampunitysdksettestmode)
        - [VAMPUnitySDK.isTestMode](#vampunitysdkistestmode)
        - [VAMPUnitySDK.setDebugMode](#vampunitysdksetdebugmode)
        - [VAMPUnitySDK.isDebugMode](#vampunitysdkisdebugmode)
        - [VAMPUnitySDK.isEUAccess](#vampunitysdkiseuaccess)
        - [VAMPUnitySDK.SDKVersion](#vampunitysdksdkversion)
        - [VAMPUnitySDK.SupportedOSVersion](#vampunitysdksupportedosversion)
        - [VAMPUnitySDK.isSupportedOSVersion](#vampunitysdkissupportedosversion)
        - [VAMPUnitySDK.initializeAdnwSDK](#vampunitysdkinitializeadnwsdk)
        - [VAMPUnitySDK.setMediationTimeout](#vampunitysdksetmediationtimeout)
        - [VAMPUnitySDK.setTargeting](#vampunitysdksettargeting)
        - [VAMPUnitySDK.getCountryCode](#vampunitysdkgetcountrycode)
        - [VAMPUnitySDK.load](#vampunitysdkload)
        - [VAMPUnitySDK.preload](#vampunitysdkpreload)
        - [VAMPUnitySDK.isReady](#vampunitysdkisready)
        - [VAMPUnitySDK.show](#vampunitysdkshow)
        - [VAMPUnitySDK.clearLoaded (deprecated)](#vampunitysdkclearloadeddeprecated)
- Callback Methods
    - [VAMPDidReceive](#vampdidreceive)
    - [VAMPDidFailToLoad](#vampdidfailtoload)
    - [VAMPDidFailToShow](#vampdidfailtoshow)
    - [VAMPDidFail(deprecated)](#vampdidfaildeprecated)
    - [VAMPDidComplete](#vampdidcomplete)
    - [VAMPDidClose](#vampdidclose)
    - [VAMPDidExpired](#vampdidexpired)
    - [VAMPLoadStart](#vamploadstart)
    - [VAMPLoadResult](#vamploadresult)
    - [VAMPCountryCode](#vampcountrycode)

## VAMPUnitySDK class

### VAMPUnitySDK Methods
#### VAMPUnitySDK.initVAMP
~~~C#
public static void initVAMP(GameObject obj, string placementID)
~~~
VAMPUnitySDKクラスの初期化を行います。（リスナーのセットなど）
***

### VAMPUnitySDK.setTestMode
~~~C#
public static void setTestMode(bool testMode)
~~~
trueを指定すると収益が発生しないテスト広告が配信されます。    
ストアに申請する場合は**コメントアウト**か**false**に設定してください。    
各アドネットワークのテストモードと連動します。  
対象（Android）: AdMob、AppLovin、maio、nend（manifestに記載が必要）、UnityAds、Mintegral  
対象（iOS）: AdMob、AppLovin、FAN、maio、nend、UnityAds、Mintegral  
デフォルト（設定していない場合）はfalse。RTB案件は配信されません。
***

#### VAMPUnitySDK.isTestMode
~~~C#
public static bool isTestMode()
~~~
テストモードに設定されているか確認できます。
***

### VAMPUnitySDK.setDebugMode
~~~C#
public static void setDebugMode(bool debugMode)
~~~
ログを詳細に出力するデバッグモードを設定します。  
各アドネットワークのデバッグモードと連動します。  
対象（Android）: RTB、AppLovin、nend（manifestに追記が必要）、Tapjoy、UnityAds、Mintegral  
対象（iOS）: RTB、AppLovin、FAN、nend、UnityAds、Vungle、Tapjoy
デフォルト（設定していない場合）はfalseです。
***

#### VAMPUnitySDK.isDebugMode
~~~C#
public static bool isDebugMode()
~~~
デバッグモードが設定されているか確認できます。
***

#### VAMPUnitySDK.isEUAccess
~~~C#
public static void isEUAccess(GameObject obj)
~~~
EU圏アクセス判定をします（trueならEU圏からのアクセス）。    
IPを元に以下の国からのアクセスかを判定します。    
ベルギーBE, ブルガリアBG, チェコCZ, デンマークDK,ドイツDE, エストニアEE, アイルランドIE, ギリシャGR, スペインES, フランスFR, クロアチアHR, イタリアIT, キプロスCY, ラトビアLV, リトアニアLT, ルクセンブルクLU, ハンガリーHU, マルタMT, オランダNL, オーストリアAT, ポーランドPL, ポルトガルPT, ルーマニアRO, スロベニアSI, スロバキアSK, フィンランドFI, スウェーデンSE, イギリスGB、アイスランドIS、リヒテンシュタインLI、ノルウエーNO、ギアナGF、ポリネシアPF、フランス領南方・南極地域TF、サン・マルタン（フランス領）MF、シント・マールテン（オランダ領）SX、イギリス領ヴァージン諸島VG、イギリス領インド洋地域IO  
※IPから国が判別できなかった場合もtrueに判定されます。
***

#### VAMPUnitySDK.SDKVersion
~~~C#
public static string SDKVersion()
~~~
VAMPSDKのSDKバージョンを返します。この返却される値は、Androidの場合はVAMP.aarのバージョン、iOSの場合はVAMP.frameworkのバージョンになります。
***

#### VAMPUnitySDK.SupportedOSVersion
~~~C#
public static float SupportedOSVersion()
~~~
VAMP SDKがサポートするOSの最低バージョンを返します。Androidの場合はAPIレベルの返却になります。
***

#### VAMPUnitySDK.isSupportedOSVersion
~~~C#
public static bool isSupportedOSVersion()
~~~
VAMP SDKがサポートするOSバージョンか確認できます。
***

#### VAMPUnitySDK.initializeAdnwSDK
~~~C#
public static void initializeAdnwSDK(string placementID)
~~~
~~~C#
public static void initializeAdnwSDK(string placementID, string state, int duration)
~~~
アプリ起動時にアドネットワークのSDKを初期化します。  
duration: アドネットワークSDKを呼び出す間隔（秒単位で指定）。最小4秒、最大60秒。デフォルトは10秒。  
対象:AppLovin、maio、nend、UnityAds、Vungle、Tapjoy
1アプリに複数枠ある場合、広告枠の数ぶんinitializeAdnwSDKを実行する必要はありません。  
1アプリにつき1回だけ実行してください。

#### VAMPUnitySDK.VAMPInitializeState
|コード|内容|
|---|---|
|AUTO|接続環境によって、WEIGHTとALL設定を自動的に切り替える<br>（Wi-Fi:ALL、キャリア回線:WEIGHT）|
|WEIGHT|配信比率が高いものをひとつ初期化する|
|ALL|全アドネットワークを初期化する|
|WIFIONLY|Wi-Fi接続時のみ全アドネットワークを初期化する|
※デフォルトはAUTO。
***

#### VAMPUnitySDK.setMediationTimeout
~~~C#
public static void setMediationTimeout(int timeout)
~~~
アドネットワーク側の広告取得を待つタイムアウト時間を秒単位で設定します。  
デフォルト15秒（5秒〜60秒の範囲で設定可能）。
***

#### VAMPUnitySDK.setTargeting
~~~C#
public static void setTargeting(Targeting targeting)
~~~
アドネットワークSDKのユーザー属性ターゲティングを設定します。    
対応アドネットワーク：AdMob（Androidのみ）、nend（v4.0.3以降）、Mintegral

~~~C#
var targeting = new VAMPUnitySDK.Targeting

// 性別をセットします (UNKNOWN/MALE/FEMALE)
targeting.Gender = VAMPUnitySDK.Gender.FEMALE

// 誕生日をセットします (年(西暦), 月, 日)
targeting.Birthday = new VAMPUnitySDK.Birthday(1980, 2, 20);

VAMPUnitySDK.setTargeting(targeting);
~~~
***

#### VAMPUnitySDK.getCountryCode
~~~C#
public static void getCountryCode(GameObject obj)
~~~
２文字の国コード（JP、USなど[ISO3166-1](https://ja.wikipedia.org/wiki/ISO_3166-1)）を取得します。  
IPから国を判別できなかった、リクエストがタイムアウトしたなど、正常に値が返せないケースは"99"を返却します。  
[UnityPluginで国判定するサンプル](https://gist.github.com/mukae-ss/9131fa350e09db77dbab247500c94750)
***

#### VAMPUnitySDK.load
~~~C#
public static void load()
~~~
広告の取得を開始します。  
※各アドネットワークに在庫の確認、動画ファイルやエンドカード素材のダウンロードなど  
※load実行中にも関わらず、重複実行しても無視されます。
***

#### VAMPUnitySDK.preload
~~~C#
public static void preload()
~~~
事前に広告を取得します。  
広告を取得するのに時間がかかるため（動画ファイル、プレイアブルのダウンロード）、  
事前に在庫を確保しておき、ユーザーに待ち時間無く広告を表示するための機能です。  
※loadとの違いとして、preloadを実行した結果（VAMPDidReceive、VAMPDidFailToLoadなど）はリスナーで受け取ることはできません。
***

#### VAMPUnitySDK.isReady
~~~C#
public static bool isReady()
~~~
広告表示する準備が完了しているか確認します。  
showで広告を表示する直前に、loadが完了（VAMPDidReceive通知）している状態を確認します。
***

#### VAMPUnitySDK.show
~~~C#
public static bool show()
~~~
広告を表示します。※動画が再生されます。
***

### VAMPUnitySDK.clearLoaded(deprecated)
~~~C#
public static void clearLoaded()
~~~
準備済みの広告をクリアし、再度loadを実行することが可能になります。  
~~clearLoadedを実行した後、再度loadをしなければshowはできません。~~  
※~~onFail()、onClose()、onExpired()を受け取ると、loadが可能になります。~~  
※ v3.0以降では、クリアせずに再load可能になったので廃止（deprecated）。
***

## VAMP Message
VAMPからのメッセージを受け取る場合は以下のメソッドを実装してください。

#### VAMPDidReceive
~~~C#
void VAMPDidReceive(string msg)
~~~
広告のロードが完了し、表示できる状態になった時に通知されます。
***

#### VAMPDidFailToLoad
~~~C#
void VAMPDidFailToLoad(string msg)
~~~
広告のロード時にエラーが発生した時に通知されます。
***

#### VAMPDidFailToShow
~~~C#
void VAMPDidFailToShow(string msg)
~~~
広告の表示時にエラーが発生した時に通知されます。
***

#### VAMPDidFail(deprecated)
~~~C#
void VAMPDidFail(string msg)
~~~
広告のロード時や表示時にエラーが発生した時に通知されます。  
v3.0からVAMPDidFailはdeprecatedです。代わりにVAMPDidFailToLoadおよびVAMPDidFailToShowを使用してください。
***

#### VAMPDidComplete
~~~C#
void VAMPDidComplete(string msg)
~~~
インセンティブ付与可能になったタイミングで通知されます。
***

#### VAMPDidClose
~~~C#
void VAMPDidClose(string msg)
~~~
広告が閉じられた時に通知されます。  
ユーザキャンセルなども含まれるのため、インセンティブ付与はVAMPDidCompleteで判定してください。
***

#### VAMPDidExpired
~~~C#
void VAMPDidExpired(string msg)
~~~
広告準備完了から55分経つと取得した広告の表示はできてもRTBの収益は発生しません。
この通知を受け取ったら、もう一度Loadからやり直す必要があります。
***

#### VAMPLoadStart
~~~C#
void VAMPLoadStart(string msg)
~~~
アドネットワークごとの広告取得が開始された時に通知されます。
***

#### VAMPLoadResult
~~~C#
void VAMPLoadResult(string msg)
~~~
アドネットワークごとの広告取得結果が通知されます(成功/失敗どちらも通知)。
***

#### VAMPCountryCode
~~~C#
void VAMPCountryCode(string msg)
~~~
VAMPUnitySDK.getCountryCodeメソッドの取得結果が通知されます。
***
