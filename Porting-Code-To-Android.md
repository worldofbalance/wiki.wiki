# Introduction 

In this paper I will try to explain how we should implement 2D Graphics UI in Unity to be able to port the code easily to Android devices. We should definitely replace code based UI with 2D graphics UI made from within Unity. There are many reasons for doing so:

* Code base will become much smaller
* Code will be much more prone to changes
* Dealing with multiple screen resolutions will become much easier
* Decoupling the code from UI is the way Android is built (xml layouts)
* …

So, for example, instead of making Buttons from code we should make the from Unity:
Right click in Hierarchy -> UI -> Button

This way we would be making canvas and placing button on the canvas. 

# Using anchors to adapt to different aspect ratios

UI elements are by default anchored to the center of the parent rectangle. This means that they keep a constant offset from the center.

If the resolution is changed to a landscape aspect ratio with this setup, the buttons may not even be inside the rectangle of the screen anymore.

![Multi resolution center](http://i.imgur.com/uaooXjc.png)

One way to keep the buttons inside the screen is to change the layout such that the locations of the buttons are tied to their respective corners of the screen. The anchors of the top left button can be set to the upper left corner using the Anchors Preset drop down in the Inspector, or by dragging the triangular anchor handles in the Scene View. It’s best to do this while the current screen resolution set in the Game View is the one the layout is initially designed for, where the button placement looks correct. Similarly, the anchors for the lower left and lower right buttons can be set to the lower left corner and lower right corner, respectively.

Once the buttons have been anchored to their respective corners, they stick to them when changing the resolution to a different aspect ratio.

![MultiResCorners](http://i.imgur.com/SGR4udF.png)

When the screen size is changed to a larger or smaller resolution, the buttons will also remain anchored to their respective corners. However, since they keep their original size as specified in pixels, they may take up a larger or smaller proportion of the screen. This may or may not be desirable, depending on how you would like your layout to behave on screens of different resolutions.

![MultiResSizeChange](http://i.imgur.com/Iv3x4h1.png)

On lower-density screens the buttons shouldn’t appear larger than on the high-density screens - they should instead appear with the same size.

This means that the buttons should become smaller by the same percentage as the screen is smaller. In other words, the scale of the buttons should follow the screen size. This is where the Canvas Scaler component can help.

# Scaling with Screen Size

The Canvas Scaler component can be added to a root Canvas - a Game Object with a Canvas component on it, which all the UI elements are children of. It is also added by default when creating a new Canvas through the GameObject menu.

In the Canvas Scaler component, you can set its UI Scale Mode to Scale With Screen Size. With this scale mode you can specify a resolution to use as reference. If the current screen resolution is smaller or larger than this reference resolution, the scale factor of the Canvas is set accordingly, so all the UI elements are scaled up or down together with the screen resolution.

![MultiResReference](http://i.imgur.com/11fU3cU.png)

More details:
[HOWTO-UIMultiResolution (Unity docs)](http://docs.unity3d.com/Manual/HOWTO-UIMultiResolution.html)

Very useful video on how to build a good UI modal window (take a look at first 10-15 min if you have problems with following the previous instructions).
[Making Modal Window (Unity docs)](https://unity3d.com/learn/tutorials/modules/intermediate/live-training-archive/modal-window?playlist=17111)

# Building the APK

One problem I faced after building the .apk was blue screen. So, after building the game and installing .apk on my phone or the emulator I was able to see just the blue screen. It turns out that local (client) database was making some problems on android. I don't know what is stored locally in the app, but local storage path should be changed (it is not the same path for mobile and desktop) otherwise only the blue screen shows up. So, in order to fix this problem you should go to Game.cs class “Awake method” and comment out (for now) line: SpeciesTable.Initialize(); 
I think that only the Convergence game is using local database, so all other code should work fine even with this line commented out. 

As for Convergence team I recommend them to try using Application.persistentDataPath instead of Application.dataPath in SpeciesTable.cs Initialize method. I have not tested this, so sorry for misleading if I am wrong.

http://forum.unity3d.com/threads/unity-3d-android-sqlite-examples.114660/

# Android related tools

I recommend that we use some of the free plugins for calling Android native functions. This is one of them: 
[Android Native Plugin](https://www.assetstore.unity3d.com/en/#!/content/47734)
Android Native is a set of nice and clean Android library that you can easily call from Unity script for more interactive with user. We hope our tool will make your game be more productive. 

1. Show Toast message
2. Send local notification
3. Check internet connectivity
4. Check wifi connectivity
5. Check mobile connectivity

We will definitely need something like this (if someone finds better free plugin, that would be great), because we need to monitor connectivity and act accordingly. When no internet connection to display messages, get data from local database, if we need to post data, we should keep data locally and try to post when connection is established again… 

Thanks to Rupal for pointed out some of the very useful links, so please take a look.
* All topics under the Mobile developer checklist: [MobileDeveloperChecklist](http://docs.unity3d.com/Manual/MobileDeveloperChecklist.html )
* Reducing the file size: [ReducingFilesize](http://docs.unity3d.com/Manual/ReducingFilesize.html)

For testing .apk on various devices I would recommend installing emulator:

[Genymotion](https://www.genymotion.com/)

You can make a good collection of virtual devices with various resolutions, aspect ratios and pixel densities. This way testing would be done much better, so there are no surprises when application goes live (or at least there will be less surprises).


