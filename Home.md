# HeartGuard = NetGuard + Self Control Features

NetGuard is an app that works as a software VPN on your phone. All traffic must run through it (except for whitelisted apps). For non-whitelisted apps, TCP and UDP traffic is not allowed unless the domain is permitted. HeartGuard takes NetGuard's code (which GPL-3.0 licensed) and makes all relevant settings subject to a delay timer, ala Plucky.

## Feature Overview
Here is a view of the main UI. Trusted apps have a green network icon. Untrusted apps have a red network icon, and the number shown is a count of the allowed access rules.

<img src="https://github.com/hoodedpaladin/NetGuard/blob/master/screenshots/heartguard_screenshot_main.png?raw=true" width="30%"></img>

Here is the expanded view of a typical app. Each line is an access rule - green ones have been allowed, red have not been allowed. The typical user experience for NetGuard is to click each of these access rules and allow them. In HeartGuard, you click the access rule to be launch a UI element and enter a domain to allow (for example, you can allow doordash.com instead of just api.doordash.com) and then wait a delay period. (This app has a lot of backend services and CDNs, but it still seems to work!)

<img src="https://github.com/hoodedpaladin/NetGuard/blob/master/screenshots/heartguard_screenshot_doordash.png?raw=true" width="30%">

Here's another app - this one allows access to a forum. You can see that a link to an unrelated site was accessed via the forum, but that traffic was blocked.

<img src="https://github.com/hoodedpaladin/NetGuard/blob/master/screenshots/heartguard_screenshot_mountainproject.png?raw=true" width="30%">

There's also a very basic UI that lists the rules and allows them to be deleted, abandoned or copied to the clipboard.

<img src="https://github.com/hoodedpaladin/NetGuard/blob/master/screenshots/heartguard_screenshot_ruleslist.png?raw=true" width="30%">

## Features In Depth
In general, HeartGuard takes all the features of NetGuard and makes the delay system (RulesManager) the authority of all relevant settings. When the user presses the master enable switch to stop the filter, instead of disabling immediately, it sends a "- feature enabled" rule to the RulesManager and this will take effect later. Instead of the user changing access rules immediately, the user sends a "allow packagename:x host:y" rule to RulesManager and the RulesManager handles access rules itself.

Rules take the form of:
* delay n (delays the addition of permissive rules and the deletion of restrictive rules by n seconds)
* delay n package:packagename (lessens the main delay for rules that affect a specific app)
* feature enabled (the main enable switch for running the VPN)
* feature system (when this is off, system apps are whitelisted by default)
* allow package:packagename (whitelist a whole app)
* allow host:domain (enable a domain that is common to several apps, like apis.google.com)
* allow package:packagename host:domain
* allow package:packagename ip:x.x.x.x (IPV4 or IPV6 exact address)
* allow package:packagename ip:x.x.x.x/24 (IPV4 subnet)
* allow package:packagename directip (this allows IPV4 addresses with no corresponding DNS result. Useful for apps that do raw IP on the backend without allowing the user to abuse IP addresses.)
* allow uid:x (useful for built-in apps that use a common UID like 1000)
* (sticky can be added to allow rules to prevent them from instantaneous deletion)
* partner name:PartnerName totp:SECRETHASH (all pending rules will be expedited if your accountability partner, who has an Authenticator app with the SECRETHASH loaded in it, tells you the 6-digit key and you enter it within 2 minutes)
* partner name:PartnerName password:PASSWORD (all pending rules will be expedited if you enter the password your accountability partner has)
* (these passwords will be hidden from the user, but they are NOT securely stored! Do not use a password from anywhere else!)

If an app is whitelisted, specific domain rules can be added to it instantaneously (if you plan on un-whitelisting it later). Or, you can lower the delay for a specific app you are configuring, and then delete that delay rule when you are finished.


## Possible Next Steps
Besides hardening, optimizing, and basic UI improvements, here are some other ideas for further development:
* better support for ipv4 and ipv6
* block domain names at the DNS level? (May not work on an app-specific basis)
* UI window for "raw editing" all of the rules