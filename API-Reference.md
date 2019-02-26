Version： v3.1.0

対応OS： Android4.4以降、iOS9.0以降

# API Reference
- VAMPUnitySDK Class
    - Methods
        - [VAMPUnitySDK.initialize](#vampunitysdkinitialize)
        - [VAMPUnitySDK.initVAMP (deprecated)](#vampunitysdkinitvampdeprecated)
        - [VAMPUnitySDK.setTestMode](#vampunitysdksettestmode)
        - [VAMPUnitySDK.isTestMode](#vampunitysdkistestmode)
        - [VAMPUnitySDK.setDebugMode](#vampunitysdksetdebugmode)
        - [VAMPUnitySDK.isDebugMode](#vampunitysdkisdebugmode)
        - [VAMPUnitySDK.isEUAccess](#vampunitysdkiseuaccess)
        - [VAMPUnitySDK.isEUAccess (deprecated)](#vampunitysdkiseuaccessdeprecated)
        - [VAMPUnitySDK.SDKVersion](#vampunitysdksdkversion)
        - [VAMPUnitySDK.SupportedOSVersion](#vampunitysdksupportedosversion)
        - [VAMPUnitySDK.isSupportedOSVersion](#vampunitysdkissupportedosversion)
        - [VAMPUnitySDK.setVAMPListener](#vampunitysdksetvamplistener)
        - [VAMPUnitySDK.setAdvancedListener](#vampunitysdksetadvancedlistener)
        - [VAMPUnitySDK.initializeAdnwSDK (deprecated)](#vampunitysdkinitializeadnwsdkdeprecated)
        - [VAMPUnitySDK.setMediationTimeout](#vampunitysdksetmediationtimeout)
        - [VAMPUnitySDK.setTargeting](#vampunitysdksettargeting)
        - [VAMPUnitySDK.getCountryCode](#vampunitysdkgetcountrycode)
        - [VAMPUnitySDK.getCountryCode (deprecated)](#vampunitysdkgetcountrycodedeprecated)
        - [VAMPUnitySDK.setUserConsent](#vampunitysdksetuserconsent)
        - [VAMPUnitySDK.setCoppaChildDirected](#vampunitysdksetcoppachilddirected)
        - [VAMPUnitySDK.isCoppaChildDirected](#vampunitysdkiscoppachilddirected)
        - [VAMPUnitySDK.setFrequencyCap](#vampunitysdksetfrequencycap)
        - [VAMPUnitySDK.clearFrequencyCap](#vampunitysdkclearfrequencycap)
        - [VAMPUnitySDK.isFrequencyCapped](#vampunitysdkisfrequencycapped)
        - [VAMPUnitySDK.getFrequencyCappedStatus](#vampunitysdkgetfrequencycappedstatus)
        - [VAMPUnitySDK.resetFrequencyCap](#vampunitysdkresetfrequencycap)
        - [VAMPUnitySDK.resetFrequencyCapAll](#vampunitysdkresetfrequencycapall)
        - [VAMPUnitySDK.load](#vampunitysdkload)
        - [VAMPUnitySDK.preload](#vampunitysdkpreload)
        - [VAMPUnitySDK.isReady](#vampunitysdkisready)
        - [VAMPUnitySDK.show](#vampunitysdkshow)
        - [VAMPUnitySDK.clearLoaded (deprecated)](#vampunitysdkclearloadeddeprecated)
    - Properties
        - [VAMPUnitySDK.VAMPUnityPluginVersion](#vampunitysdkvampunitypluginversion)
    - Enumerations
        - [VAMPUnitySDK.InitializeState](#vampunitysdkinitializestate)
        - [VAMPUnitySDK.ConsentStatus](#vampunitysdkconsentstatus)
        - [VAMPUnitySDK.Gender](#vampunitysdkgender)
    - Delegates
        - [VAMPUnitySDK.GetCountryCodeCallback](#vampunitysdkgetcountrycodecallback)
        - [VAMPUnitySDK.IsEUAccessCallback](#vampunitysdkiseuaccesscallback)
    - Interfaces
        - [VAMPUnitySDK.IVAMPListener Interface](#vampunitysdkivamplistener-interface)
            - Methods
                - [VAMPUnitySDK.IVAMPListener.VAMPDidReceive](#vampunitysdkivamplistenervampdidreceive)
                - [VAMPUnitySDK.IVAMPListener.VAMPDidFailToLoad](#vampunitysdkivamplistenervampdidfailtoload)
                - [VAMPUnitySDK.IVAMPListener.VAMPDidFailToShow](#vampunitysdkivamplistenervampdidfailtoshow)
                - [VAMPUnitySDK.IVAMPListener.VAMPDidComplete](#vampunitysdkivamplistenervampdidcomplete)
                - [VAMPUnitySDK.IVAMPListener.VAMPDidClose](#vampunitysdkivamplistenervampdidclose)
                - [VAMPUnitySDK.IVAMPListener.VAMPDidExpired](#vampunitysdkivamplistenervampdidexpired)
        - [VAMPUnitySDK.IVAMPAdvancedListener Interface](#vampunitysdkivampadvancedlistener-interface)
            - Methods
                - [VAMPUnitySDK.IVAMPAdvancedListener.VAMPLoadStart](#vampunitysdkivampadvancedlistenervamploadstart)
                - [VAMPUnitySDK.IVAMPAdvancedListener.VAMPLoadResult](#vampunitysdkivampadvancedlistenervamploadresult)
    - Classes
        - [VAMPUnitySDK.Targeting Class](#vampunitysdktargeting-class)
            - Properties
                - [VAMPUnitySDK.Targeting.Gender](#vampunitysdktargetinggender)
                - [VAMPUnitySDK.Targeting.Birthday](#vampunitysdktargetingbirthday)
        - [VAMPUnitySDK.Birthday Class](#vampunitysdkbirthday-class)
            - Properties
                - [VAMPUnitySDK.Birthday.Year](#vampunitysdkbirthdayyear)
                - [VAMPUnitySDK.Birthday.Month](#vampunitysdkbirthdaymonth)
                - [VAMPUnitySDK.Birthday.Day](#vampunitysdkbirthdayday)
        - [VAMPUnitySDK.VAMPConfiguration Class](#vampunitysdkvampconfiguration-class)
            - Methods
                - [VAMPUnitySDK.VAMPConfiguration.getInstance](#vampunitysdkvampconfigurationgetinstance)
            - Properties
                - [VAMPUnitySDK.VAMPConfiguration.PlayerCancelable](#vampunitysdkvampconfigurationplayercancelable)
                - [VAMPUnitySDK.VAMPConfiguration.PlayerAlertTitleText](#vampunitysdkvampconfigurationplayeralerttitletext)
                - [VAMPUnitySDK.VAMPConfiguration.PlayerAlertBodyText](#vampunitysdkvampconfigurationplayeralertbodytext)
                - [VAMPUnitySDK.VAMPConfiguration.PlayerAlertCloseButtonText](#vampunitysdkvampconfigurationplayeralertclosebuttontext)
                - [VAMPUnitySDK.VAMPConfiguration.PlayerAlertContinueButtonText](#vampunitysdkvampconfigurationplayeralertcontinuebuttontext)
        - [VAMPUnitySDK.VAMPFrequencyCappedStatus Class](#vampunitysdkvampfrequencycappedstatus-class)
            - Methods
                - [VAMPUnitySDK.VAMPFrequencyCappedStatus.Dispose](#vampunitysdkvampfrequencycappedstatusdispose)
            - Properties
                - [VAMPUnitySDK.VAMPFrequencyCappedStatus.IsCapped](#vampunitysdkvampfrequencycappedstatusiscapped)
                - [VAMPUnitySDK.VAMPFrequencyCappedStatus.ImpressionLimit](#vampunitysdkvampfrequencycappedstatusimpressionlimit)
                - [VAMPUnitySDK.VAMPFrequencyCappedStatus.TimeLimit](#vampunitysdkvampfrequencycappedstatustimelimit)
                - [VAMPUnitySDK.VAMPFrequencyCappedStatus.Impressions](#vampunitysdkvampfrequencycappedstatusimpressions)
                - [VAMPUnitySDK.VAMPFrequencyCappedStatus.RemainingTime](#vampunitysdkvampfrequencycappedstatusremainingtime)
        - [VAMPUnitySDK.MessageUtil Class](#vampunitysdkmessageutil-class)
            - Methods
                - [VAMPUnitySDK.MessageUtil.ParseMessage](#vampunitysdkmessageutilparsemessage)
        - [VAMPUnitySDK.DeviceUtil Class (deprecated)](#vampunitysdkdeviceutil-classdeprecated)
            - Methods
                - [VAMPUnitySDK.DeviceUtil.GetInfo](#vampunitysdkdeviceutilgetinfo)
- Callback Methods
    - [VAMPDidReceive (deprecated)](#vampdidreceivedeprecated)
    - [VAMPDidFailToLoad (deprecated)](#vampdidfailtoloaddeprecated)
    - [VAMPDidFailToShow (deprecated)](#vampdidfailtoshowdeprecated)
    - [VAMPDidFail (deprecated)](#vampdidfaildeprecated)
    - [VAMPDidComplete (deprecated)](#vampdidcompletedeprecated)
    - [VAMPDidClose (deprecated)](#vampdidclosedeprecated)
    - [VAMPDidExpired (deprecated)](#vampdidexpireddeprecated)
    - [VAMPLoadStart (deprecated)](#vamploadstartdeprecated)
    - [VAMPLoadResult (deprecated)](#vamploadresultdeprecated)
    - [VAMPCountryCode (deprecated)](#vampcountrycodedeprecated)
    - [VAMPIsEUAccess (deprecated)](#vampiseuaccessdeprecated)

## VAMPUnitySDK class

### VAMPUnitySDK Methods

#### VAMPUnitySDK.initialize
~~~C#
public static void initialize(string placementID)
~~~
VAMPUnitySDKクラスの初期化を行います。

##### パラメーター
|名前|内容|
|---|---|
|placementID|広告枠ID|

***

#### VAMPUnitySDK.initVAMP(deprecated)
~~~C#
public static void initVAMP(GameObject obj, string placementID)
~~~
VAMPUnitySDKクラスの初期化を行います。（リスナーのセットなど）  
※ v3.0.4からinitVAMPはdeprecatedです。代わりに[VAMPUnitySDK.initialize](#vampunitysdkinitialize)を使用してください。


##### パラメーター
|名前|内容|
|---|---|
|obj|VAMPからのSendMessageにより通知を受け取るGameObject|
|placementID|広告枠ID|
***

#### VAMPUnitySDK.setTestMode
~~~C#
public static void setTestMode(bool testMode)
~~~
**true**を指定すると収益が発生しないテスト広告が配信されます。    
ストアに申請する場合は**コメントアウト**か**false**に設定してください。    
各アドネットワークのテストモードと連動します。  
対象（Android）: AdMob、AppLovin、maio、nend（manifestに記載が必要）、UnityAds、Mintegral  
対象（iOS）: AdMob、AppLovin、FAN、maio、nend、UnityAds、Mintegral  
デフォルト（設定していない場合）はfalse。RTB案件は配信されません。

##### パラメーター
|名前|内容|
|---|---|
|testMode|テストモードを有効にするかどうか|
***

#### VAMPUnitySDK.isTestMode
~~~C#
public static bool isTestMode()
~~~
テストモードに設定されているか確認できます。

##### 戻り値
テストモードに設定されていれば**true**、そうでなければ**false**
***

#### VAMPUnitySDK.setDebugMode
~~~C#
public static void setDebugMode(bool debugMode)
~~~
ログを詳細に出力するデバッグモードを設定します。  
各アドネットワークのデバッグモードと連動します。  
対象（Android）: RTB、AppLovin、nend（manifestに追記が必要）、Tapjoy、UnityAds、Mintegral  
対象（iOS）: RTB、AppLovin、FAN、nend、UnityAds、Vungle、Tapjoy
デフォルト（設定していない場合）はfalseです。

##### パラメーター
|名前|内容|
|---|---|
|debugMode|デバッグモードを有効にするかどうか|
***

#### VAMPUnitySDK.isDebugMode
~~~C#
public static bool isDebugMode()
~~~
デバッグモードが設定されているか確認できます。

##### 戻り値
デバッグモードが設定されていれば**true**、そうでなければ**false**
***

#### VAMPUnitySDK.isEUAccess
~~~C#
public static void isEUAccess(IsEUAccessCallback callback)
~~~
EU圏アクセス判定をします（trueならEU圏からのアクセス）。    
IPを元に以下の国からのアクセスかを判定します。    
ベルギーBE, ブルガリアBG, チェコCZ, デンマークDK,ドイツDE, エストニアEE, アイルランドIE, ギリシャGR, スペインES, フランスFR, クロアチアHR, イタリアIT, キプロスCY, ラトビアLV, リトアニアLT, ルクセンブルクLU, ハンガリーHU, マルタMT, オランダNL, オーストリアAT, ポーランドPL, ポルトガルPT, ルーマニアRO, スロベニアSI, スロバキアSK, フィンランドFI, スウェーデンSE, イギリスGB、アイスランドIS、リヒテンシュタインLI、ノルウエーNO、ギアナGF、ポリネシアPF、フランス領南方・南極地域TF、サン・マルタン（フランス領）MF、シント・マールテン（オランダ領）SX、イギリス領ヴァージン諸島VG、イギリス領インド洋地域IO  
※IPから国が判別できなかった場合もtrueに判定されます。

##### パラメーター
|名前|内容|
|---|---|
|callback|isEUAccessの結果を受け取るためのコールバック([IsEUAccessCallback](#vampunitysdkiseuaccesscallback))|

***

#### VAMPUnitySDK.isEUAccess(deprecated)
~~~C#
public static void isEUAccess(GameObject obj)
~~~

※v3.0.4からVAMPUnitySDK.isEUAccess(GameObject obj)はdeprecatedです。代わりに[VAMPUnitySDK.isEUAccess(IsEUAccessCallback callback)](#vampunitysdkiseuaccess)を使用してください。

##### パラメーター
|名前|内容|
|---|---|
|obj|VAMPからSendMessageにより通知([VAMPIsEUAccess](#vampiseuaccessdeprecated))を受け取るためのGameObject|

***

#### VAMPUnitySDK.SDKVersion
~~~C#
public static string SDKVersion()
~~~
VAMP SDKのSDKバージョンを返します。この返却される値は、Androidの場合はVAMP.aarのバージョン、iOSの場合はVAMP.frameworkのバージョンになります。

##### 戻り値
VAMPSDKのSDKバージョン
***

#### VAMPUnitySDK.SupportedOSVersion
~~~C#
public static float SupportedOSVersion()
~~~
VAMP SDKがサポートするOSの最低バージョンを返します。Androidの場合はAPIレベルの返却になります。

##### 戻り値
VAMP SDKがサポートするOSの最低バージョン
***

#### VAMPUnitySDK.isSupportedOSVersion
~~~C#
public static bool isSupportedOSVersion()
~~~
VAMP SDKがサポートするOSバージョンか確認できます。

##### 戻り値
VAMP SDKがサポートするOSバージョン
***

#### VAMPUnitySDK.setVAMPListener
~~~C#
public static void setVAMPListener(IVAMPListener listener)
~~~
[IVAMPListener](#vampunitysdkivamplistener-interface)を設定します。


##### パラメーター
|名前|内容|
|---|---|
|listener|[IVAMPListener](#vampunitysdkivamplistener-interface)リスナー|
***

#### VAMPUnitySDK.setAdvancedListener
~~~C#
public static void setAdvancedListener(IVAMPAdvancedListener listener)
~~~
[IVAMPAdvancedListener](#vampunitysdkivampadvancedlistener-interface)を設定します。

##### パラメーター
|名前|内容|
|---|---|
|listener|[IVAMPAdvancedListener](#vampunitysdkivampadvancedlistener-interface)リスナー|
***

#### VAMPUnitySDK.initializeAdnwSDK(deprecated)
~~~C#
public static void initializeAdnwSDK(string placementID)
~~~
~~~C#
public static void initializeAdnwSDK(string placementID, InitializeState state, int duration)
~~~
アプリ起動時にアドネットワークのSDKを初期化します。  
対象:AppLovin、maio、nend、UnityAds、Vungle、Tapjoy  
1アプリに複数枠ある場合、広告枠の数ぶんinitializeAdnwSDKを実行する必要はありません。  
1アプリにつき1回だけ実行してください。

##### パラメーター
|名前|内容|
|---|---|
|placementiD|アドネットワークSDKの初期化を行う広告枠ID|
|state|[InitializeState](#vampunitysdkinitializestate)|
|duration|アドネットワークSDKを呼び出す間隔(秒単位)。最小4秒、最大60秒。デフォルトは10秒。|

***

~~~C#
public static void initializeAdnwSDK(string placementID, string state, int duration)
~~~
※ v3.0.4からinitializeAdnwSDK(string placementID, string state, int duration)はdeprecatedです。代わりに[initializeAdnwSDK](#vampunitysdkinitializeadnwsdk)を使用してください。

##### パラメーター
|名前|内容|
|---|---|
|placementiD|アドネットワークSDKの初期化を行う広告枠ID|
|state|[InitializeState](#vampunitysdkinitializestate)の文字列|
|duration|アドネットワークSDKを呼び出す間隔(秒単位)。最小4秒、最大60秒。デフォルトは10秒。|
***
#### VAMPUnitySDK.setMediationTimeout
~~~C#
public static void setMediationTimeout(int timeout)
~~~
アドネットワーク側の広告取得を待つタイムアウト時間を秒単位で設定します。  

##### パラメーター
|名前|内容|
|---|---|
|timeout|アドネットワーク側の広告取得を待つタイムアウト時間(秒)。デフォルト15秒（5秒〜60秒の範囲で設定可能）。|
***

#### VAMPUnitySDK.setTargeting
~~~C#
public static void setTargeting(Targeting targeting)
~~~
アドネットワークSDKのユーザー属性ターゲティングを設定します。    
対応アドネットワーク：AdMob（Androidのみ）、nend（v4.0.3以降）、Mintegral

##### パラメーター
|名前|内容|
|---|---|
|targeting|[Targeting](#vampunitysdktargeting-class)インスタンス|

##### 使用例
~~~C#
var targeting = new VAMPUnitySDK.Targeting();

// 性別をセットします (UNKNOWN/MALE/FEMALE)
targeting.Gender = VAMPUnitySDK.Gender.FEMALE;

// 誕生日をセットします (年(西暦), 月, 日)
targeting.Birthday = new VAMPUnitySDK.Birthday(1980, 2, 20);

VAMPUnitySDK.setTargeting(targeting);
~~~
***

#### VAMPUnitySDK.getCountryCode
~~~C#
public static void getCountryCode(GetCountryCodeCallback callback)
~~~
２文字の国コード（JP、USなど[ISO3166-1](https://ja.wikipedia.org/wiki/ISO_3166-1)）を取得します。  
IPから国を判別できなかった、リクエストがタイムアウトしたなど、正常に値が返せないケースは"99"を返却します。  
[UnityPluginで国判定するサンプル](https://gist.github.com/mukae-ss/9131fa350e09db77dbab247500c94750)

##### パラメーター
|名前|内容|
|---|---|
|callback|VAMPからgetCountryCodeの結果を受け取るためのcallback([GetCountryCodeCallback](#vampunitysdkgetcountrycodecallback))コールバック|
***

#### VAMPUnitySDK.getCountryCode(deprecated)
~~~C#
public static void getCountryCode(GameObject obj)
~~~
※ v3.0.4からVAMPUnitySDK.getCountryCode(GameObject obj)はdeprecatedです。代わりに[VAMPUnitySDK.getCountryCode(GetCountryCodeCallback callback)](#vampunitysdkgetcountrycode)を使用してください。

##### パラメーター
|名前|内容|
|---|----|
|obj|VAMPからgetCountryCodeの結果をSendMessageにより通知([VAMPCountryCode](#vampcountrycodedeprecated))を受け取るためのGameObject|
***

#### VAMPUnitySDK.setUserConsent
~~~C#
public static void setUserConsent(ConsentStatus status)
~~~
ユーザの同意を設定します。ユーザの同意がある場合は[ConsentStatus](#vampunitysdkconsentstatus).Acceptedを設定します。

##### パラメーター
|名前|内容|
|---|---|
|status|ユーザ同意ステータス([ConsentStatus](#vampunitysdkconsentstatus))|

***

#### VAMPUnitySDK.setCoppaChildDirected
~~~C#
public static void setCoppaChildDirected(bool childDirected)
~~~
特定の年齢未満のユーザからのアクセスかどうかを設定します。  
**YES**に設定した場合はIDFAを送りません。  
COPPA、GDPRでは特定の年齢未満のユーザに対するデータの取り扱いについていくつかの義務が課せられています。  
これらの対象の国のユーザが特定の年齢未満の場合にはYESを設定してください。  
以下のアドネットワークの特定の年齢未満のユーザからのアクセスかどうかを設定する機能と連動します。  
(AdMob、FAN、AppLovin、Tapjoy)

#### パラメーター
|名前|内容|
|---|---|
|childDirected|特定の年齢未満のユーザかどうか|
***

#### VAMPUnitySDK.isCoppaChildDirected
~~~C#
public static bool isCoppaChildDirected()
~~~
[setCoppaChildDirected](#vampsetcoppachilddirected)で設定した値を取得します。  

#### 戻り値
[setCoppaChildDirected](#vampsetcoppachilddirected)で設定した値。
***
#### VAMPUnitySDK.setFrequencyCap
~~~C#
public static void setFrequencyCap(string placementId, uint impressions, uint minutes)
~~~
フリークエンシーキャップ機能の設定をします。
指定した時間内に何回広告を表示できるかを設定します。

##### パラメーター
|名前|内容|
|---|---|
|placementId|フリークエンシーキャップを設定する広告枠ID|
|impressions|視聴制限回数|
|minutes|視聴回数がリセットされるまでの制限時間(分)。1以上1440未満で設定可能|

***

#### VAMPUnitySDK.clearFrequencyCap
~~~C#
public static void clearFrequencyCap(string placementId)
~~~
フリークエンシーキャップ機能が有効の時、キャップにかかっていればキャップを解除します。

##### パラメーター
|名前|内容|
|---|---|
|placementId|キャップを解除する広告枠ID|

***

#### VAMPUnitySDK.isFrequencyCapped
~~~C#
public static bool isFrequencyCapped(string placementId)
~~~
フリークエンシーキャップ機能が有効の時、キャップにかかっているか確認します。

##### パラメーター
|名前|内容|
|---|---|
|placementId|キャップにかかっているか確認する広告枠ID|

##### 戻り値
キャップにかかっていれば**true**、かかっていなければ**false**
***

#### VAMPUnitySDK.getFrequencyCappedStatus
~~~C#
public static VAMPFrequencyCappedStatus getFrequencyCappedStatus(string placementId)
~~~

フリークエンシーキャップ機能が有効の時、キャップ状況を取得します。

##### パラメーター
|名前|内容|
|---|---|
|placementId|キャップ状況を取得する広告枠ID|

##### 戻り値
キャップ状況を表す[VAMPFrequencyCappedStatus](#vampunitysdkvampfrequencycappedstatus-class)インスタンス
***

#### VAMPUnitySDK.resetFrequencyCap
~~~C#
public static void resetFrequencyCap(string placementId)
~~~

フリークエンシーキャップ機能が有効の時、指定した広告枠IDのフリークエンシーキャップの設定を解除します。

##### パラメーター
|名前|内容|
|---|---|
|placementId|フリークエンシーキャップの設定を解除する広告枠ID|

***

#### VAMPUnitySDK.resetFrequencyCapAll
~~~C#
public static void resetFrequencyCapAll()
~~~

全ての広告枠IDのフリークエンシーキャップの設定を解除します。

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
※[load](#vampunitysdkload)との違いとして、preloadを実行した結果（[VAMPDidReceive](#vampunitysdkivamplistenervampdidreceive)、[VAMPDidFailToLoad](#vampunitysdkivamplistenervampdidfailtoload)など）はリスナーで受け取ることはできません。
***

#### VAMPUnitySDK.isReady
~~~C#
public static bool isReady()
~~~
広告表示する準備が完了しているか確認します。  
[show](#vampunitysdkshow)で広告を表示する直前に、[load](#vampunitysdkload)が完了（[VAMPDidReceive](#vampunitysdkivamplistenervampdidreceive)通知）している状態を確認します。


##### 戻り値
広告を表示する準備が完了していれば**true**、そうでなければ**false**
***

#### VAMPUnitySDK.show
~~~C#
public static bool show()
~~~
広告を表示します。※動画が再生されます。

##### 戻り値
広告の表示に成功したら**true**、失敗すれば**false**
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

### Properties

#### VAMPUnitySDK.VAMPUnityPluginVersion
~~~C#
public static string VAMPUnityPluginVersion
~~~

VAMP UnityPluginのバージョンを取得します。
***

### Enumerations

#### VAMPUnitySDK.InitializeState
|コード|内容|
|---|---|
|AUTO|接続環境によって、WEIGHTとALL設定を自動的に切り替える<br>（Wi-Fi:ALL、キャリア回線:WEIGHT）|
|WEIGHT|配信比率が高いものをひとつ初期化する|
|ALL|全アドネットワークを初期化する|
|WIFIONLY|Wi-Fi接続時のみ全アドネットワークを初期化する|
※デフォルトはAUTO。
***

#### VAMPUnitySDK.ConsentStatus
|コード|内容|
|---|---|
|UNKNOWN|ユーザの同意が不明です(デフォルト)|
|ACCEPTED|ユーザは同意しています|
|DENIED|ユーザは拒否しています|
***

#### VAMPUnitySDK.Gender
|コード|内容|
|---|---|
|UNKNOWN|性別不明|
|MALE|男性|
|FEMALE|女性|
***

### VAMPUnitySDK Delegates

#### VAMPUnitySDK.GetCountryCodeCallback
~~~C#
public delegate void GetCountryCodeCallback(string countryCode)
~~~
[getCountryCode](#vampunitysdkgetcountrycode)の通知を受け取るためのデリゲートです。

##### パラメーター
|名前|内容|
|---|---|
|countryCode|２文字の国コード（JP、USなど[ISO3166-1](https://ja.wikipedia.org/wiki/ISO_3166-1)）|
***

#### VAMPUnitySDK.IsEUAccessCallback
~~~C#
public delegate void IsEUAccessCallback(bool access)
~~~
[isEUAccess](#vampunitysdkiseuaccess)の通知を受け取るためのデリゲートです。

##### パラメーター
|名前|内容|
|---|---|
|access|EU圏からのアクセスかどうか|
***

### VAMPUnitySDK Interfaces

### VAMPUnitySDK.IVAMPListener Interface

#### VAMPUnitySDK.IVAMPListener.VAMPDidReceive
~~~C#
void VAMPDidReceive(string placementId, string adnwName)
~~~
ロードが完了し、広告が表示できる状態になった時に通知されます。  
nReceiveは収益性より配信準備が早いものが優先されるので、  
収益性を重視する場合は[VAMPLoadResult](#vampunitysdkivampadvancedlistenervamploadresult)のsuccessで表示判定してください。

##### パラメーター
|名前|内容|
|---|---|
|placementId|広告枠ID|
|adnwName|アドネットワーク名|

***

#### VAMPUnitySDK.IVAMPListener.VAMPDidFailToLoad
~~~C#
void VAMPDidFailToLoad(VAMPError error, string placementId)
~~~
広告の取得に失敗すると通知されます。  
広告取得時のタイムアウトや、全てのアドネットワークの在庫が無い(フリクエンシーキャップ含む)。   
EU圏からのアクセスの場合（NO_ADNETWORK）が発生します。2018-05-23現在 ※将来変更するかもしれません

##### パラメーター
|名前|内容|
|---|---|
|error|[VAMPError](https://github.com/AdGeneration/VAMP-Unity-Plugin/wiki/API-Errors)|
|placementId|広告枠ID|
***

#### VAMPUnitySDK.IVAMPListener.VAMPDidFailToShow
~~~C#
void VAMPDidFailToShow(VAMPError error, string placementId)
~~~
広告の表示時にエラーが発生した時に通知されます。  
視聴完了する前にユーザーがキャンセルするなど。

##### パラメーター
|名前|内容|
|---|---|
|error|[VAMPError](https://github.com/AdGeneration/VAMP-Unity-Plugin/wiki/API-Errors)|
|placementId|広告枠ID|

***

#### VAMPUnitySDK.IVAMPListener.VAMPDidComplete
~~~C#
void VAMPDidComplete(string placementId, string adnwName)
~~~
インセンティブ付与可能になったタイミングで通知されます。  
※ユーザが途中で再生をスキップしたり、動画視聴をキャンセルすると発生しません。  
※アドネットワークによって発生タイミングが異なります。  
通常は動画再生が完了したタイミングで発生しますが、  
エンドカードを閉じた時に発生するのはAppLovin、UnityAds、Vungle、Mintegralです。

##### パラメーター
|名前|内容|
|---|---|
|placementId|広告枠ID|
|adnwName|アドネットワーク名|
***

#### VAMPUnitySDK.IVAMPListener.VAMPDidClose
~~~C#
void VAMPDidClose(string placementId, string adnwName)
~~~
広告が閉じられた時に通知されます。
ユーザキャンセルなども含まれるため、インセンティブ付与は[VAMPDidComplete](#vampunitysdkivamplistenervampdidcomplete)で判定してください。

##### パラメーター
|名前|内容|
|---|---|
|placementId|広告枠ID|
|adnwName|アドネットワーク名|

***

#### VAMPUnitySDK.IVAMPListener.VAMPDidExpired
~~~C#
void VAMPDidExpired(string placementId)
~~~

[load](#vampunitysdkload)完了してから１時間経過すると、RTBが広告表示できても無効扱いになり、収益が発生しません。  
この通知を受け取ったら[load](#vampunitysdkload)からやり直してください。  
通知を受け取ってから[isReady](#vampunitysdkisready)を実行すると**false**が返却されます。  
通知を受け取ってから[show](#vampunitysdkshow)を実行すると、[VAMPDidFailToShow](#vampunitysdkivamplistenervampdidfailtoshow)のNOT_LOADED_ADが返却されます。

##### パラメーター
|名前|内容|
|---|---|
|placementId|広告枠ID|

***

### VAMPUnitySDK.IVAMPAdvancedListener Interface

#### VAMPUnitySDK.IVAMPAdvancedListener.VAMPLoadStart
~~~C#
void VAMPLoadStart(string placementId, string adnwName)
~~~
アドネットワーク毎の広告取得が開始された時に通知されます。

##### パラメーター
|名前|内容|
|---|---|
|placementId|広告枠ID|
|adnwName|アドネットワーク名|

***

#### VAMPUnitySDK.IVAMPAdvancedListener.VAMPLoadResult
~~~C#
void VAMPLoadResult(string placementId, bool success, string adnwName, string message)
~~~
アドネットワーク毎の広告取得結果が通知されます(成功/失敗どちらも通知)。

##### パラメーター
|名前|内容|
|---|---|
|placementId|広告枠ID|
|success|広告取得に成功したかどうか|
|adnwName|アドネットワーク名|
|message|メッセージ|
***

## VAMPUnitySDK.Targeting Class
### Properties
#### VAMPUnitySDK.Targeting.Gender
~~~C#
public Gender Gender { get; set; }
~~~

性別([Gender](#vampunitysdkgender))を設定します。
***
#### VAMPUnitySDK.Targeting.Birthday
~~~C#
public Birthday Birthday { get; set; }
~~~
誕生日([Birthday](#vampunitysdkbirthday-class))を設定します。
***

## VAMPUnitySDK.Birthday Class
### Properties
#### VAMPUnitySDK.Birthday.Year
~~~C#
public int Year { get; }
~~~
誕生日の年を設定します。
***

#### VAMPUnitySDK.Birthday.Month
~~~C#
public int Month { get; }
~~~
誕生日の月を設定します。

***

#### VAMPUnitySDK.Birthday.Day
~~~C#
public int Day { get; }
~~~
誕生日の日を設定します。
***

## VAMPUnitySDK.VAMPConfiguration Class
### Methods
#### VAMPUnitySDK.VAMPConfiguration.GetInstance
~~~C#
public static VAMPConfiguration getInstance()
~~~
VAMPConfigurationインスタンスを取得します。

##### 戻り値
VAMPConfigurationインスタンス
***

### Properties
#### VAMPUnitySDK.VAMPConfiguration.PlayerCancelable
~~~C#
public bool PlayerCancelable { get; set; }
~~~

動画再生中にキャンセルが可能かどうかを設定します。  
※この機能はVungle、RTB/APCのみ有効

##### 値
動画再生中にキャンセルが可能なら**true**、そうでないなら**false**
***
#### VAMPUnitySDK.VAMPConfiguration.PlayerAlertTitleText
~~~C#
public string PlayerAlertTitleText { get; set; }
~~~
キャンセル機能が有効の時に表示するアラートダイアログのタイトルを設定します。  
※この機能はVungle、RTB/APCのみ有効

##### 値
アラートダイアログのタイトル
***

#### VAMPUnitySDK.VAMPConfiguration.PlayerAlertBodyText
~~~C#
public string PlayerAlertBodyText { get; set; }
~~~
キャンセル機能が有効の時に表示するアラートダイアログの本文を設定します。  
※この機能はVungle、RTB/APCのみ有効

#### 値
アラートダイアログの本文
***

#### VAMPUnitySDK.VAMPConfiguration.PlayerAlertCloseButtonText
~~~C#
public string PlayerAlertCloseButtonText { get; set; }
~~~
キャンセル機能が有効の時に表示するアラートダイアログの終了ボタンのテキストを設定します。  
※この機能はVungle、RTB/APCのみ有効

##### 値
アラートダイアログの終了ボタンのテキスト
***

#### VAMPUnitySDK.VAMPConfiguration.PlayerAlertContinueButtonText
~~~C#
public string PlayerAlertContinueButtonText { get; set; }
~~~
キャンセル機能が有効の時に表示するアラートダイアログの継続視聴ボタンのテキストを設定します。  
※この機能はVungle、RTB/APCのみ有効

##### 値
アラートダイアログの継続視聴ボタンのテキスト
***

## VAMPUnitySDK.VAMPFrequencyCappedStatus Class
VAMPFrequencyCappedStatus ClassはSystem.IDisposableインタフェースを実装しているので、usingブロックを用いて実装することをおすすめします。

##### 使用例
~~~C#
private string placementId;
...
void GetFrequencyCappedStatus()
{
    using (var status = VAMPUnitySDK.getFrequencyCappedStatus(placementId))
    {
        Debug.LogFormat("IsCapped:{0}", status.IsCapped);
    }
}
~~~
### Methods

#### VAMPUnitySDK.VAMPFrequencyCappedStatus.Dispose
~~~C#
public void Dispose()
~~~
アンマネージリソースの解放を行います。
***

### Properties
#### VAMPUnitySDK.VAMPFrequencyCappedStatus.IsCapped
~~~C#
public bool IsCapped { get; }
~~~
キャップにかかっているかどうかを確認します。

##### 値
キャップにかかっているなら**true**、かかっていないなら**false**
***

#### VAMPUnitySDK.VAMPFrequencyCapppedStatus.ImpressionLimit
~~~C#
public uint ImpressionLimit { get; }
~~~
フリークエンシーキャップ機能が有効の時、現在設定されている視聴制限回数を取得します。

##### 値
視聴制限回数

***
#### VAMPUnitySDK.VAMPFrequencyCappedStatus.TimeLimit
~~~C#
public uint TimeLimit { get; }
~~~
フリークエンシーキャップ機能が有効の時、現在設定されている視聴回数がリセットされるまでの制限時間を取得します。

##### 値
視聴回数がリセットされるまでの制限時間
***

#### VAMPUnitySDK.VAMPFrequencyCappedStatus.Impressions
~~~C#
public uint Impressions { get; }
~~~
フリークエンシーキャップ機能が有効の時、現在の視聴回数を取得します。

##### 値
現在の視聴回数

***

#### VAMPUnitySDK.VAMPFrequencyCappedStatus.RemainingTime
~~~C#
public uint RemainingTime { get; }
~~~
フリークエンシーキャップ機能が有効の時、次に視聴回数がリセットされるまでの残り時間を取得します。

##### 値
次に視聴回数がリセットされるまでの残り時間
***

## VAMPUnitySDK.MessageUtil Class
### Methods
#### VAMPUnitySDK.MessageUtil.ParseMessage
~~~C#
public static string[] ParseMessage(string msg)
~~~
VAMPからの通知をSendMessageにより取得した場合はこのメソッドでパースしてご利用ください。

##### パラメーター
|名前|内容|
|---|---|
|msg|パースするメッセージ|

##### 戻り値
パースした文字列の配列
***

## VAMPUnitySDK.DeviceUtil Class(deprecated)
### Methods
#### VAMPUnitySDK.DeviceUtil.GetInfo
~~~C#
public static string GetInfo(string infoName)
~~~
指定した文字列で端末情報を取得します。

##### パラメーター
|名前|内容|
|---|---|
|infoName|端末情報を取得するための文字列|

##### 戻り値
指定した端末情報

***

### VAMPUnitySDK Message
VAMPからの通知をSendMessageにより受け取る場合は以下のメソッドを実装してください。  
[initVAMP](#vampunitysdkinitvampdeprecated)により[VAMPUnitySDK](#vampunitysdk-class)を初期化する場合は以下のメソッドの実装が必要です。[initialize](#vampunitysdkinitialize)により[VAMPUnitySDK](#vampunitysdk-class)を初期化した場合は実装する必要はありません。  
引数のmsgを使用する場合には[VAMPUnitySDK.MessageUtil.ParseMessage](vampunitysdkmessageutilparsemessage)を使用してください。

#### VAMPDidReceive(deprecated)
~~~C#
void VAMPDidReceive(string msg)
~~~
広告のロードが完了し、表示できる状態になった時に通知されます。  
※ v3.0.4からVAMPDidReceiveはdeprecatedです。代わりに[VAMPUnitySDK.IVAMPListener.VAMPDidReceive](#vampunitysdkivamplistenervampdidreceive)を使用してください。

##### パラメーター
|名前|内容|
|---|---|
|msg|メッセージ|

##### 使用例
~~~C#
void VAMPDidReceive(string msg)
{
    var param = VAMPUnitySDK.MessageUtil.ParseMessage(msg);
    // param[0]:placementId
    // param[1]:adnwName
    Debug.LogFormat("Receive {0} {1}", param[0], param[1]);

    VAMPUnitySDK.show();
}
~~~
***

#### VAMPDidFailToLoad(deprecated)
~~~C#
void VAMPDidFailToLoad(string msg)
~~~
広告のロード時にエラーが発生した時に通知されます。  
広告取得時のタイムアウトや、全てのアドネットワークの在庫が無い(フリクエンシーキャップ含む)。   
EU圏からのアクセスの場合（NO_ADNETWORK）が発生します。2018-05-23現在 ※将来変更するかもしれません。  
※ v3.0.4からVAMPDidFailToLoadはdeprecatedです。代わりに[VAMPUnitySDK.IVAMPListener.VAMPDidFailToLoad](#vampunitysdkivamplistenervampdidfailtoload)を使用してください。

##### パラメーター
|名前|内容|
|---|---|
|msg|メッセージ|

##### 使用例
~~~C#
void VAMPDidFailToLoad(string msg)
{
    var param = VAMPUnitySDK.MessageUtil.ParseMessage(msg);
    // param[0]:error
    // param[1]:placementId
    Debug.LogFormat("FailToLoad {0} {1}", param[0], param[1]);
}
~~~
***

#### VAMPDidFailToShow(deprecated)
~~~C#
void VAMPDidFailToShow(string msg)
~~~
広告の表示時にエラーが発生した時に通知されます。  
視聴完了する前にユーザーがキャンセルするなど。  
※ v3.0.4からVAMPDidFailToShowはdeprecatedです。代わりに[VAMPUnitySDK.IVAMPListener.VAMPDidFailToShow](#vampunitysdkivamplistenervampdidfailtoshow)を使用してください。

##### パラメーター
|名前|内容|
|---|---|
|msg|メッセージ|

##### 使用例
~~~C#
void VAMPDidFailToShow(string msg)
{
    string[] param = VAMPUnitySDK.MessageUtil.ParseMessage(msg);
    // param[0]:error
    // param[1]:placementId
    Debug.LogFormat("FailToShow {0} {1}", param[0], param[1]);
}
~~~
***

#### VAMPDidFail(deprecated)
~~~C#
void VAMPDidFail(string msg)
~~~
広告のロード時や表示時にエラーが発生した時に通知されます。  
※ v3.0からVAMPDidFailはdeprecatedです。代わりに[VAMPDidFailToLoad](#vampdidfailtoloaddeprecated)および[VAMPDidFailToShow](#vampdidfailtoshowdeprecated)を使用してください。

##### パラメーター
|名前|内容|
|---|---|
|msg|メッセージ|

***

#### VAMPDidComplete(deprecated)
~~~C#
void VAMPDidComplete(string msg)
~~~
インセンティブ付与可能になったタイミングで通知されます。  
※ v3.0.4からVAMPDidCompleteはdeprecatedです。代わりに[VAMPUnitySDK.IVAMPListener.VAMPDidComplete](#vampunitysdkivamplistenervampdidcomplete)を使用してください。


##### パラメーター
|名前|内容|
|---|---|
|msg|メッセージ|


##### 使用例
~~~C#
void VAMPDidComplete(string msg)
{
    vars param = VAMPUnitySDK.MessageUtil.ParseMessage(msg);
    // param[0]:placementId
    // param[1]:adnwName
    Debug.LogFormat("Complete {0} {1}", param[0], param[1]);
}
~~~
***

#### VAMPDidClose(deprecated)
~~~C#
void VAMPDidClose(string msg)
~~~
広告が閉じられた時に通知されます。  
ユーザキャンセルなども含まれるのため、インセンティブ付与は[VAMPDidComplete](#vampdidcompletedeprecated)で判定してください。  
※ v3.0.4からVAMPDidCloseはdeprecatedです。代わりに[VAMPUnitySDK.IVAMPListener.VAMPDidClose](#vampunitysdkivamplistenervampdidclose)を使用してください。

##### パラメーター
|名前|内容|
|---|---|
|msg|メッセージ|

##### 使用例
~~~C#
void VAMPDidClose(string msg)
{
    var param = VAMPUnitySDK.MessageUtil.ParseMessage(msg);
    // param[0]:placementId
    // param[1]:adnwName
    Debug.LogFormat("Close {0} {1}", param[0], param[1]);
}
~~~
***

#### VAMPDidExpired(deprecated)
~~~C#
void VAMPDidExpired(string msg)
~~~
広告準備完了から55分経つと取得した広告の表示はできてもRTBの収益は発生しません。
この通知を受け取ったら、もう一度[load](#vampunitysdkload)からやり直す必要があります。  
※ v3.0.4からVAMPDidExpiredはdeprecatedです。代わりに[VAMPUnitySDK.IVAMPListener.VAMPDidExpired](#vampunitysdkivamplistenervampdidexpired)を使用してください。

##### パラメーター
|名前|内容|
|---|---|
|msg|メッセージ|

#### 使用例
~~~C#
void VAMPDidExpired(string msg)
{
    var param = VAMPUnitySDK.MessageUtil.ParseMessage(msg);
    // param[0]:placementId
    Debug.LogFormat("Expire {0}", param[0]);
}
~~~
***

#### VAMPLoadStart(deprecated)
~~~C#
void VAMPLoadStart(string msg)
~~~
アドネットワークごとの広告取得が開始された時に通知されます。  
※ v3.0.4からVAMPLoadStartはdeprecatedです。代わりに[VAMPUnitySDK.IVAMPAdvancedListener.VAMPLoadStart](#vampunitysdkivampadvancedlistenervamploadstart)を使用してください。

##### パラメーター
|名前|内容|
|---|---|
|msg|メッセージ|

##### 使用例
~~~C#
void VAMPLoadStart(string msg)
{
    var param = VAMPUnitySDK.MessageUtil.ParseMessage(msg);
    // param[0]:placementId
    Debug.LogFormat("LoadStart {0} {1}", param[0], param[1]);
}
~~~
***

#### VAMPLoadResult(deprecated)
~~~C#
void VAMPLoadResult(string msg)
~~~
アドネットワークごとの広告取得結果が通知されます(成功/失敗どちらも通知)。  
※ v3.0.4からVAMPLoadResultはdeprecatedです。代わりに[VAMPUnitySDK.IVAMPAdvancedListener.VAMPLoadResult](#vampunitysdkivampadvancedlistenervamploadresult)を使用してください。

##### パラメーター
|名前|内容|
|---|---|
|msg|メッセージ|

##### 使用例
~~~C#
void VAMPLoadResult(string msg)
{
    var param = VAMPUnitySDK.MessageUtil.ParseMessage(msg);
    // param[0]:placementId
    // param[1]:success
    // param[2]:adnwName
    // param[3]:message
    Debug.LogFormat("LoadResult {0} {2} success={1} message={3}",
            param[0], param[1], param[2], param[3]);
}
~~~
***

#### VAMPCountryCode(deprecated)
~~~C#
void VAMPCountryCode(string msg)
~~~
[VAMPUnitySDK.getCountryCode](#vampunitysdkgetcountrycodedeprecated)メソッドの取得結果が通知されます。  
※ v3.0.4から[VAMPUnitySDK.getCountryCode](#vampunitysdkgetcountrycodedeprecated)がdeprecatedになったため、VAMPCountryCodeもdeprecatedです。

##### パラメーター
|名前|内容|
|---|---|
|msg|メッセージ|

##### 使用例
~~~C#
...
private string countryCode;
...
void VAMPCountryCode(string msg)
{
    var param = VAMPUnitySDK.MessageUtil.ParseMessage(msg);
    // param[0]:isoCode
    countryCode = param[0];

    Debug.LogFormat("CountryCode {0}", param[0]);
}
~~~
***

#### VAMPIsEUAccess(deprecated)
~~~C#
void VAMPIsEUAccess(string msg)
~~~
[VAMPUnitySDK.isEUAccess](#vampunitysdkiseuaccessdeprecated)メソッドの取得結果が通知されます。  
※ v3.0.4から[VAMPUnitySDK.isEUAccess](#vampunitysdkiseuaccessdeprecated)がdeprecatedになったため、VAMPIsEUAccessもdeprecatedです。

##### パラメーター
|名前|内容|
|---|---|
|msg|メッセージ|

##### 使用例
~~~C#
void VAMPIsEUAccess(string msg)
{
    var param = VAMPUnitySDK.MessageUtil.ParseMessage(msg);
    // param[0]:access ("True"/"False")
    Debug.LogFormat("IsEUAccess {0}", param[0]);

    if (param[0] == "True")
    {
        // TODO: ユーザに広告が個人に関連する情報を取得することの同意を求めます

        // ユーザの入力を受け付けACCEPTEDまたはDENIEDをセットします
        VAMPUnitySDK.setUserConsent(VAMPUnitySDK.ConsentStatus.ACCEPTED);
    }
}
~~~
***
