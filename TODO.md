### Platform support

* Android

    Although Java objects can be injected into Android WebView by using [addJavascriptInterface](http://developer.android.com/reference/android/webkit/WebView.html#addJavascriptInterface(java.lang.Object,%20java.lang.String)) method, it has no support for passing complex objects to native by reference.

* OS X

    This should be easy.

### Compelling features

* [Node.js module API](https://nodejs.org/docs/latest-v0.12.x/api/modules.html)

    This needs to implement synchronized JS to native invocation.

    Based on the module API, we could further bring [more node.js API](https://nodejs.org/docs/latest-v0.12.x/api/) support. This means, XWebView can do what [nw.js](http://nwjs.io)(or [electron](http://electron.atom.io)) does on desktop. That’s a big deal.

* Plugin can own a view

    XWebView should control the rendering and layout properly (scrolling and zooming with web page). This means, XWebView can do what NPAPI plugin does on desktop.

### Plugin gallery

* [Core Cordova plugins API](https://cordova.apache.org/docs/en/5.1.1/cordova_plugins_pluginapis.md.html#Plugin%20APIs) implementation in XWebView plugin

    To prove that XWebView can do what Cordova does.

* Wrapper plugins for some [iOS frameworks](https://developer.apple.com/library/ios/documentation/Miscellaneous/Conceptual/iPhoneOSTechOverview/iPhoneOSFrameworks/iPhoneOSFrameworks.html), e.g. AddressBook,CloudKit, GameController.
* [WebRTC](http://www.w3.org/TR/webrtc/) or any other HTML5 feature missing in WKWebView.

### WebApp composer

* XWebShell, a shell for Web app based on XWebView
* A tool can bundle XWebApp, plugins and Web asset into IPA package.

### Misc

* [Home page](http://www.xwebview.org)
* Documentation
* Samples