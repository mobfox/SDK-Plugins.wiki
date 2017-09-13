# Android

## Installation
1. Download or clone whole ```SDK-Plugins``` project and Extract ```SDK-Plugins/Unity``` content into a temporary directory.
2. In your Unity project, create folder ```Assets/Plugins/Android```.<br />
Copy the following from ```SDK-Plugins/Unity/MobFox-Unity-Demo/Assets/Plugins/Android``` into that directory:
<br/>


- ```AndroidManifest.xml file```<br />
- ```libs directory (and content)```<br />
- ```res directory (and content)```<br />

3. In your Unity project, create a folder ```Assets/Scripts```.<br />
   Copy the following file from Scripts directory into that directory:<br />```MobFox.cs```<br /><br />![Unity 
   Project Tree](https://github.com/mobfox/SDK-Plugins/blob/master/Unity/Docs/dir_structure.png)
4. In your Unity project, create a game object called ```MobFoxObject```.<br /> Attach the MobFox script to it.
5. Fill the ```Mob Fox Banner Inventory Hash``` field with your banner inventory hash.
6. Fill the ```Mob Fox Interstitial Inventory Hash``` field with your Interstitial inventory hash.
7. Fill the ```Mob Fox Game Object Name``` field with the name of the game object if you use one other than ```MobFoxObject```.
8. Fill the ```Top, Left``` fields with your location preferences.
9. Fill the ```Width, Height``` fields with your banner size (default 320x50).<br /><br />![Unity MobFox Game Object](https://github.com/mobfox/SDK-Plugins/blob/master/Unity/Docs/img/MobFoxObject.png)
10. Use ```MobFox.ShowMobFoxBanner``` to display a banner ad.
11. Use ```MobFox.HideMobFoxBanner```, ```MobFox.UnhideMobFoxBanner``` to hide / unhide a banner ad.
12. Use ```MobFox.CreateAndShowMobFoxInterstitial``` to display a interstitial ad.
13. To only load the interstitial use ```MobFox.CreateMobFoxInterstitial```.<br />show the interstitial in the ```interstitialReady``` event with the ```MobFox.ShowMobFoxInterstitial``` method.
14. To load a native ad use ```MobFox.ShowMobFoxNative```
15. Find callback functions in MobFox script to handle events:<br />
* banner:
   * bannerReady
   * bannerError
   * bannerClosed
   * bannerClicked
   * bannerFinished
* interstitial:
   * interstitialReady
   * interstitialError
   * interstitialClosed
   * interstitialClicked
   * interstitialFinished
* native:
   * nativeReady (see demo code for how to get the native components from the passed param)
   * nativeError
16. By default, use of location info is disabled. To enable it, you can call ```MobFox.SetUseLocation(true)```.
## Demo app
17. [Unity with MobFox](https://github.com/mobfox/SDK-Plugins/tree/master/Unity/MobFox-Unity-Demo) demo app is available. With Banner, Interstitial and native test ads integrated, its highly recommended to use this as reference.
    
# iOS
This feature lets you develop with unity and use MobFox's SDK.

Run Unity Demo project : https://github.com/mobfox/MobFox-iOS-SDK-Core-Lib/tree/master/Plugins/UnityDemo

Instructions:

1. In your **Unity** project, create a folder ```Assets/Plugin/iOS```.
 Copy to that directory the files ```MobFoxUnityPlugin.h``` , ```MobFoxUnityPlugin.mm``` and ```MobFoxSDKCore.framework``` from  ```SDK-Plugins/Unity/MobFox-Unity-Demo/Assets/Plugins/iOS/```: 

 * ```MobFoxSDKCore.framework```
 * ```MobFoxUnityPlugin.h```
 * ```MobFoxUnityPlugin.mm```
 
2. In your **Unity** project, create a folder ```Assets/Scripts```.
Copy the following file from **Scripts** directory into that directory:<br />```MobFox.cs```<br /><br />![Unity Project Tree](https://github.com/mobfox/SDK-Plugins/blob/master/Unity/Docs/dir_structure.png)
<br />

3. Make sure `AdSupport.framework` and `libz.dylib` are included in your project's frameworks.
4. In your Unity project, create a game object called ```MobFoxObject```.<br /> Attach the MobFox script to it.
5. Fill the ```Mob Fox Banner Inventory Hash``` field with your banner inventory hash.
6. Fill the ```Mob Fox Interstitial Inventory Hash``` field with your Interstitial inventory hash.
7. Fill the ```Mob Fox Game Object Name``` field with the name of the game object if you use one other than ```MobFoxObject```.
8. Fill the ```Top, Left``` fields with your location preferences.
9. Fill the ```Width, Height``` fields with your banner size (default 320x50).<br /><br />![Unity MobFox Game Object](https://github.com/mobfox/SDK-Plugins/blob/master/Unity/Docs/img/MobFoxObject.png)
10. Use ```MobFox.ShowMobFoxBanner``` to display a banner ad.
11. Use ```MobFox.HideMobFoxBanner```, ```MobFox.UnhideMobFoxBanner``` to hide / unhide a banner ad.
12. Use ```MobFox.CreateAndShowMobFoxInterstitial``` to display a interstitial ad.
13. To only load the interstitial use ```MobFox.CreateMobFoxInterstitial```.<br />show the interstitial in the ```interstitialReady``` event with the ```MobFox.ShowMobFoxInterstitial``` method.
14. To load a native ad use ```MobFox.ShowMobFoxNative```
15. Find callback functions in MobFox script to handle events:<br />
* banner:
   * bannerReady
   * bannerError
   * bannerClosed
   * bannerClicked
   * bannerFinished
* interstitial:
   * interstitialReady
   * interstitialError
   * interstitialClosed
   * interstitialClicked
   * interstitialFinished
* native:
   * nativeReady (see demo code for how to get the native components from the passed param)
   * nativeError
16. By default, use of location info is disabled. To enable it, you can call ```MobFox.SetUseLocation(true)```.
## Demo app
17. [Unity with MobFox](https://github.com/mobfox/SDK-Plugins/tree/master/Unity/MobFox-Unity-Demo) demo app is available. With Banner, Interstitial and native test ads integrated, its highly recommended to use this as reference.