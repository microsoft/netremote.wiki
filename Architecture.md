# NetRemote Architecture

## Design Goals and Requirements

The following design goals and requirements were used as guiding principles:

1. Dynamic and remote control of network components, including Wi-Fi access points.
2. Ability to model realistic network environments for evaluation of network protocols, applications, and services.
3. Cross-platform operation, including Windows, popular Linux distributions, and Android.
4. Broad client usage across various languages, including C++, C#, and Java.

## Architecture

A client-server model is used as the basis of the architecture. The server or _controlee_ device, either a local or remote host, exposes an API to control the network components attached to it. The client or _controller_ device discovers controlee devices using multicast DNS (mDNS) and invokes the APIs to control the network components on the controlee system. The controlee system implements the API abstraction, providing adaption to/from native data structures and APIs.

The following diagram depicts the overall architecture:

![NetRemote Overall Architecture](./images/NetRemote-Architecture-Overall.png)

## Application Programming Interface (API)

To meet the cross-platform interoperability requirement, the API data structures are encoded with [Protocol Buffers](https://protobuf.dev/) (protobuf) which provides native client bindings for many popular programming languages. To meet the remote execution requirement, the API data structures (protobuf messages) are surfaced with [gRPC](https://grpc.io/) protocol buffer extensions (`rpc`, `service`) which provides remote procedure call semantics and IP addressing for the server component, hiding the API message transport. The following gRPC services are exposed¹:

| gRPC Service Name        | Name                              | Description                                       | Source Link                                                                                                                                    |
| :----------------------- | :-------------------------------- | :------------------------------------------------ | :--------------------------------------------------------------------------------------------------------------------------------------------- |
| `NetRemote`              | Network Component Control Service | APIs for network component control                | [NetRemoteService.proto](https://github.com/microsoft/netremote/blob/develop/protocol/protos/NetRemoteService.proto)                           |
| `NetRemoteDataStreaming` | Data Streaming Service            | APIs for data streaming between client and server | [NetRemoteDataStreamingService.proto](https://github.com/microsoft/netremote/blob/develop/protocol/protos/NetRemoteDataStreamingService.proto) |

¹: These services may be combined into a single gRPC service in the future.
