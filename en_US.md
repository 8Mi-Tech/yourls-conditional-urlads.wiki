# Conditional URLAds

[![Listed in Awesome YOURLS!](https://img.shields.io/badge/Awesome-YOURLS-C5A3BE)](https://github.com/YOURLS/awesome-yourls/)
![Build With Love](https://img.shields.io/badge/Build%20With-❤-FF0000)
![GitHub License](https://img.shields.io/github/license/8Mi-Tech/yourls-conditional-urlads)
![GitHub tag (with filter)](https://img.shields.io/github/v/release/8Mi-Tech/yourls-conditional-urlads)
![GitHub commit activity (branch)](https://img.shields.io/github/commit-activity/m/8Mi-Tech/yourls-conditional-urlads/main)
![GitHub last commit (branch)](https://img.shields.io/github/last-commit/8Mi-Tech/yourls-conditional-urlads/main)

- Requires [YOURLS](https://yourls.org) `1.91` and above.
- Select language: [:cn:](./zh_CN) / [:us:](./en_US)
- This Page's Language is：[:us:]([English(US)](./en_US))

---
## Description
This plugin allows you to redirect all shortlinks through a link monetizer. 

Currently, the following shorteners are supported:
- [AdFly](https://8mi.ink/a/ref-adfly), trigger: `a/`
- [AdFoc.us](https://8mi.ink/f/ref-adfoc), trigger `f/`
- [ouo.io](https://8mi.ink/o/ref-ouoio), trigger `o/`
- [Linkvertise](https://8mi.ink/l/ref-linkvertise), trigger `l/`
- [Shorte.st](https://8mi.ink/s/ref-shorte), trigger `s/`

Going to a shorturl with a trigger before it will automatically forward the url through the selected service (ex *sho.rt/a/test*). If it recognizes a trigger but there is no associated service it will not monetize the link.

If you have another sevice you want supported, make a ticket for it!

---
## Screenshots
Plug-in Settings Page<br>
![image](https://github.com/8Mi-Tech/yourls-conditional-urlads/assets/25455400/10f90da0-357c-4426-a96a-086b1451fa85)

---
## Installation
1. Clone this repo to the `/user/plugins` plugins directory
2. Go to the Plugins administration page and activate the plugin
3. Set the parameters in the `Conditional URLAds` page
4. Test your shortlinks with each activated service
5. If everything works, celebrate!

---
## Getting your IDs
To properly setup this plugin, you need to manually change the IDs from the defaults to your's. These instructions should show you how to do this for each service:

### AdFly
~To Be Deprecated~
1. Ensure you have a valid account and are logged in
2. Navigate to [this url](https://adf.ly/publisher/tools#tools-api)
3. Your ID is the number after 'Your User ID:' *not API key*
4. copy the `ID` into the `Adfly` option of `Plugin Settings (WebUI)`

### AdFocus
1. Ensure you have a valid account and are logged in
2. Navigate to [this url](http://adfoc.us/tools/site-links)
3. Your ID is the number after '?id='
4. copy the `ID` into the `Adfoc.us` option of `Plugin Settings (WebUI)`

### OuO.io
1. Ensure you have a valid account and are logged in
2. Navigate to [this url](https://ouo.io/manage/tools/full-page-script)
3. Your ID is the bit inside the quotes for `ouo_token`
4. copy the `ID` into the `OuO.io` option of `Plugin Settings (WebUI)`

### Linkvertise
1. Ensure you have a valid account and are [logged in](https://publisher.linkvertise.com/)
2. On the left side of the site click on `Full Script API`, and select on the right`Activate Full Script API`
3. Click the button on the left again `Full Script API`, You should see the following text, and the required text is the string I marked with an asterisk
4. copy the `ID` into the `Linkvertise` option of `Plugin Settings (WebUI)`
```html
<script src="https://publisher.linkvertise.com/cdn/linkvertise.js"></script><script>linkvertise(******, {whitelist: [], blacklist: [""]});</script>
```

### Shorte.st
1. First [login](https://shorte.st/login), remember to return here after successful login
2. [Click me to visit](https://shorte.st/tools/quick?user-type=new) to obtain an `API Token`.
3. There should be a `Copy` button next to your `API Token`, please click on it.
4. And paste the copied content into the `Shorte.st` option of the `plugin settings page`

---
## To Do List
Status Tags:  :x: Not Solve  :o: Solved  :question: Unknown
| Status | Question |  Solved? |
|-|-|-|
| :o: | Detects and is compatible with the [Ban User-Agent](https://github.com/8Mi-Tech/yourls-ban-useragent) plugin | No need to detect, he was executed before me
| :o: | Config `user-config.php`  move to  `/admin/plugins.php?page=conditional-urlads-settings` | ![image](https://github.com/8Mi-Tech/yourls-conditional-urlads/assets/25455400/10f90da0-357c-4426-a96a-086b1451fa85)
---
## Acknowledgements
- Original : [@HeroCC](https://github.com/HeroCC)
- Patch Updater : [@JackBailey](https://github.com/JackBailey)
- WenUI Support : [@8Mi_Yile](https://github.com/8MiYile)
- WebUI i18n Support: [@8Mi_Yile](https://github.com/8MiYile)
- Linkverse Support: [@8Mi_Yile](https://github.com/8MiYile) (Powered By [FutureStunt/linkvertise](https://github.com/FutureStunt/linkvertise))
