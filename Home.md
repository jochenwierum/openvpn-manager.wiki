# Home

## Welcome!

This is the website of the OpenVPN Manager project.

OpenVPN Manager is a graphical user interface (GUI) for the [OpenVPN](http://www.openvpn.net/) [Management Interface](http://openvpn.net/index.php/open-source/documentation/miscellaneous/79-management-interface.html) to control OpenVPN. It's goal is to be powerful but simple. It startet at a little project for personal use only. Feel free to contribute patches or ideas or to test the implementation which is available so far. Report Bugs by using the "Issues" button above. For instructions how to download OpenVPN Manager see the [Download page](https://github.com/jochenwierum/openvpn-manager/downloads).

## More Information

* [Examples & Documentation](https://github.com/jochenwierum/openvpn-manager/wiki/Examples)
* [[Screenshots]]
* [[Contact]]

## Downloads

Download compiled versions at the [download page](https://github.com/jochenwierum/openvpn-manager/downloads) or access (and fork!) the [GitHub project](https://github.com/jochenwierum/openvpn-manager).

## Features

* start and stop OpenVPN connection
* monitor the OpenVPN log
* authenticate with passwords or smartcard
* select smartcards dynamically via dialog
* controllable via command line

## The command line

OpenVPN Manager provides a command line interface which can be used to control the connections. So far, there are two interesting commands:

* `-connect "name"` connects to the virtual private network _name_. The name is identical to the one you see in the main window.
* `-disconnect "name"` disconnects from the vpn _name_.
* `-quit` quits OpenVPN Manager
* `-install` install the OpenVPN Manager Service (see [this howto](https://github.com/jochenwierum/openvpn-manager/wiki/OpenVPNManagerService) for more information)
* `-uninstall` uninstall the OpenVPN Manager Service

## Help needed

Some help is needed. If you

* can draw Icons
* have ideas, what features are missing
* want to translate this software
* have other ideas

feel free to contact me.

## Planned features

* Support more of OpenVPN's features.
* It would be great to get this program working with mono.