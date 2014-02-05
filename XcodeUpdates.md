Every once in a while, Apple upgrades Xcode and "breaks" XcodeColors. Fear not! This is an **easy fix**.

***

Here's why it breaks:

XcodeColors is a plugin for Xcode. And plugins have to specify which versions of Xcode they support. This is done by having the plugin specify the supported versions in its Info.plist file. But it's not as easy as specifying version numbers. (That would be too easy, right?) So instead, each major version of Xcode is assigned a UUID. And plugins have to reference the UUID in their "list of supported versions".

Here's what it looks like:

<a href="http://www.flickr.com/photos/100714763@N06/12330754703/" title="XcodeUpdates 1 by robbiehanson, on Flickr"><img src="http://farm4.staticflickr.com/3746/12330754703_d02a7f6885_c.jpg" width="800" height="534" alt="XcodeUpdates 1"></a>