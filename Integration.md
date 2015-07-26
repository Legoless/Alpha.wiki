Alpha is easily integrated using CocoaPods.

`pod 'Alpha'`

If you only wish to use specific plugins, you can specify them by:

`pod 'Alpha/<Plugin name>'`

Since plugins do not require automatic integration, when using separate plugins you must add subspec:

`pod 'Alpha/Integration'`