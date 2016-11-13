# Third party apps

Your can create a esdc third party app the same way as Django apps are created. In this article we will go through differences and changes that you need to do in order to load your app automatically by esdc-ce.

## esdc-ce settings

esdc-ce uses Django settings to modify its behavior or to define constants. In your app you can create the same settings and merge them into esdc-ce settings automatically. Here is a brief description of settings related to third party applications:

* **THIRD_PARTY_APPS_ENABLED** - global setting that can disable all third party apps at once. Constant is set to `True` by default.

* **THIRD_PARTY_APPS** - global setting that defines third party apps to be loaded in the system. Generated automatically, from `core/external/apps`.

## App settings

In your app, create a file `settings.py`, where you can specify settings that are used in your code to manipulate app functionality and define app constants. In order to be loaded by esdc-ce settings, file `settings.py` has to be copied (or symlinked) to `core/external/apps` directory and **named after your app**. **Even if your app does not have any settings, an empty file with your app's name has to be created in `core/external/apps`.**

Sample settings.py file:

```python
YOUR_APP_ENABLED = True
YOUR_APP_FUNCTIONALITY_SUBSET_ENABLED = False
YOUR_APP_OTHER_FUNCTIONALITY_SUBSET_ENABLED = False

YOUR_APP_SETTING = False
YOUR_APP_FUNCTIONALITY_SUBSET_URL = ''
YOUR_APP_FUNCTIONALITY_SUBSET_KEY = ''

OTHER_FUNCTIONALITY_SETTING = 'some constant used in app'
```

## Modules and settings in esdc-ce GUI

esdc-ce will search for `dc_settings.py` in the root directory of your application. This file is optional, but if you decide to create it, it has to have certain structure, in order to work properly. Values from this file will be used to generate modules and settings in **Datacenter > Settings**. Values defined in `core/external/apps` files will be automatically displayed here (or `local_settings.py` values, if you have overridden default third party apps modules and settings values). 

> **Module** - a certain functionality of your app, that can be enabled or disabled. You should have at least one module setting (your app), so it can be disabled, but you can have more (e.g. to allow your app to connect to remote service). A module setting has always a boolean value, so it is either enabled or disabled. *If you disable a module in your `local_settings.py` file, users will be able to see it, but nobody will be able to enable the module anywhere.*

> **Setting** - configuration variable used in your app (e.g. an email address). Settings can have different types, e.g. string, list, boolean, etc.
