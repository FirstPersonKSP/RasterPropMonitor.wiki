## RasterPropMonitor: Developer's manual

<p align="center"><img src="http://i.imgur.com/68q5rv2.png" width="80%" /></p>

### Contents

* [[Making a prop for RasterPropMonitor]]
* [[Setting up cameras]]
* [[Configuring a monitor]]
* [[Writing page definition files]]
* [[Defined variables]]
* Auxiliary modules:
  * [[Internal modules]]
  * [[Prop modules]]
  * [[Part modules]]
  * [[Page handlers]]
  * [[Background handlers]]
* [[Changes in this version]]
* [[Changes in previous versions]]
* [[Variables deprecated in v0.10]]

Please, if you use this plugin to create a screen of your own, distribute a copy of the plugin in this fashion with your mod package:

* GameData\\**JSI\RasterPropMonitor\Plugins\RasterPropMonitor.dll**
* GameData\\**SCANsatRPM\SCANsatRPM.dll**
* GameData\\**MechJeb2RPM\MechJebRPM.dll**

and include, in whichever readme file you distribute, the link to this GitHub repository: **https://github.com/Mihara/RasterPropMonitor/**

While GPLv3 license leaves your hands free to do more or less whatever, including taking over the project if I no longer have the interest to continue it, this way at least avoids the dll conflicts.

**Warning**: This manual reflects the current state of development, *(I literally edit it every time I change something)* and may *(and often does)* run ahead of the last published version. A snapshot of it reflecting the state at the moment of release is included with the release since version 0.10, so in case of doubt, please refer to that -- they are available on the [Releases page](https://github.com/Mihara/RasterPropMonitor/releases) along with the binaries. The version on the wiki directly corresponds to the current [development build](https://dl.dropboxusercontent.com/u/532373/RasterPropMonitor-dev.zip), but do not attempt to install it unless you know what you are doing, because it literally gets updated every time I press the build button, so it isn't guaranteed to work at all, and certainly isn't guaranteed not to change before the official release.
