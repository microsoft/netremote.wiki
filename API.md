# NetRemote Application Programming Interface (API)

All APIs are encoded with [protocol buffers](https://protobuf.dev/) using [gRPC](https://grpc.io/) extensions. The overall API exposes two gRPC services: one for [network component _control_](#component-control-service-netremote-api) and one for network [_data streaming_](#data-streaming-service-netremotedatastreaming-api).

## Component Control Service (`NetRemote`) API

This service exposes APIs to control various network components. Each distinct category of network components are collected into a subset of APIs, prefixed with its name. One such subset are the [APIs for controlling Wi-Fi access points](#wi-fi-component-control).

### Wi-Fi Component Control

This sub-set of APIs allow control of Wi-Fi network components, specifically access points, for use in tests. Tests typically require controlling Wi-Fi access point configuration including:

1. Radio settings such as frequency bands and channels.
2. Security settings such as authentication and key management (AKMs), pairwise ciphers, and overall WPA security protocol.
3. Physical radio frequency (RF) characteristics such as signal strength, congestion, and interference.
4. Backend network topology and properties for inducing complex scenarios such as handover/roaming.

## Data Streaming Service (`NetRemoteDataStreaming`) API

This service exposes APIs to perform data streaming between the client and the server.
