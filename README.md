
[Click Here](https://github.com/ncssar/radiolog/releases/latest) for the latest release, including a Windows Installer.
The Windows Installer is self-contained, and does not require internet access at runtime.

# radiolog 4 setup notes
------------
RadioLog 4.0.0 was the first version to introduce CalTopo integration.  Watch [RadioLog 4 - CalTopo Integration - selecting and connecting to a map](https://youtu.be/ldk_LhHT_1s) (9 minutes).  Stay tuned for a video covering CalTopo radio marker features.

RadioLog 4 uses the caltopo_python module.  So, to enable CalTopo integration, a caltopo_python configuration file (typically named cts.ini) must be created in the RadioLog .config directory with the other configuration files.

See the [caltopo_python Credentials page](https://caltopo-python.readthedocs.io/en/latest/credentials.html) and follow the instructions to create the configuration file.  Keep in mind that these procedures might only work if you are a member of a team account.

In addition, there are several new configuration keys that affect CalTopo integration that will need your attention.  See the descriptions for the keys that start with the name 'caltopo' in [the latest default radiolog.cfg file.](https://github.com/ncssar/radiolog/blob/master/config_default/radiolog.cfg)  

# radiolog
------------
[![radiolog screen shot](/doc/radiolog_screenshot.png)](https://www.youtube.com/watch?v=pTk-0i6uYUQ)

The 28-minute screencast video above, from December 2016, covers most of the key features.

Click any of the quick links in the 'Key Features' section below to start watching at that section, or at that section's demo.

---
[![radiolog fleetsync_screen shot](/doc/radiolog_fleetsync_screenshot.png)](https://youtu.be/Q786OtFgZDc)

November 2017: here's a new 8-minute screencast video on the FleetSync features of Radiolog, including FleetSync muting and selective device filtering.

---
[![radiolog non_fleetsync_screen shot](/doc/radiolog_non_fs_video2.png)](https://youtu.be/J_sFsYn4sbY)

January 2018: here's a new 4-minute summary screencast video on using Radiolog without Fleetsync.

---

Nevada County Sheriff's Search and Rescue (ncssar-nc.org) has been using this radio log tool on every callout since early 2015.

This open-source project is mainly intended for use by other Search and Rescue teams.

Prior to mid-2022, there was no downloadable installer available, and radiolog was not available as a Windows executable.  Installation was a much more manual process.  See those installation guidelines [here](INSTALL.md).  Thanks to user @erinn for creating the release workflow including the radiolog Windows executable, and the executable installer.

See guidelines for contributing to this project [here](CONTRIBUTING.md).  Also see [Developer notes and GitHub workflow notes](DEVELOPER_NOTES.md).

The general idea:

General Radio Log management
- Intended to be user-friendly and intuitive, with no training necessary to make use of key features
- Most features are automated
- Less overhead = Reduced Fiddling
- Fewer options = Reduced Fiddling
- Reduced Fiddling = more effective Radio Operator

Key Features

- [Introduction](https://www.youtube.com/watch?v=pTk-0i6uYUQ&t=0m0s)

- [Starting the program](https://www.youtube.com/watch?v=pTk-0i6uYUQ&t=1m27s)

- [Team tabs](https://www.youtube.com/watch?v=pTk-0i6uYUQ&t=1m59s)   ([demo](https://www.youtube.com/watch?v=pTk-0i6uYUQ&t=4m9s))

- [Welfare checks](https://www.youtube.com/watch?v=pTk-0i6uYUQ&t=4m43s)   ([demo](https://www.youtube.com/watch?v=pTk-0i6uYUQ&t=6m26s))

- [Team status](https://www.youtube.com/watch?v=pTk-0i6uYUQ&t=7m0s)   ([demo](https://www.youtube.com/watch?v=pTk-0i6uYUQ&t=8m41s))

- [Clue management](https://www.youtube.com/watch?v=pTk-0i6uYUQ&t=10m56s)    ([demo](https://www.youtube.com/watch?v=pTk-0i6uYUQ&t=15m5s))

- ['Subject located' button](https://www.youtube.com/watch?v=pTk-0i6uYUQ&t=16m15s)    ([demo](https://www.youtube.com/watch?v=pTk-0i6uYUQ&t=16m54s))

- [Kenwood FleetSync interface](https://www.youtube.com/watch?v=pTk-0i6uYUQ&t=18m2s)    ([SARSoft Locators demo](https://www.youtube.com/watch?v=pTk-0i6uYUQ&t=20m53s))

- [Message stack](https://www.youtube.com/watch?v=pTk-0i6uYUQ&t=21m58s)    ([demo](https://www.youtube.com/watch?v=pTk-0i6uYUQ&t=24m14s))

- [Amending messages](https://www.youtube.com/watch?v=pTk-0i6uYUQ&t=24m50s)

- [Multi-operational-period support](https://www.youtube.com/watch?v=pTk-0i6uYUQ&t=26m13s)

- [Printing](https://www.youtube.com/watch?v=pTk-0i6uYUQ&t=17m36s)

- [Automatic file management](https://www.youtube.com/watch?v=pTk-0i6uYUQ&t=28m11s)


Overview slideshow (17 slides describing the features in a bit more detail): [overview PDF](/doc/radiolog_overview.pdf)

FleetSync interface details are spelled out [here](/doc/radiolog_fleetsync_details.pdf).

Please contact the author if other documentation would be helpful.

See the [Developer Notes](DEVELOPER_NOTES.md).
