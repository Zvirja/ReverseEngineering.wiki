### Problem overview

Recently I decided to try [SwiftKey keyboard for Android](https://play.google.com/store/apps/details?id=com.touchtype.swiftkey) and found that it's pretty cool. My major finding was presence of alternative layouts for the `Ukrainian` and `Russian` languages. In contrast to the `English`, these languages contain more characters in their alphabets, so more keys per row are present. Because of that buttons are very small and it's hard to hit them. In alternative layouts some chars become hidden, making typing much comfortable.

Unfortunately, after I switched to that alternative layouts, I noticed that each time my device is rebooted, layout preferences are being reset. Another bug was that it was unable to load language pack for `English`, so I had to re-download it. I'm using CyanogenMod 10.1.3 on my Samsung Galaxy S2 and it hangs very often, so it could happen that my device is being rebooted for a couple of times per day. You might imagine how annoying the SwiftKey bug was for me ― each time I had to navigate deeply inside the settings to re-download language pack and switch layouts to alternative. 

I tried to Google over the Internet and found that other guys observe the similar issues:
- <https://vip.swiftkey.com/index.php?/topic/11731-when-i-restart-my-phone-layout-reset-to-the-default/>
- <https://support.swiftkey.com/hc/en-us/articles/201458342-Why-am-I-losing-my-language-pack-after-reboot-> (that happened for `English` actually)

I tried to apply different suggestions including backup disabling, reset and files removals however none of them helped. One day I decided to figure out how I could prevent that.

### How to fix

In order to apply these steps you need to have rooted device. Also steps are spitted into 2 parts ― one time actions and actions you need to apply after each update installation.

__Note!__ Tested on SwiftKey Keyboard 5.3.4.67


##### One time steps 
You need to apply these steps for one time only, they will survive the update installations.

1. Modify the `/data/data/com.touchtype.swiftkey/shared_prefs/com.touchtype.swiftkey_preferences.xml` file and add the following line to the end of file:
```
<boolean name="store_static_model_on_internal_storage" value="true" />
```
Ensure that you insert it __before__ the closing `</map>` tag.

If you copy file to other place, modify it there and later copy it back, ensure that you fixed file permissions after (e.g. using the file Properties dialog from [ES File Explorer File Manager](https://play.google.com/store/apps/details?id=com.estrongs.android.pop) app).

