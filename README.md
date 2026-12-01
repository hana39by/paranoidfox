<div align="center">

# ParanoidFox

Privacy First Firefox Profile

![Firefox](https://img.shields.io/badge/Browser-Firefox-777777?style=flat-square&logo=firefoxbrowser&logoColor=white)
![Open Source](https://img.shields.io/badge/Open--Source-Yes-555555?style=flat-square&logo=github&logoColor=white)

![Privacy](https://img.shields.io/badge/Privacy-555555?style=flat-square)ㅤㅤ ![Security](https://img.shields.io/badge/Security-555555?style=flat-square)

</div>

---

## Features

### Annoyances

- **Disabled Firefox intro tabs on first start**  
  Disables the first run tabs advertising the latest Firefox features.
- **Disabled new tab page intro**  
  Disables the intro to the New Tab Page on the first run.
- **Disabled Pocket Reading list**  
  Disables the Pocket Reading list by default.
- **Disabled sponsored top sites**  
  Disables [sponsored top sites](https://support.Mozilla.org/en-US/kb/sponsor-privacy) introduced in Firefox 83 which are sponsored ads displayed as suggestions in the URL bar.
- **Disabled `about:config` warning**  
  Skips the warning prompt when opening `about:config`.
- **Disabled URL trimming in the navigation bar**  
  Shows full URLs instead of hiding the `http://` prefix and trailing `/` slash.
- **Disabled default browser check**  
  Prevents Firefox from checking if it is set as your default browser on startup.
- **Disabled profile reset prompt**  
  Stops Firefox from asking to reset your profile if the browser hasn't been used in a while (see [Bug #955950](https://bugzilla.Mozilla.org/show_bug.cgi?id=955950)).
- **Disabled Heartbeat user ratings**  
  Disables [Heartbeat](https://wiki.Mozilla.org/Firefox/Shield/Heartbeat) user ratings introduced in Firefox 37 which ask users from time to time about their experience with Firefox.
- **Empty new tab page**  
  Provides a clean, minimal new tab page.
- **Disabled `<video>` autoplay**  
  Prevents `<video>` elements from playing automatically. *(Note: On some video sites, you may need to click pause and play again to start playback.)*

### Browser Features

- **Disabled Telemetry**   
  Disables the telemetry feature which sends data about the performance and responsiveness of Firefox to Mozilla.
- **Disabled Health Report**  
  Disables sending Firefox health reports to Mozilla.
- **Disabled Shield Studies**  
  Disables Mozilla shield studies which is a feature which allows Mozilla to remotely install experimental Add-ons.
- **Disabled Experiments**  
  Disables Telemetry Experiments which is a feature that allows Firefox to automatically download and run specially-designed restart less Add-ons based on certain conditions.
- **Disabled Crash Reports**  
  Disables crash reports which may contain data that identifies you or is otherwise sensitive to you.
- **Opt out from metadata updates**  
  Prevents Firefox from sending data about installed Add-ons as metadata updates which is used by Mozilla to recommend you other Add-ons.
- **Disabled Google safe browsing**  
  Google safe browsing can detect phishing and malware but one might not want to rely on a URL list provided by Google.
- **Disabled Malware Scan**  
  The malware scan sends an unique identifier for each downloaded file to Google.
- **Disabled DNS over HTTPS**  
  DNS over HTTP (DoH), aka. Trusted Recursive Resolver (TRR), uses a server run by Cloudflare to resolve Hostnames, even when the system uses another (normal) DNS server. This disables it and sets the mode to explicit opt-out.
- **Disabled preloading of the New Tab page**  
  Prevents Firefox from preloading the new tab page (with website thumbnails) in the background before it is even opened.
- **Disabled `about:Add-ons` Get Add-ons panel**  
  Disable the start page which recommends Add-ons uses google analytics.
- **Disabled check for captive portal**  
  Prevents Firefox from checking for the presence of a captive portal on every startup because this involves traffic to Akamai.
- **Disabled playback of DRM-controlled HTML5 content**  
  Automatically downloads the Widevine Content Decryption Module provided by Google Inc. Details
- **Disabled the Widewine Content Decryption Module provided by Google Inc.**  
  Used for the playback of DRM-controlled HTML5 content. Details
- **Disabled Access to device sensor data**  
  Disallow websites to access sensor data (ambient light, motion, device orientation and proximity data).
- **Disabled Firefox suggest**  
  Disables the Firefox Suggest feature which allows Mozilla to provide search suggestions in the US, which uses your city location and search keywords to send suggestions, also used to serve advertisements.
- **Disabled Javascript in PDF Viewer**  
  Disables executing of JavaScript in the PDF form viewer. It is possible that some PDFs are not rendered correctly due to missing functions.

### Privacy

- **Disabled Privacy Preserving Attribution**  
  Disables the misleadingly named Privacy-Preserving Attribution, a tracking technique introduced in Firefox 128 in which the browser sends attribution data about ad views to advertisers.
- **Block Cookies**  
  Blocks all Cookies, Many sites will not work without cookies.
- **Block Referer**  
  Always disables referer - Firefox tells a website, from which site your're coming (the so called referer). You can find more detailed settings in this ghacks article.
- **Disabled DOM storage**  
  Disables DOM storage, which enables so called "supercookies". Some modern sites will not work (i.e. missing "save" functions).
- **Disabled IndexedDB (breaks things)**  
  IndexedDB is a way, websites can store structured data. This can be abused for tracking, too. Disabling causes problems when sites depend on it like Tweetdeck or Reddit and extensions that use it to store their data. 
- **Disabled the Offline Cache**  
  Websites can store up to 500 MB of data in an offline cache, to be able to run even when there is no working internet connection. This could possibly be used to store an User ID.
- **Session Store Privacy**  
  Never stores extra session data like contents of forms, scrollbar positions, cookies, and POST data.
- **Disabled Link pre fetching**  
  Stops Firefox from pre fetching the next site on some links and hence prevents the site being loaded even when you never click.
- **Disabled Speculative Website Loading**  
  In some situations Firefox already starts loading web pages when the mouse pointer is over a link, i. e. before you actually click. This is to speed up the loading of web pages by a few milliseconds.
- **Use a private container for new tab page thumbnails**  
  Loads the pages displayed on the new tab page in a private container when creating thumbnails.
- **Disabled WebGL**  
  Disables the WebGL function, to prevent fingerprinting with WebGL. Another issue is, that websites can (ab)use the full power of the graphics card. WebGL is part of some fingerprinting scripts used in the wild. Some interactive websites will not work, which are mostly games.
- **Disabled WebRTC**  
  Disables the WebRTC function, which gives away your local ips. Some Add-ons like uBlock origin provide settings to prevent WebRTC from exposing local ips without disabling WebRTC. This can break google meet camera or microphone access.
- **Disabled the clipboard events**  
  Disables that websites can get notifications if you copy, paste, or cut something from a web page which lets them know which part of the page had been selected. This can break pasting copied images.
- **Disabled Search Suggestions**  
  Firefox suggests search terms in the search field. This will send everything typed or pasted in the search field to the chosen search engine, even when you did not press enter. Disabling Search Suggestions prevents Firefox from doing so.
- **Disabled Search Keyword**    
  When you mistype some URL, Firefox starts a search even from URL bar. This feature is useful for quick searching, but may harm your privacy, when it's unintended.
- **Disabled Fixup URls**  
   When you type "something" in the URl Bar and press enter, Firefox tries "something.com", if Fixup URLs is enabled.
  
### Website Tracking

- **Enable Do-Not-Track (DNT)**  
  With the do not track feature, you tell websites, that you do not want to be tracked. Most websites ignore this, so you need other privacy options as well, but some privacy-friendly web analytics tools honor it and store less data. Firefox sends the DNT header by default only in private mode, so enabling it adds a bit to the browser fingerprint and sites may assume the you're using private mode.
- **Enable Global Privacy Control (GPC)**  
  Similar to Do-Not-Track, Global Privacy Control is a way to tell websites that you do not want to be tracked. Like DNT, it only helps if sites implement it, and it adds a bit to the browser fingerprint, but in some countries it may carry more legal weight than Do-Not-Track.
- **Enable Mozilla Tracking Protection**  
  Firefox has a builtin tracking protection, which blocks a list of known tracking sites.
- **Enable first party isolation**  
  FPI works by separating cookies on a per-domain basis. In this way tracking networks won't be able to locate the same cookie on different sites. Note that this might break third-party logins.  
- **Disable Browser Pings**  
  Prevents Firefox from sending "ping" requests, when a website requests to be informed when a user clicks on a link. 
- **Disable TLS Session Identifiers**  
   Disables TLS which allows for session identifiers, which speed up the session resumption when a connection was lost. These identifiers can be used for tracking.
- **Disable Beacons**  
  Disables the Beacon feature which allows websites to send tracking data after you left the website.
- **Disable the Battery API**  
  Prevents Firefox from allowing websites to read the charge level of the battery which is used for fingerprinting.
- **Disable Media Device Queries**  
  Prevents websites from accessing information about webcam and microphone (possible fingerprinting).
- **Disabled form auto fill**  
  Disables automatic form filling until you click on the field, Automatically filled form fields are used for fingerprinting. 
- **Disable Video Statistics**  
  Prevents websites from measuring video performance (possible fingerprinting). See Mozilla Bug 654550.
- **Enable Query Parameter stripping**  
  Firefox 102 introduced query parameter stripping like `utm_source`. Enabled by default with Strict Enhanced Tracking Protection.

### Security

- **Disable Automatic Updates**  
  Updates are no longer installed automatically. You will still be notified when an update is available and can install it. Avoids getting a new (maybe Add-on incompatible) version.
- **Disable searching for updates**  
  Disables searching for updates. This only works with the enterprise policy download.
- **Disable extension blocklist from Mozilla**  
The extension blocklist is used by Mozilla to deactivate individual Add-ons in the browser, but as a side effect it gives Mozilla the ultimate control to disable any extension. Caution: When you disable the blocklist, you may keep using known malware Add-ons.
- **Enable HTTPS only mode**  
  Allows connections only to sites that use the HTTPS protocol.
- **Show Punycode**  
  This helps to protect against possible character spoofing.

### Add-ons

- **CanvasBlocker**  
  Blocks the JS-API for the `<canvas>` element to prevent Canvas-Fingerprinting.
- **Privacy Badger**  
  The Privacy Badger Add-on automatically detects trackers and blocks them. You can manually block and unblock URLs as well.
- **uBlock Origin**  
  Efficient blocker, which does not only block ads, but also supports Anti-Tracking and Anti-Malware Blocklists
- **Cookie Autodelete**  
  The extension allows you to automatically delete the cookies of a site when you close the tab.
- **uMatrix**  
  A content blocker for advanced users, which blocks requests to third party domains. Big privacy gain, but you will need to configure exception rules for many sites.
- **Decentraleyes**  
  Emulates Content Delivery Networks locally by intercepting requests, finding the required resource, and injecting it into the environment.
- **ClearURLs**  
  This Add-on will automatically remove tracking elements from URLs to help protect your privacy when browsing through the Internet.
- **Temporary Containers**  
  Allows you to open tabs, websites, and links in automatically managed disposable containers.
- **Firefox Multi-Account Containers**  
  Allows you to create containers for specific websites.
- **Explicitly Disable Greasemonkey User Tracking**  
  Greasemonkey has a (currently opt-in) function to submit user stats. This explicitely disables it, in case that it will become opt-out in the future.

### Enterprise Policies

- **Disabled PDF viewer**  
  *(enterprise policy download only)*
- **Disabled Firefox Accounts**  
  Disable features related to Firefox accounts.  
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
