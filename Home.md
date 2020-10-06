Welcome to the wiki for the *unofficial* [Home Assistant](https://homeassistant.io/) custom component for [recteq](https://recteq.com/) grills.

Before you can use this, you need to get a few pieces of data about your grill.

* First, you need the IP address. You should be able to figure this out from your router. There are logs of ways to to do this, way too many to explain in detail here. Google is your friend here.

* Next, you need to find the Device ID and Local Key. It can be found on your phone once the recteq app is installed and configured but it's not exposed in the app. You'll need to poke around on the filesystem to figure it out. On my Samsung Android phone, I can connect it via USB to my PC and get access to the files on the phone. I found a file named `Phone/Android/data/com.ym.rectecgrill/cache/1.abj` that contains log entries.  One of those lines has a JSON data object with `gwId` and `localKey` properties. Those values are the needed Device ID (20 hex digits) and Local Key (16 hex digits) values, respectively.

Once you have those values, install this by downloading the [latest release](https://github.com/pdugas/homeassistant-recteq/releases/latest) and copying the contents to `config/custom_components/recteq/`. Restart your system and you should be able to add the integration and follow along with the config UI to add your grill.
