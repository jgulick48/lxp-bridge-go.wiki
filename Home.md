lxp-bridge is a tool to communicate with LuxPower inverters (commonly used with home-battery and solar setups), written in Go.

> this wiki is WIP, you will find unfinished pages.

It allows you to monitor and control your inverter locally without any dependence on the manufacturer's own servers in China.

This builds on the project from Celsworth's [lxp-bridge](https://github.com/celsworth/lxp-bridge), that project is no longer maintained and as I don't know Rust, I decided to "port" it into Go but re-doing a lot of the functionality to make it more in line with the changes Celsworth wanted to do.

Currently, lxp-bridge-go bridges to:

* mqtt (publish data for monitoring, subscribe to control commands)
* statsD (push data into a telegraf instance which can then save it into other locations)

There's also support for publishing Home Assistant MQTT discovery packets, which is enabled by default. Home Assistant should automatically detect your inverter as a bunch of sensors (power/energy flows only for now) the first time you start lxp-bridge.

If you're new to lxp-bridge-go, check out [[Getting Started|Getting-Started]]