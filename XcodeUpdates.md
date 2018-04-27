Every once in a while, Apple upgrades Xcode and "breaks" XcodeColors. Here's how to fix it.

FIRST: Check to see if you have the **latest version** of the XcodeColors project. Perhaps this has already been fixed. See the [commit logs](https://github.com/robbiehanson/XcodeColors/commits/master).

If there's a commit that fixes the problem, then just grab the latest version of the code, and follow the **installation instructions** in the [Readme](https://github.com/robbiehanson/XcodeColors/blob/master/README.markdown) again.

No luck on existing commits? Fear not! This is an **easy fix**.

***

Here's why it breaks:

XcodeColors is a plugin for Xcode. And plugins have to specify which versions of Xcode they support. This is done by having the plugin specify the supported versions in its Info.plist file. But it's not as easy as specifying version numbers. (That would be too easy, right?) So instead, each major version of Xcode is assigned a UUID. And plugins have to reference the UUID in their "list of supported versions".

Here's what it looks like:

<a href="http://www.flickr.com/photos/100714763@N06/12330754703/" title="XcodeUpdates 1 by robbiehanson, on Flickr"><img src="http://farm4.staticflickr.com/3746/12330754703_d02a7f6885_c.jpg" width="800" height="534" alt="XcodeUpdates 1"></a>

***
#### The easy way

The XcodeColors project comes with a script that will automatically add the Xcode UUID (for the version of Xcode you have installed) to the Info.plist. All you have to do is run it (via command line):

```
$ ./update_compat.sh 
```

***
#### The manual way

The screenshot above includes support for Xcode 4 & 5.0.X.

But it does NOT include support for **Xcode 5.1 Beta 5**! Gasp! Let's fix it.

Just open your Finder, and navigate to the shiny new version of Xcode. Then right-click, and select "Show Package Contents"

<a href="http://www.flickr.com/photos/100714763@N06/12331051424/" title="XcodeUpdates 2 by robbiehanson, on Flickr"><img src="http://farm4.staticflickr.com/3815/12331051424_b54d73720d_c.jpg" width="800" height="527" alt="XcodeUpdates 2"></a>

Then navigate to Xcode's Info.plist file.

<a href="http://www.flickr.com/photos/100714763@N06/12330610775/" title="XcodeUpdates 3 by robbiehanson, on Flickr"><img src="http://farm8.staticflickr.com/7343/12330610775_4e25a734b9_c.jpg" width="800" height="474" alt="XcodeUpdates 3"></a>

Open the Info.plist file, and find the value for **DVTPlugInCompatibilityUUID**.

<a href="http://www.flickr.com/photos/100714763@N06/12330610575/" title="XcodeUpdates 4 by robbiehanson, on Flickr"><img src="http://farm8.staticflickr.com/7410/12330610575_782bf99b18_c.jpg" width="800" height="753" alt="XcodeUpdates 4"></a>

It will be some long UUID. In the picture above, this value is **640F884E-CE55-4B40-87C0-8869546CAB7A**. Copy whatever the UUID value is from the Info.plist file.

>  An alternative way to get this UUID is via the Terminal, using a command similar to this:<br/>
>    defaults read /Applications/Xcode.app/Contents/Info DVTPlugInCompatibilityUUID

Now open the XcodeColors project, and paste this new UUID value into the Info.plist value as a **new array item** under **DVTPlugInCompatibilityUUIDs**.

<a href="http://www.flickr.com/photos/100714763@N06/12330610855/" title="XcodeUpdates 5 by robbiehanson, on Flickr"><img src="http://farm8.staticflickr.com/7439/12330610855_7e7b4b9e35_c.jpg" width="800" height="534" alt="XcodeUpdates 5"></a>

We're just about done!

Now **build the XcodeColors** project.<br/>
When you do this, the Xcode plugin is automatically copied to the proper location.<br/>
This is done via the build settings. You can validate the plugin was copied to:

  - ~/Library/Application Support/Developer/Shared/Xcode/Plug-ins/XcodeColors.xcplugin

Now completely **Quit Xcode**.<br/>
(You need to quit so Xcode can reload the new version of the plugin that was installed.)

Re-Launch Xcode, and re-open the XcodeColors project.<br/>
Now run the TestXcodeColors target.<br/>
This will test your installation, and you should see colors in your Xcode console.<br/>

***

Are you one of the first developers to add the UUID for the latest version of Xcode?

Send us a **pull-request** on GitHub and give back to the community. (You'll feel all warm and tingly inside!)