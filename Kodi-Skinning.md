## Introduction
Kodi's skinning system might seem a bit odd at first, but it isn't too bad!

The main files that make `skin.confluencessl` hide the Home screen by default are:

 * `skin.confluencessl/720p/Startup.xml` - the startup file for the skin.
 * `skin.confluencessl/720p/custom_blank.xml` - custom skin that is blank (with the background showing). We want to show this skin on startup so that we don't see the Kodi menu (and it seems to be seamless).

Kodi's skins use XML for window and screen layout, and essentially forms the backbone of the skinning system. As such, XML files are the ones we need to modify!

## Startup Skin

As mentioned before, this is the window/screen that loads (and shows up) on Kodi start. (For us, this is when we boot.)

`Startup.xml` looks like this:

    <?xml version="1.0" encoding="UTF-8"?>
    <window>
    	<defaultcontrol always="true">10</defaultcontrol>
    	<allowoverlay>no</allowoverlay>
    	<controls>
    		<control type="button" id="10">
    			<description>trigger blank window</description>
    			<onfocus>ReplaceWindow(1234)</onfocus>
    			<texturenofocus>-</texturenofocus>
    			<texturefocus>-</texturefocus>
    			<visible>true</visible>
    		</control>
    		<include>CommonBackground</include>
    	</controls>
    </window>

What does it do? Essentially:

 * `<?xml version="1.0" encoding="UTF-8"?>` tells us that this is a XML document.
 * `<window>...</window>` defines a window, or our screen that we get to see.
 * `<defaultcontrol always="true">10</defaultcontrol>` defines the control that gets first focus. (If that doesn't make sense - it basically means that when you open it up, it's the first button that is highlighted.)
 * `<allowoverlay>no</allowoverlay>` disables overlays for this particular screen/window. Overlays are essentially music and video. (**NOTE:** may need to research this a bit more... this might be actual dialogs and such on top)
 * `<controls>...</controls>` defines the controls (and the layout) on the screen/window.
 * `<control type="button" id="10">...</control>` defines a button the screen/window.
   * `<description>trigger blank window</description>` is just a description for the control. Anything goes here.
   * `<onfocus>ReplaceWindow(1234)</onfocus>` defines what happens (code-wise) when the control gets focus.
   * `<texturenofocus>-</texturenofocus>` defines what the button texture (or really, image) should be when it does NOT have focus. Here, nothing is defined, so the button should be invisible.
   * `<texturenofocus>-</texturenofocus>` defines what the button texture (or really, image) should be when it HAS focus. Here, nothing is defined, so the button should be invisible.
   * `<visible>true</visible>` defines whether the button is visible or not. Here, we set it visible.
 * `<include>CommonBackground</include>` defines inclusion for a skin file, CommonBackground, which allows us to show the skin's background on this screen.

Combine all of this together, and we essentially have a screen that runs `ReplaceWindow(1234)` when the screen is shown, using a dirty trick of running code within a button!

## Blank Skin
(TODO: `custom_blank.xml`)