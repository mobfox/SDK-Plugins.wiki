# Android

## Run Cordova Demo Project
1. Install Cordova: Follow instructions here: https://cordova.apache.org/docs/en/latest/guide/cli/index.html
2. Copy directory https://github.com/mobfox/SDK-Plugins/tree/master/Cordova/MobFoxCorDemo
4. Go into the CordovaDemo dir in terminal.
5. Execute ```cordova plugin remove com.mobfox.cordova``` to remove previous plugin files.
6. Execute ```cordova plugin add ../Cordova/``` to install the MobFox plugin files.
7. Execute ```cordova run android``` or ```cordova run ios``` to compile and launch the app.
8. To run on an actual device run ```cordova run android --device``` or ```cordova run ios --device```


### Demo Project Implementation Notes

#### index.html
– There are two buttons to open a banner and an interstitial:
```html
<div class="content" align="center"> <div class="card">
<button class="btn btn-block btn-primary" id="show-banner">Show Banner</button>
<button class="btn btn-block btn-positive" id="show-interstitial">Show Interstitial</button> </div>
</div>
```
– There is a line adding the MobFoxPlugin.js:
```html
<script type="text/javascript" src="MobFoxPlugin.js"></script>
```
– There is a line adding the events.js:
```html
<script type="text/javascript" src="js/events.js"></script>
```
#### events.js
* When page is launched, addMobFoxCallbacks() is called to register the
MobFoxPlugin event callbacks:
* When “Show banner” is clicked the script calls:
```MobFoxPlugin.showBanner(<hash-id>, <x>, <y>, <width>, <height>);```
* When “Show interstitial” is clicked the script calls: ```MobFoxPlugin.createInterstitial(<hash-id>);```
* Please note – in the onInterstitialLoaded() callback, you need to call ```MobFoxPlugin.showInterstitial();```

# iOS

## Run Cordova Demo Project
1. Install Cordova: Follow instructions here: https://cordova.apache.org/docs/en/latest/guide/cli/index.html
2. Copy directory https://github.com/mobfox/SDK-Plugins/tree/master/Cordova/MobFoxCorDemo
4. Go into the CordovaDemo dir in terminal.
5. Execute ```cordova plugin remove com.mobfox.cordova``` to remove previous plugin files.
6. Execute ```cordova plugin add ../Cordova/``` to install the MobFox plugin files.
7. Execute ```cordova run android``` or ```cordova run ios``` to compile and launch the app.
8. To run on an actual device run ```cordova run android --device``` or ```cordova run ios --device```


### Demo Project Implementation Notes

#### index.html
– There are two buttons to open a banner and an interstitial:
```html
<div class="content" align="center"> <div class="card">
<button class="btn btn-block btn-primary" id="show-banner">Show Banner</button>
<button class="btn btn-block btn-positive" id="show-interstitial">Show Interstitial</button> </div>
</div>
```
– There is a line adding the MobFoxPlugin.js:
```html
<script type="text/javascript" src="MobFoxPlugin.js"></script>
```
– There is a line adding the events.js:
```html
<script type="text/javascript" src="js/events.js"></script>
```
#### events.js
* When page is launched, addMobFoxCallbacks() is called to register the
MobFoxPlugin event callbacks:
* When “Show banner” is clicked the script calls:
```MobFoxPlugin.showBanner(<hash-id>, <x>, <y>, <width>, <height>);```
* When “Show interstitial” is clicked the script calls: ```MobFoxPlugin.createInterstitial(<hash-id>);```
* Please note – in the onInterstitialLoaded() callback, you need to call ```MobFoxPlugin.showInterstitial();```