Version： v3.1.7

対応OS： Android4.1以降、iOS9.0以降

# API Reference
- VAMPUnitySDK Class
    - Methods
        - [VAMPUnitySDK.initialize](#vampunitysdkinitialize)
        - [VAMPUnitySDK.setTestMode](#vampunitysdksettestmode)
        - [VAMPUnitySDK.isTestMode](#vampunitysdkistestmode)
        - [VAMPUnitySDK.setDebugMode](#vampunitysdksetdebugmode)
        - [VAMPUnitySDK.isDebugMode](#vampunitysdkisdebugmode)
        - [VAMPUnitySDK.isEUAccess](#vampunitysdkiseuaccess)
        - [VAMPUnitySDK.SDKVersion](#vampunitysdksdkversion)
        - [VAMPUnitySDK.SupportedOSVersion](#vampunitysdksupportedosversion)
        - [VAMPUnitySDK.isSupportedOSVersion](#vampunitysdkissupportedosversion)
        - [VAMPUnitySDK.setVAMPListener](#vampunitysdksetvamplistener)
        - [VAMPUnitySDK.setAdvancedListener](#vampunitysdksetadvancedlistener)
        - [VAMPUnitySDK.setMediationTimeout](#vampunitysdksetmediationtimeout)
        - [VAMPUnitySDK.setTargeting](#vampunitysdksettargeting)
        - [VAMPUnitySDK.getCountryCode (deprecated)](#vampunitysdkgetcountrycodedeprecated)
        - [VAMPUnitySDK.getLocation](#vampunitysdkgetlocation)
        - [VAMPUnitySDK.setUserConsent](#vampunitysdksetuserconsent)
        - [VAMPUnitySDK.setCoppaChildDirected (deprecated)](#vampunitysdksetcoppachilddirecteddeprecated)
        - [VAMPUnitySDK.isCoppaChildDirected (deprecated)](#vampunitysdkiscoppachilddirecteddeprecated)
        - [VAMPUnitySDK.setChildDirected](#vampunitysdksetchilddirected)
        - [VAMPUnitySDK.isChildDirected](#vampunitysdkischilddirected)
        - [VAMPUnitySDK.setUnderAgeOfConsent](#vampunitysdksetunderageofconsent)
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
    - Properties
        - [VAMPUnitySDK.VAMPUnityPluginVersion](#vampunitysdkvampunitypluginversion)
    - Enumerations
        - [VAMPUnitySDK.ConsentStatus](#vampunitysdkconsentstatus)
        - [VAMPUnitySDK.UnderAgeOfConsent](#vampunitysdkunderageofconsent)
        - [VAMPUnitySDK.Gender](#vampunitysdkgender)
    - Delegates
        - [VAMPUnitySDK.GetCountryCodeCallback](#vampunitysdkgetcountrycodecallback)
        - [VAMPUnitySDK.IsEUAccessCallback](#vampunitysdkiseuaccesscallback)
        - [VAMPUnitySDK.GetLocationCallback](#vampunitysdkgetlocationcallback)
    - Interfaces
        - [VAMPUnitySDK.IVAMPListener Interface](#vampunitysdkivamplistener-interface)
            - Methods
                - [VAMPUnitySDK.IVAMPListener.VAMPDidReceive](#vampunitysdkivamplistenervampdidreceive)
                - [VAMPUnitySDK.IVAMPListener.VAMPDidFailToLoad](#vampunitysdkivamplistenervampdidfailtoload)
                - [VAMPUnitySDK.IVAMPListener.VAMPDidFailToShow](#vampunitysdkivamplistenervampdidfailtoshow)
                - [VAMPUnitySDK.IVAMPListener.VAMPDidOpen](#vampunitysdkivamplistenervampdidopen)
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
        - [VAMPUnitySDK.VAMPLocation Class](#vampunitysdkgetlocation-class)
            - Properties
                - [VAMPUnitySDK.VAMPLocation.CountryCode](#vampunitysdkvamplocationcountrycode)
                - [VAMPUnitySDK.VAMPLocation.Region](#vampunitysdkvamplocationregion)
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

#### VAMPUnitySDK.setTestMode
~~~C#
public static void setTestMode(bool testMode)
~~~
**true**を指定すると収益が発生しないテスト広告が配信されます。    
ストアに申請する場合は**コメントアウト**か**false**に設定してください。    
各アドネットワークのテストモードと連動します。  
対象（Android）: AdMob、maio、nend（manifestに記載が必要）、UnityAds、Mintegral  
対象（iOS）: AdMob、FAN、maio、nend、UnityAds、Mintegral  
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
対象（iOS）: RTB、AppLovin、FAN、nend、UnityAds、Vungle、Tapjoy、TikTok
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
|callback|isEUAccessの結果を受け取るためのコールバック([IsEUAccessCallback](#vampunitysdkiseuaccesscallback)) |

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

#### VAMPUnitySDK.getCountryCode(deprecated)
~~~C#
public static void getCountryCode(GetCountryCodeCallback callback)
~~~
２文字の国コード (JP、USなど[ISO3166-1](https://ja.wikipedia.org/wiki/ISO_3166-1)) を取得します。  
IPから国を判別できなかった、リクエストがタイムアウトしたなど、正常に値が返せないケースは"99"を返却します。  
[UnityPluginで国判定するサンプル](https://gist.github.com/mukae-ss/9131fa350e09db77dbab247500c94750)  
※ v3.1.7からは非推奨です

##### パラメーター
|名前|内容|
|---|---|
|callback|VAMPからgetCountryCodeの結果を受け取るためのcallback([GetCountryCodeCallback](#vampunitysdkgetcountrycodecallback)) コールバック|
***

#### VAMPUnitySDK.getLocation
~~~C#
public static void getLocation(GetLocationCallback callback)
~~~
２文字の国コード (JP、USなど[ISO3166-1](https://ja.wikipedia.org/wiki/ISO_3166-1)) や地域コードを取得します。   
取得できる情報の詳細については[VAMPLocation](#vampunitysdkvamplocation-class)を参照してください。  

※ add on v3.1.7

##### パラメーター
|名前|内容|
|---|---|
|callback|[GetLocationCallback](#vampunitysdkgetlocationcallback)コールバック|
***

#### VAMPUnitySDK.setUserConsent
~~~C#
public static void setUserConsent(ConsentStatus status)
~~~
ユーザの同意を設定します。ユーザの同意がある場合は[ConsentStatus](#vampunitysdkconsentstatus).Acceptedを設定します。

##### パラメーター
|名前|内容|
|---|---|
|status|ユーザ同意ステータス([ConsentStatus](#vampunitysdkconsentstatus)) |

***

#### VAMPUnitySDK.setCoppaChildDirected(deprecated)
~~~C#
public static void setCoppaChildDirected(bool childDirected)
~~~
特定の年齢未満のユーザからのアクセスかどうかを設定します。  
**YES**に設定した場合はIDFAを送りません。  
COPPA、GDPRでは特定の年齢未満のユーザに対するデータの取り扱いについていくつかの義務が課せられています。  
これらの対象の国のユーザが特定の年齢未満の場合にはYESを設定してください。  
以下のアドネットワークの特定の年齢未満のユーザからのアクセスかどうかを設定する機能と連動します。  
(AdMob、FAN、Tapjoy、AppLovin)

#### パラメーター
|名前|内容|
|---|---|
|childDirected|特定の年齢未満のユーザかどうか|
***

#### VAMPUnitySDK.isCoppaChildDirected(deprecated)
~~~C#
public static bool isCoppaChildDirected()
~~~
[setCoppaChildDirected](#vampsetcoppachilddirecteddeprecated)で設定した値を取得します。  

#### 戻り値
[setCoppaChildDirected](#vampsetcoppachilddirecteddeprecated)で設定した値。
***

#### VAMPUnitySDK.setChildDirected
~~~C#
public static void setChildDirected(bool childDirected)
~~~
特定の年齢未満のユーザからのアクセスかどうかを設定します。  
**true**に設定した場合はIDFAを送りません。  
COPPA、GDPRでは特定の年齢未満のユーザに対するデータの取り扱いについていくつかの義務が課せられています。  
これらの対象の国のユーザが特定の年齢未満の場合にはtrueを設定してください。  
以下のアドネットワークの特定の年齢未満のユーザからのアクセスかどうかを設定する機能と連動します。  
(AdMob、FAN、Tapjoy、AppLovin)

#### パラメーター
|名前|内容|
|---|---|
|childDirected|同意年齢未満のユーザかどうか|
***

#### VAMPUnitySDK.isChildDirected
~~~C#
public static bool isChildDirected()
~~~
[setChildDirected](#vampsetchilddirected)で設定した値を取得します。  

##### 戻り値
[setChildDirected](#vampsetchilddirected)で設定した値。
***

#### VAMPUnitySDK.setUnderAgeOfConsent
~~~C#
public static void setUnderAgeOfConsen(UnderAgeOfConsent underAgeOfConsent)
~~~
GDPRの対象ユーザで特定の年齢未満であるかどうかを設定します。  
以下のアドネットワークと連動します。  
(AdMob、AppLovin、Tapjoy)  

##### パラメーター
|名前|内容|
|---|---|
|underAgeOfConsent|同意年齢未満のユーザかどうか([UnderAgeOfConsent](#vampunitysdkunderageofconsent)) 参照|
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

### Properties

#### VAMPUnitySDK.VAMPUnityPluginVersion
~~~C#
public static string VAMPUnityPluginVersion
~~~

VAMP UnityPluginのバージョンを取得します。
***

### Enumerations

#### VAMPUnitySDK.ConsentStatus
|コード|内容|
|---|---|
|UNKNOWN|ユーザの同意が不明です(デフォルト)|
|ACCEPTED|ユーザは同意しています|
|DENIED|ユーザは拒否しています|
***

#### VAMPUnitySDK.UnderAgeOfConsent
|コード|内容|
|---|---|
|UNKNOWN|不明 (同意年齢未満のユーザかどうか不明)|
|TRUE|同意年齢未満のユーザ|
|FALSE|同意年齢未満でないユーザ|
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
|countryCode|２文字の国コード（ JP、USなど[ISO3166-1](https://ja.wikipedia.org/wiki/ISO_3166-1) ）|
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

#### VAMPUnitySDK.GetLocationCallback
~~~C#
public delegate void GetLocationCallback(VAMPLocation location)
~~~
[getLocation](#vampunitysdkgetlocation)の通知を受け取るためのデリゲートです。

##### パラメーター
|名前|内容|
|---|---|
|location|[VAMPLocation](#vampunitysdkvamplocation-class) オブジェクト|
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

#### VAMPUnitySDK.IVAMPListener.VAMPDidOpen
~~~C#
void VAMPDidOpen(string placementId, string adnwName)
~~~
広告が表示されると通知されます。  
アドネットワークから表示開始時 (表示開始の通知がなければ、表示開始直前)の通知を受け取ったタイミングで通知されます。  
アドネットワークによって発生タイミングが異なります。  
※ added on v3.1.7

##### パラメーター
|名前|内容|
|---|---|
|placementId|広告枠ID|
|adnwName|アドネットワーク名|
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
void VAMPDidClose(string placementId, string adnwName, bool adClicked)
~~~
広告が閉じられた時に通知されます。
ユーザキャンセルなども含まれるため、インセンティブ付与は[VAMPDidComplete](#vampunitysdkivamplistenervampdidcomplete)で判定してください。

##### パラメーター
|名前|内容|
|---|---|
|placementId|広告枠ID|
|adnwName|アドネットワーク名|
|adClicked|広告がクリックされたかどうか|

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

性別([Gender](#vampunitysdkgender)) を設定します。
***
#### VAMPUnitySDK.Targeting.Birthday
~~~C#
public Birthday Birthday { get; set; }
~~~
誕生日([Birthday](#vampunitysdkbirthday-class)) を設定します。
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

### VAMPUnitySDK.VAMPLocation Class
### Properties
#### VAMPUnitySDK.VAMPLocation.CountryCode
~~~C#
public string CountryCode { get; }
~~~
国コード  
2文字の国コード(JP,USなど)を取得します。  

IPから国を判別できなかった、リクエストがタイムアウトしたなど、
正常に値が返せない場合は"99"が返却されます。  

[UnityPluginで国判定するサンプル](https://gist.github.com/mukae-ss/9131fa350e09db77dbab247500c94750)

##### 戻り値
国コード
***

#### VAMPUnitySDK.VAMPLocation.region
~~~C#
public string Region { get; }
~~~
地域コード  
  
地域コードはISO_3166-2に準拠したコードを返します。  
[ISO_3166-2(JP)](https://en.wikipedia.org/wiki/ISO_3166-2:JP)  
[ISO_3166-2(US)](https://en.wikipedia.org/wiki/ISO_3166-2:US)  

リクエストがタイムアウトしたり、地域コードが取得できなかった場合は、空文字が返却されます。
#### 戻り値
地域コード
***