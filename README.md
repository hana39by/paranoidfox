<div align="center">

# ParanoidFox

The Privacy First Firefox Profile

![Firefox](https://img.shields.io/badge/Browser-Firefox-777777?style=flat-square&logo=firefoxbrowser&logoColor=white)
![Open Source](https://img.shields.io/badge/Open--Source-Yes-555555?style=flat-square&logo=github&logoColor=white)

</div>

---

## About

You data is being harvested at an alarming rate, from your Internet Service Provider, your Operating System, the Websites you browse.

We have the basic human right to privacy, yet the moment we boot up our computer or turn on our smartphone, it is assumed by the government, companies, even the hardware itself that we do not care about being tracked.

This can lead into the slippery slope of even if you do nothing wrong, you eventually might, and when you do there is a whole file of likes / dislikes, opinions, and lifestyle choices, that while not illegal now, might change.

Even more so, you would not give your passwords, you browser history, your deepest secrets to family or friends all of the time. Yet when online we tend to forget that everyone we see or not see are complete strangers, they can be anyone.

**ParanoidFox** is an attempt to take back some if not all of that control designed to minimize telemetry, reduce tracking, limit unnecessary network activity, and give users greater control over their browsing environment. Consider **ParanoidFox** as the starting point, not the destination.  

## Features

### Annoyances
- **Disabled Firefox intro tabs on first start**  
  Disables the first run tabs advertising the latest Firefox features.
- **Disabled new tab page intro**  
  Disables the intro to the new tab page on the first run.
- **Disabled Pocket Reading List**  
  Disables the Pocket Reading List by default.
- **Disabled sponsored top sites**  
  Disables [sponsored top sites](https://support.mozilla.org/en-US/kb/sponsor-privacy) introduced in Firefox 83 which are sponsored ads displayed as suggestions in the URL bar.
- **Disabled `about:config` warning**  
  Skips the warning prompt when opening `about:config`.
- **Disabled URL trimming in the navigation bar**  
  Shows full URLs instead of hiding the `http://` prefix and trailing `/` slash.
- **Disabled default browser check**  
  Prevents Firefox from checking if it is set as your default browser on startup.
- **Disabled profile reset prompt**  
  Stops Firefox from asking to reset your profile if the browser hasn't been used in a while (see [Bug #955950](https://bugzilla.mozilla.org/show_bug.cgi?id=955950)).
- **Disabled Heartbeat user ratings**  
  Disables [Heartbeat](https://wiki.mozilla.org/Firefox/Shield/Heartbeat) user ratings introduced in Firefox 37 which ask users from time to time about their experience with Firefox.
- **Empty new tab page**  
  Provides a clean, minimal new tab page.
- **Disabled `<video>` autoplay**  
  Prevents `<video>` elements from playing automatically. *(Note: On some video sites, you may need to click pause and play again to start playback.)*

### Browser Features
- **Disabled Telemetry**  
  Disables the [telemetry feature](https://support.mozilla.org/en-US/kb/manage-firefox-data-collection-privacy-settings) which sends data about the performance and responsiveness of Firefox to Mozilla.
- **Disabled Health Report**  
  Disables sending [Firefox health reports](https://support.mozilla.org/en-US/kb/technical-and-interaction-data) to Mozilla.
- **Disabled Shield Studies**  
  Disables [Mozilla shield studies](https://wiki.mozilla.org/index.php?title=Firefox/Shield&oldid=1208362) which is a feature which allows Mozilla to remotely install experimental Add-ons.
- **Disabled Experiments**  
  Disables [Telemetry Experiments](https://wiki.mozilla.org/Telemetry/Experiments) which is a feature that allows Firefox to automatically download and run specially-designed restartless Add-ons based on certain conditions.
- **Disabled Crash Reports**  
  Disables [crash reports](https://support.mozilla.org/en-US/kb/crash-report) which may contain data that identifies you or is otherwise sensitive to you.
- **Opt out from metadata updates**  
  Prevents Firefox from sending data about installed Add-ons as [metadata updates](https://blog.mozilla.org/addons/how-to-opt-out-of-add-on-metadata-updates/) which is used by Mozilla to recommend you other Add-ons.
- **Disabled Google Safe Browsing**  
  Google Safe Browsing can detect phishing and malware but one might not want to rely on a URL list provided by Google.
- **Disabled Malware Scan**  
  The malware scan sends a unique identifier for each downloaded file to Google.
- **Disabled DNS over HTTPS**  
  DNS over HTTPS (DoH), aka. [Trusted Recursive Resolver (TRR)](https://wiki.mozilla.org/Trusted_Recursive_Resolver), uses a server run by Cloudflare to resolve hostnames, even when the system uses another (normal) DNS server. This disables it and sets the mode to explicit opt-out.
- **Disabled preloading of the new tab page**  
  Prevents Firefox from preloading the new tab page (with website thumbnails) in the background before it is even opened.
- **Disabled `about:addons` Get Add-ons panel**  
  Disable the start page which recommends Add-ons uses Google Analytics.
- **Disabled check for captive portal**  
  Prevents Firefox from checking for the presence of a captive portal on every startup because this involves [traffic to Akamai](https://support.mozilla.org/en-US/questions/1169302).
- **Disabled playback of DRM-controlled HTML5 content**  
  Automatically downloads the Widevine Content Decryption Module provided by Google Inc.  
  [Details](https://support.mozilla.org/en-US/kb/enable-drm#w_opt-out-of-cdm-playback-uninstall-cdms-and-stop-all-cdm-downloads)
- **Disabled the Widevine Content Decryption Module provided by Google Inc.**  
  Used for the playback of DRM-controlled HTML5 content.  
  [Details](https://support.mozilla.org/en-US/kb/enable-drm#w_disable-the-google-widevine-cdm-without-uninstalling)
- **Disabled access to device sensor data**  
  Disallow websites to access sensor data (ambient light, motion, device orientation and proximity data).
- **Disabled Firefox Suggest**  
  Disables the [Firefox Suggest](https://support.mozilla.org/en-US/kb/firefox-suggest) feature which allows Mozilla to provide search suggestions in the US, which uses your city location and search keywords to send suggestions, also used to serve advertisements.
- **Disabled JavaScript in PDF Viewer**  
  Disables executing of JavaScript in the PDF form viewer. It is possible that some PDFs are not rendered correctly due to missing functions.

### Privacy
- **Disabled Privacy-Preserving Attribution**  
  Disables the misleadingly named [Privacy-Preserving Attribution](https://support.mozilla.org/en-US/kb/privacy-preserving-attribution), a tracking technique introduced in Firefox 128 in which the browser sends attribution data about ad views to advertisers.
- **Block Cookies**  
  Blocks all cookies. Many sites will not work without cookies.
- **Block Referer**  
  Always disables referer - Firefox tells a website, from which site you're coming (the so called [referer](https://kb.mozillazine.org/Network.http.sendRefererHeader)). You can find more detailed settings in this [ghacks article](https://www.ghacks.net/2015/01/22/improve-online-privacy-by-controlling-referrer-information/).
- **Disabled DOM storage**  
  Disables DOM storage, which enables so called "supercookies". Some modern sites will not work (i.e. missing "save" functions).
- **Disabled the Offline Cache**  
  Websites can store up to 500 MB of data in an [offline cache](https://kb.mozillazine.org/Browser.cache.offline.enable), to be able to run even when there is no working internet connection. This could possibly be used to store a user ID.
- **Session Store Privacy**  
  Never stores extra session data like contents of forms, scrollbar positions, cookies, and POST data.
- **Disabled Link prefetching**  
  Stops Firefox from prefetching the next site on some links and hence prevents the site being loaded even when you never click.
- **Disabled Speculative Website Loading**  
  In some situations Firefox already starts loading web pages when the mouse pointer is over a link, i.e. before you actually click. This is to speed up the loading of web pages by a few milliseconds.
- **Use a private container for new tab page thumbnails**  
  Loads the pages displayed on the new tab page in a private container when creating thumbnails.
- **Disabled WebGL**  
  Disables the WebGL function, to prevent fingerprinting with WebGL. Another issue is, that websites can [(ab)use the full power of the graphics card](https://isc.sans.edu/diary/Time+to+disable+WebGL/10867). WebGL is part of some fingerprinting scripts used in the wild. Some interactive websites will not work, which are mostly games.
- **Disabled WebRTC**  
  Disables the WebRTC function, which gives away your local IPs. Some Add-ons like uBlock Origin provide settings to prevent WebRTC from exposing local IPs without disabling WebRTC. This can break Google Meet camera or microphone access.
- **Disabled the clipboard events**  
  Disables that websites can get notifications if you copy, paste, or cut something from a web page which lets them know which part of the page had been selected. This can break pasting copied images.
- **Disabled Search Suggestions**  
  Firefox suggests search terms in the search field. This will send everything typed or pasted in the search field to the chosen search engine, even when you did not press enter. Disabling Search Suggestions prevents Firefox from doing so.
- **Disabled Search Keyword**  
  When you mistype some URL, Firefox starts a search even from URL bar. This feature is useful for quick searching, but may harm your privacy, when it's unintended.
- **Disabled Fixup URLs**  
  When you type "something" in the URL bar and press enter, Firefox tries "something.com", if Fixup URLs is enabled.

### Website Tracking
- **Enable Do-Not-Track (DNT)**  
  With the Do-Not-Track feature, you tell websites, that you do not want to be tracked. Most websites ignore this, so you need other privacy options as well, but some privacy-friendly web analytics tools honor it and store less data. Firefox sends the DNT header by default only in private mode, so enabling it adds a bit to the browser fingerprint and sites may assume that you're using private mode.
- **Enable Global Privacy Control (GPC)**  
  Similar to Do-Not-Track, [Global Privacy Control](https://globalprivacycontrol.org/) is a way to tell websites that you do not want to be tracked. Like DNT, it only helps if sites implement it, and it adds a bit to the browser fingerprint, but in some countries it may carry more legal weight than Do-Not-Track.
- **Enable Mozilla Tracking Protection**  
  Firefox has a built-in [tracking protection](https://wiki.mozilla.org/Security/Tracking_protection), which blocks a list of known tracking sites.
- **Enable first party isolation**  
  FPI works by separating cookies on a per-domain basis. In this way tracking networks won't be able to locate the same cookie on different sites. Note that this might break third-party logins.
- **Disable Browser Pings**  
  Prevents Firefox from sending ["ping" requests](https://kb.mozillazine.org/Browser.send_pings), when a website requests to be informed when a user clicks on a link.
- **Disable TLS Session Identifiers**  
  Disables TLS which allows for session identifiers, which speed up the session resumption when a connection was lost. These identifiers can be [used for tracking](https://youbroketheinternet.org/trackedanyway).
- **Disable Beacons**  
  Disables the [Beacon](https://w3c.github.io/beacon/) feature which allows websites to send tracking data after you left the website.
- **Disable the Battery API**  
  Prevents Firefox from allowing websites to read the charge level of the battery which is used for fingerprinting.
- **Disable Media Device Queries**  
  Prevents websites from accessing [information about webcam and microphone](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/enumerateDevices) (possible fingerprinting).
- **Disable form autofill**  
  Disables automatic form filling until you click on the field. Automatically filled form fields are [used for fingerprinting](https://blog.citp.princeton.edu/2017/12/27/no-boundaries-for-user-identities-web-trackers-exploit-browser-login-managers/).
- **Disable webaudio API**
  Disables webaudio API to prevent browser fingerprinting. See [Mozilla Bug #1288359](https://bugzilla.mozilla.org/show_bug.cgi?id=1288359). This can break web apps, like Discord and Element, which rely on the API.
- **Disable Video Statistics**  
  Prevents websites from measuring video performance (possible fingerprinting). [See Mozilla Bug 654550](https://bugzilla.mozilla.org/show_bug.cgi?id=654550).
- **Enable Query Parameter stripping**  
  Firefox 102 introduced query parameter stripping like `utm_source`. Enabled by default with Strict Enhanced Tracking Protection.

### Security
- **Disable Automatic Updates**  
  Updates are no longer installed automatically. You will still be notified when an update is available and can install it. Avoids getting a new (maybe Add-on incompatible) version.
- **Disable searching for updates**  
  Disables searching for updates. This only works with the enterprise policy download.
- **Disable extension blocklist from Mozilla**  
  The [extension blocklist](https://blocked.cdn.mozilla.net/) is used by Mozilla to deactivate individual Add-ons in the browser, but as a side effect it gives Mozilla the ultimate control to disable any extension. Caution: When you disable the blocklist, you may keep using known malware Add-ons.
- **Enable HTTPS only mode**  
  Allows connections only to sites that use the HTTPS protocol.
- **Show Punycode**  
  This helps to protect against possible character spoofing.

### Add-ons
- **[CanvasBlocker](https://addons.mozilla.org/en-US/firefox/addon/canvasblocker/) Extension**  
  Blocks the JS-API for the `<canvas>` element to prevent [Canvas-Fingerprinting](https://en.wikipedia.org/wiki/Canvas_fingerprinting).
- **[Privacy Badger](https://addons.mozilla.org/en-US/firefox/addon/privacy-badger17/) Extension**  
  The Privacy Badger Add-on automatically detects trackers and blocks them. You can manually block and unblock URLs as well.
- **[uBlock Origin](https://addons.mozilla.org/en-US/firefox/addon/ublock-origin/) Extension**  
  Efficient blocker, which does not only block ads, but also supports Anti-Tracking and Anti-Malware Blocklists.
- **[Cookie AutoDelete](https://addons.mozilla.org/en-US/firefox/addon/cookie-autodelete/) Extension**  
  The extension allows you to automatically delete the cookies of a site when you close the tab.
- **[uMatrix](https://addons.mozilla.org/en-US/firefox/addon/umatrix/) Extension**  
  A content blocker for advanced users, which blocks requests to third party domains. Big privacy gain, but you will need to configure exception rules for many sites.
- **[Decentraleyes](https://decentraleyes.org/) Extension**  
  Emulates Content Delivery Networks locally by intercepting requests, finding the required resource, and injecting it into the environment.
- **[ClearURLs](https://gitlab.com/ClearURLs/ClearUrls) Extension**  
  This Add-on will automatically remove tracking elements from URLs to help protect your privacy when browsing through the Internet.
- **[Temporary Containers](https://addons.mozilla.org/en-US/firefox/addon/temporary-containers/) Extension**  
  Allows you to open tabs, websites, and links in automatically managed disposable containers.
- **[Firefox Multi-Account Containers](https://addons.mozilla.org/en-US/firefox/addon/multi-account-containers/) Extension**  
  Allows you to create containers for specific websites.
- **Explicitly Disable Greasemonkey User Tracking**  
  Greasemonkey has a (currently opt-in) function to submit user stats. This explicitly disables it, in case that it will become opt-out in the future.

### Enterprise Policies
- **Disabled PDF viewer**  
  *(enterprise policy download only)*
- **Disabled Firefox Accounts**  
  Disable features related to Firefox Accounts.  
  *(enterprise policy download only)*
- **Disabled form and search history**  
  *(enterprise policy download only)*
- **Show the Menu Bar by default**  
  Display the menu bar by default instead of only when the Alt key is pressed.  
  *(enterprise policy download only)*
- **Show the bookmarks toolbar by default**  
  *(enterprise policy download only)*
- **Disabled the new tab page**  
  *(enterprise policy download only)*
- **Disable system Add-on update**  
  Disables installation and updating of system Add-ons by Firefox.  
  *(enterprise policy download only)*

## Installation
- **Add a new Firefox profile**
  
  ```bash
  firefox -no-remote -ProfileManager
  ```
  
- **Create a new profile**
- **Start Firefox**
- **On a new tab page enter `about:support` into the URL bar and press enter**
- **Open the Profile Directory by clicking the Open Directory button**
- **Quit Firefox**
- **Delete everything from the Profile Directory**
- **Copy the [profile](./profile/) folder into the directory**
  
  *Optional: Copy the [enterprise_policy](./enterprise_policy/) folder into the Firefox installation Directory*
- **Start Firefox again**
  
  ```bash
  firefox -no-remote -P profilename
  ```
  
- **Open the addon manager and update the extensions**
