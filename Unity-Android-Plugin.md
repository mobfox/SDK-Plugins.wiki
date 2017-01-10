## Installation
1. Download ```MobFoxUnityPluginDistributables.zip``` and Extract it’s content into a temporary directory.
1. In your Unity project, create folder ```Assets/Plugin/Android```.<br />
Copy the following from ```Plugins/Android``` into that directory:<br />
```AndroidManifest.xml file```<br />
```libs directory (and content)```<br />
```res directory (and content)```
1. In your Unity project, create a folder ```Assets/Scripts```.<br />
Copy the following file from Scripts directory into that directory:
```
MobFox.cs
```
1. In your Unity project, create a game object called ```MobFoxObject```.<br /> Attach the MobFox script to it.
1. Fill the ```Mob Fox Banner Inventory Hash``` field with your banner inventory hash.
1. Fill the ```Mob Fox Interstitial Inventory Hash``` field with your Interstitial inventory hash.
1. Fill the ```Mob Fox Game Object Name``` field with the name of the game object if you use one other than ```MobFoxObject```.
1. Use ```MobFox.ShowMobFoxBanner``` to display a banner ad.
1. Use ```MobFox.ShowMobFoxSmartBanner``` to display a smart banner (full width, height 50 / 90).
1. Use ```MobFox.CreateAndShowMobFoxInterstitial``` to display a interstitial ad.
1. To only load the interstitial use ```MobFox.CreateMobFoxInterstitial```.<br />show the interstitial in the ```interstitialReady``` event with the ```MobFox.ShowMobFoxInterstitial``` method.
1. Find callback functions in MobFox script to handle events:<br />
```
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
```

    Inside the MobFox script you can find the callback functions you can use to handle events related to the
    banner ads (bannerReady, bannerError, bannerClosed, bannerClicked, bannerFinished) or interstitial
    ads (interstitialReady, interstitialError, interstitialClosed, interstitialClicked, interstitialFinished).

    You can also change the location and dimensions of banner ads by altering the parameters passed
    in ShowMobFoxBanner_iPhone or ShowMobFoxBanner_Android (0, 0, 320, 50) are the default.

    By default, use of location info is disabled. To enable it, you can call MobFox.SetUseLocation(true).
