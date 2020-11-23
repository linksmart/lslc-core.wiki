LinkSmart LocalConnect is a middleware toolkit for building Internet of Things applications in local environments. Its base use case is interconnecting heterogeneous devices into a network and exposing their capabilities via common APIs (HTTP, MQTT, etc) that can be consumed by applications and services. It can be thought of as building blocks for IoT infrastructures in different scenarios from smart home to industrial environments.

Its key features are:

-   Lightweight and cross-platform (OSX/Linux/Windows, x86/ARM)
-   Language-agnostic (Go and Java SDKs are provided, but all APIs can be used directly with other languages)
-   Zero-conf networking and service discovery
-   Standards-oriented: MQTT and HTTP as main application-level protocols, growing library of device connectors (see below)
-   Easily extendable for support of new protocols and technologies
-   Integration with LinkSmart Global Connect and the rest of the LinkSmart ecosystem

  

## LocalConnect Environment

A typical LocalConnect environment is comprised by the following components:

-   Devices - your IoT devices: sensors, actuators, and systems
-   [Device Connectors](https://github.com/linksmart/lslc-core/wiki/Device-Connector) - technology-specific components implementing the Device Connector that integrate your IoT devices in the LocalConnect environment
-   [Resource Catalog](https://github.com/linksmart/resource-catalog) - a service offering a catalogue of available IoT devices
-   [Service Catalog](https://github.com/linksmart/service-catalog) - a service offering a catalogue of available services
-   Message Broker - an MQTT broker such as [mosquitto](http://mosquitto.org/)
-   Applications and Services - your custom applications and services

  

## Device Connectors

  
LinkSmart Device Connectors implement the Device Integration Layer in distributed IoT applications and systems.  
They serve as gateways between the low-level hardware access protocol and applications communicating in higher-level protocols on TCP/IP network.  
For more information, see [LinkSmart Device Connector](https://github.com/linksmart/lslc-core/wiki/Device-Connector).

## Source code
The source code is organised in multiple repositories:

lslc-core - core components
lslc-sdk - client libraries and SDKs
lslc-dev - development stuff: build scripts, etc
dgw-dashboard - dashboard for Device Gateway (fork of the freeboard)

# Security  
The API security is implemented using [go-sec](https://github.com/linksmart/go-sec) library.
# Service Discovery

LinkSmart LocalConnect uses [zeroconf/DNS-SD](http://dns-sd.org/) for building smart environments with little to no manual network configuration.  
For more details see [Service Catalog](https://github.com/linksmart/service-catalog).