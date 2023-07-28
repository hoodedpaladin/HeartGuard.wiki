# HeartGuard User Guide

Here is a walkthrough to getting started with HeartGuard.

## Master enable switch

The main HeartGuard switch is at the top of the page here.

<img src="https://github.com/hoodedpaladin/NetGuard/blob/master/screenshots/heartguard_screenshot_enable_switch.png?raw=true" width="30%"></img>

## App list

Below is a list of apps. They can be searched, filtered or sorted with the controls at the top.
The icon on the right is green for whitelisted apps, and red for filtered apps. To switch an app between filtered and whitelisted, tap the icon. Whitelist apps that you trust completely (like Plucky, Andoff, accountability software, and anything else that's important and secure.

<img src="https://github.com/hoodedpaladin/NetGuard/blob/master/screenshots/heartguard_screenshot_main.png?raw=true" width="30%"></img>

## Access logs

The data for apps that are filtered can be expanded to show all access attempts. If the access was blocked, the line will be red. If you want to allow an app to access a domain, tap the line and select "add". This will pop up a box to allow a new domain. (You can shorten the address if you want to allow a whole domain instead of a subdomain. You can delete the package name if you want to allow this address to all packages instead of just one.)

<img src="https://github.com/hoodedpaladin/NetGuard/blob/master/screenshots/heartguard_screenshot_doordash.png?raw=true" width="30%"></img>

## Access notifications

When you first enable HeartGuard, you will get a flurry of notifications when apps try to access the internet. Every time a new domain gets blocked for an app, it creates a notification to help you know what's getting blocked by HeartGuard. Tapping on that notification will take you the the access log for that app, and from there you can enable the domains that you want. Eventually, the access logs will fill up with allowed/blocked domains and the notifications will die down. If there's an app you don't care about at all, you can disable notifications by unchecking its notification checkbox.

## Rules menu

If you tap on "See all rules" in the options menu, you will see a list of all the rules. Pending rules (rules that are waiting for a delay period to be enabled) are at the end of the list starting with ###. You can delete a rule by tapping on it and selecting "delete." You can add a new rule by tapping the + icon.

<img src="https://github.com/hoodedpaladin/NetGuard/blob/master/screenshots/heartguard_screenshot_ruleslist.png?raw=true" width="30%"></img>

## Adding a delay rule

The self control feature of HeartGuard begins when you enter a delay rule. Adding a rule that says "delay 60" means that all permissive changes will take a minute to apply. **Please use a very short delay** when you are testing and configuring HeartGuard! After HeartGuard proves to be useful and stable, increase it to a reasonably larger delay. **This app is in beta, and it can block important apps from accessing the network!**

<img src="https://github.com/hoodedpaladin/NetGuard/blob/master/screenshots/heartguard_screenshot_delay_rule.png?raw=true" width="30%"></img>

## Options menu

The options menu holds a few more important options:
* Manage System Apps will also filter traffic from system apps when it's on. Otherwise, all system apps will be whitelisted.
* Capture all traffic will make traffic flow through the VPN for whitelisted apps. More about this later.
* Notify on internet access will pop up a notification when internet access is blocked from an app. This helps you configure HeartGuard to allow the traffic that you want to allow. If you don't want to get notifications about a specific app, you can uncheck its notification box in the app list.

<img src="https://github.com/hoodedpaladin/NetGuard/blob/master/screenshots/heartguard_screenshot_options_screen.png?raw=true" width="30%"></img>

## Offline "expedite" system

There is no online server that stores profiles, like Plucky. (Make sure you back up your configuration when you are happy with it.) If you have an accountability partner, you can make them an expedite partner by adding a rule that stores their secret key, which they input into their Google Authenticator app. When you have urgent changes to apply, your accountability partner can "expedite" them by telling you the current 6-digit number.

The expedite process is as follows:
1. Make the rules changes that you want to make
2. Describe/show them to your accountability partner
3. Your accountability partner tells you the 6 digit number from their authenticator app
4. Enter this 6 digit number within 2 minutes to the "Enter expedite password" menu option
5. Your pending rules get immediately activated

<img src="https://github.com/hoodedpaladin/NetGuard/blob/master/screenshots/heartguard_screenshot_expedite_partner.png?raw=true" width="30%"></img>

## How The App Works

This app sets up a software VPN the all traffic from your Android must run through. (It's not related/connected in any way to any other VPN service.) When IP traffic is sent, HeartGuard checks the destination IP and the app it's coming from and either allows the traffic or drops it.

Note that rules are based on domain names, but filtering is based on IP addresses. This has implications for allowing/blocking subdomains. Sometimes, if you allow one subdomain, it might allow another subdomain because they have the same IP address. There is no way around this shortcoming, unfortunately, so be careful which subdomains you allow. (I recommend to not allow google subdomains across all packages, because this sometimes allows other google subdomains for every app.)

## Notification while running

HeartGuard displays a persistent notification while it's running. (This is required by Android so that the user knows what is controlling the VPN.) If you don't want to see it, you can slide the notification to the side and turn off the "Running services" category of notifications.

<img src="https://github.com/hoodedpaladin/NetGuard/blob/master/screenshots/heartguard_screenshot_notification.png?raw=true" width="30%"></img>

## Recommended Environment

HeartGuard was designed to work with Plucky (a browser with more advanced filtration) and Andoff (to protect HeartGuard against tampering). To prevent tampering, use Andoff to disallow apps-control, disallow app uninstallation, and lock the VPN to HeartGuard.

Whitelisting Plucky and browsing the internet with it is a better way to browse the web than enabling specific domains using HeartGuard. HeartGuard is best for filtering non-browser apps that only access a few specific domains.

## Limitations
* You should probably turn off "Wifi Calling" or "IP Calling" so that HeartGuard doesn't interfere with your regular calls.
* The first time you enable HeartGuard, you must accept it as a new VPN in the screen that pops up.
* Since this acts as a VPN, you can't use other VPNs in conjunction with HeartGuard.
* You should enable "Always-on VPN" in the VPN options so that HeartGuard stays on
* Whitelisted apps will not work correctly if you have "capture all traffic" turned off, unless you uncheck "Block connections without VPN" in the VPN settings.
* Many limitations/caveats from NetGuard also apply to HeartGuard. Please read the information and FAQs for NetGuard [here](https://github.com/M66B/NetGuard/tree/master)
* Translations are not done for any language besides English. Other locales may see English text or outdated text from NetGuard.

## Advanced Rules
There are some other rules that must be entered manually that may be useful to you.

allow uid:####
* This whitelists apps based on a UID. This is convenient for system UIDs like 1000, 1001, 1002.

allow package:xxxx directip
* This allows traffic for an app that contacts IP addresses without DNS queries. This can happen for some apps that contact a large pool of backend servers without specifically DNSing them, like videoconferencing software. Alternately you could allow the IP addresses individually, but "directip" is the more convenient way.
* Example: allow package:com.microsoft.teams directip