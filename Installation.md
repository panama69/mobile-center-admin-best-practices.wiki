# Installation and Configuration
Mobile Center can be installed as a full installation (where there is no previous installation of Mobile Center) or an upgrade on top of an existing installation.

The installer checks what files are already installed and installs or updates the relevant files.

## General deployment considerations
Mobile Center supports a distributed architecture where different test clients can interact with the same Mobile Center server instance.

Mobile Center deployment components are:

| Component | Function |
| --- | ---|
| Mobile Center Server | This is a single web server that can be installed on a physical or virtual environment that:
                         * mediates between the testing-tool client calls to mobile devices and provides a user interface within the testing tool for recording and running tests on real mobile devices.
                         * accepts apps for testing and manages app versions.
                         * provides a user interface (Lab Management console) for administrators to:
                           * manage users
                           * manage apps and view their properties such as OS and version
                             * control devices: restart, unlock, or open a device remotely
                             * view and manage connectors
                             * configure a variety of settings for users such as proxy definitions and packaging services
                             * enable extended services such as security scans, production usage, user sentiment, crowd testing, and SDK compliance. 
                             
                         Note: When you install the Mobile Center server, it is also includes an embedded connector. |


| Image | Description |
| --- | ---|
| ![](/panama69/mobile-center-admin-best-practices/wiki/images/1U-16-ports-USB-power-hub.png) | 1 U 16 ports USB power hub |
| ![](/panama69/mobile-center-admin-best-practices/wiki/images/16-Device-USB-Charging-Station-Cabinet.png) | 16-Device USB Charging Station Cabinet | 