# NetRemote Architecture

## Design Goals and Requirements

The following design goals and requirements were used as guiding principles:

1. Dynamic and remote control of network components, including Wi-Fi access points.
2. Ability to model realistic network environments for evaluation of network protocols, applications, and services.
3. Cross-platform operation, including Windows, popular Linux distributions, and Android.
4. Broad client usage across various languages, including but not limited to, C++, C#, and Java.

## Architecture

A client-server model is used as the basis of the architecture. The server or _controlee_ device, either a local or remote host, exposes an API to control and communicate with the network components attached to it. The API exposes two main services: one for network component control and one for network data streaming. The client or _controller_ device discovers controlee devices using multicast DNS (mDNS) and invokes the APIs to interact with the network components on the controlee system. The controlee system implements the API abstraction, providing adaption to/from native data structures and APIs.

The following diagram depicts the overall architecture:

![NetRemote Overall Architecture](./images/NetRemote-Architecture-Overall.png)

### Linux

On Linux, the host access point daemon ([hostapd](git://w1.fi/hostap.git)) is used to implement most of the Wi-Fi related functionality of the APIs. hostapd is a userspace daemon that enables regular Wi-Fi chipsets to be configured via software as access points (SoftAPs). A layer is implemented to adapt the nuetral type system of the upper layers to hostapd-specific types and concepts.

![NetRemote Linux Architecture](./images/NetRemote-Architecture-Linux.png)

### Android

On Android, the architecture will closely match that of Linux as hostapd supports the platform.

### Windows

On Windows, the architecture has yet to be devised but will likely closely match that of the Linux architecture in concept.

### Component Control

The component control architecture includes software components that adapt the APIs with "connectors" that implement the required functionality. In the case of Wi-Fi component control of access points, connectors are provided for both software-based access points (SoftAPs) and physical APs attached to the system.

### Data Streaming

The data streaming architecture includes software components that rely directly on gRPCs [client](https://grpc.io/docs/what-is-grpc/core-concepts/#client-streaming-rpc), [server](https://grpc.io/docs/what-is-grpc/core-concepts/#server-streaming-rpc), and [bidriectional](https://grpc.io/docs/what-is-grpc/core-concepts/#bidirectional-streaming-rpc) streaming capabilities. Hence, the architectural concepts are built directly into the API encoding and no adaption or platform-specific consideration is necessary. See the [DataStreamingService API documentation](/API#data-streaming-service-netremotedatastreaming-api) for additional details.

## Application Programming Interface (API)

To meet the cross-platform interoperability requirement, the API data structures are encoded with [Protocol Buffers](https://protobuf.dev/) (protobuf) which provides native client bindings for many popular programming languages. To meet the remote execution requirement, the API data structures (protobuf messages) are surfaced with [gRPC](https://grpc.io/) protocol buffer extensions ([`rpc`](https://grpc.io/docs/what-is-grpc/core-concepts/), [`service`](https://grpc.io/docs/what-is-grpc/core-concepts/#service-definition)) which provides remote procedure call semantics and IP addressing for the server component, hiding the API message transport. The following gRPC services are exposed¹:

| Service Name      | Description                                       | Documentation                                                                        | Source                                                                                                                                         |
| :-----------------| :------------------------------------------------ | :----------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------- |
| Component Control | APIs for network component control                | [NetRemote](./API#component-control-service-netremote-api)                        | [NetRemoteService.proto](https://github.com/microsoft/netremote/blob/develop/protocol/protos/NetRemoteService.proto)                           |
| Data Streaming    | APIs for data streaming between client and server | [NetRemoteDataStreaming](./API#data-streaming-service-netremotedatastreaming-api) | [NetRemoteDataStreamingService.proto](https://github.com/microsoft/netremote/blob/develop/protocol/protos/NetRemoteDataStreamingService.proto) |

¹: These services may be combined into a single gRPC service in the future.

See the [API](API) page for complete details.
