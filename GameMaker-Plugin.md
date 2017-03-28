# For both Android and iOS:

## Installation

1. The  **MobFoxForGameMaker.gmez** is the native extension you need to incorporate in your application. 
   Download it, and save it on your computer. You can also use the “**MobFoxDemo**” demo project as
   an example app to start from.
	
1. To import the extension to your new/existing project, right-click on "**Extensions**" in the left pane
   of GameMaker IDE, and select "**Import extension**", then select the **MobFoxForGameMaker.gmez** file.
   
1. To use the demo project - download the ZIP or clone it, then open it in GameMaker IDE.


## Banner ads

1. To show a banner ad - call ```create_banner("<hash code>",x,y,width,height)```

1. To receive callbacks - create a **SOCIAL** event:

   The event receives 2 parameters - '**type**' and '**data**' (if needed)

   ```
    var type = ds_map_find_value(async_load,"type");

    if (type == "bannerError") {
        // an error occurred - read the 'data' param to get the cause
        var data = ds_map_find_value(async_load,"data");
        show_toast("bannerError: "+data);
    }

    if (type == "bannerReady") {
        // banner loaded successfully
        show_toast("bannerReady");
    }

    if (type == "bannerClosed") {
        show_toast("bannerClosed");
    }

    if (type == "bannerClicked") {
        // banner clicked
        show_toast("bannerClicked");
    }
    if (type == "bannerFinished") {
        // banner finished
        show_toast("bannerFinished");
    }

   ```

1. To hide or unhide a banner - call ```hide_banner()``` or ```unhide_banner()```




## Interstitial ads

1. To show an interstitial ad - call ```create_interstitial("<hash code>")```

1. To receive callbacks - create a **SOCIAL** event:

   The event receives 2 parameters - '**type**' and '**data**' (if needed)

   ```
    var type = ds_map_find_value(async_load,"type");

    if (type == "interstitialError") {
        // an error occurred - read the 'data' param to get the cause
        var data = ds_map_find_value(async_load,"data");
        show_toast("interstitialError: "+data);
    }

    if (type == "interstitialReady") {
        // interstitial loaded successfully
        show_toast("interstitialReady");

        // called to display the loaded interstitial
        show_interstitial();
    }

    if (type == "interstitialClosed") {
        show_toast("interstitialClosed");
    }

    if (type == "interstitialClicked") {
        // interstitial clicked
        show_toast("interstitialClicked");
    }

    if (type == "interstitialFinished") {
        // interstitial finished
        show_toast("interstitialFinished");
    }

    if (type == "interstitialShown") {
        show_toast("interstitialShown");
    }

   ```






## Location

1. To enable/disable use of location info for ads - call ```set_use_location(1/0)```


