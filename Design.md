# NetRemote Design and Implementation

The architectuthree (re has 3) logical component layers: the controller (client), the controlee (server), and the API linking them. The API type system is fixed as protocol buffers, which work well to enable cross-platform interoperability between controller and controlee, however, do not offer much functionality beyond data interchange. Hence the use of NetRemote API protobuf types are strictly limited to marshaling data between the client and server and adapted to a shared, neutral type system at the earliest possible opportunity within the API implementation. The business logic for the APIs is implemented in a core library using the neurtal type system that the API layer consumes and adapts to its needs.

## Wi-Fi Implementation

Two core libraries, [`wifi-core`](https://github.com/microsoft/netremote/blob/develop/src/common/wifi/core/CMakeLists.txt) and [`wifi-apmanager`](https://github.com/microsoft/netremote/blob/develop/src/common/wifi/apmanager/CMakeLists.txt) define neutral types, interfaces, and common code to implement the business logic required by the Wi-Fi portions of the API layer. Publicly exposed types in this library are prefixed with `Ieee80211`. The  [`wifi-core-adapter-dot11`](https://github.com/microsoft/netremote/blob/develop/src/common/wifi/dot11/adapter/CMakeLists.txt) library adapts between the neutral `Ieee80211*` types and the API `Dot11*` types.

Three (3) primary interfaces are exposed:

1. [`IAccessPoint`](https://github.com/microsoft/netremote/blob/develop/src/common/wifi/core/include/microsoft/net/wifi/IAccessPoint.hxx): describes an access point and its properties. This provides an immutable view of an access point.
2. [`IAccessPointController`](https://github.com/microsoft/netremote/blob/develop/src/common/wifi/core/include/microsoft/net/wifi/IAccessPointController.hxx): enables control and interaction with an access point. This allows mutating an access point.
3. [`IAccessPointDiscoveryAgentOperations`](https://github.com/microsoft/netremote/blob/develop/src/common/wifi/apmanager/include/microsoft/net/wifi/IAccessPointDiscoveryAgentOperations.hxx): enables monitoring `IAccessPoint` instance presence.

These are designed to be implemented on a per-OS basis and are combined in the [`AccessPointManager`](https://github.com/microsoft/netremote/blob/develop/src/common/wifi/apmanager/include/microsoft/net/wifi/AccessPointManager.hxx) class, which provides a view of `IAccessPoint` instances known to the system.

### Linux

The `wifi-core` library functionality is primarily implemented on Linux with the WPA hostapd daemon via its external control interface using a UNIX domain socket. The [`wpa-controller`](https://github.com/microsoft/netremote/blob/develop/src/linux/wpa-controller/CMakeLists.txt) library enables interacting with the hostapd daemon via the [`IHostapd`](https://github.com/microsoft/netremote/blob/develop/src/linux/wpa-controller/include/Wpa/IHostapd.hxx) interface and is consumed by the Linux implementations `IAccessPoint` ([`AccessPointLinux`](https://github.com/microsoft/netremote/blob/develop/src/linux/wifi/core/include/microsoft/net/wifi/AccessPointLinux.hxx)), `IAccessPointController` ([`AccessPointControllerLinux`](https://github.com/microsoft/netremote/blob/develop/src/linux/wifi/core/include/microsoft/net/wifi/AccessPointControllerLinux.hxx)), and `IAccessPointDiscoveryOperations` ([`AccessPointDiscoveryOperationsNetlink`](https://github.com/microsoft/netremote/blob/develop/src/linux/wifi/apmanager/include/microsoft/net/wifi/AccessPointDiscoveryAgentOperationsNetlink.hxx)) and adapts between the `Ieee80211*` neutral types and WPA/hostapd specific types using a thin adaption layer.

![NetRemote Linux Design](./images/NetRemote-Design-Linux.png)
