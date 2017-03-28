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

1. To hide or unhide a banner - call ```hide_banner() / unhide_banner()```




