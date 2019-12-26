## Introduction
While other internet time protocols such as [NTP](https://en.wikipedia.org/wiki/Network_Time_Protocol) exist and are popular, the NXTP protocol is designed to be as simple and fast as possible, to encourage its use with retro computers.

## Terminology
The **Client Computer** is a retro computer or other general purpose computer, who wishes to know the current time.

The **Client Program** is a piece of software running on the Client Computer, whose task it is is to query the date or time from the Server Program. Usually it seeks to store the returned date or time in a temporary or permanent fashion, so that a clock running on the Client Computer can display the current time accurately.

The **Server Computer** is another computer on the public internet accessible on a published IP address or DNS hostname. Alternatively it can be a computer on a private intranet, whose address is known only to the Client Program.

The **Server Program** is a piece of software running on the Server Computer, whose responsibility it is to provide the current time to any Client Program asking for it.

## Protocol Versioning
NXTP is a versioned protocol. This allows each version to be simple and well-defined, yet the protocol as a whole can be extended as necessary. 

Clients can choose which version to implement, and can have a reasonable expectation that public servers will support their chosen version. 

Servers can easily support multiple versions, since the [Universal Header](#universal-header) can be tested before detailed protocol validation.

## Connection Sequence
The general connection sequence is always as follows:

1. The Client Program makes a TCP connection to the Server Computer, on its listening port.
1. Client Program sends a well-formed NXTP protocol Request packet.
1. Server Program validates the Request packet.
1. 1. If valid, the Server Program sends a well-formed Response packet for the same protocol version as the Request.
   1. If invalid, the Server Program doesn't send anything.
1. The Server Program closes the TCP connection.

Future protocol versions may support additional steps in the sequence, which will be detailed in the documentation for that protocol version.

## Universal Header
Every version of the NXTP protocol supports the universal header in both the Request and Response packets.

| Name            | No of Bytes  | Status    | Value/Notes                         |
|:----------------|:------------:|:---------:|:----------------------------------- |
| ProtocolVersion | 1            | Mandatory | The current and latest version is 1 |

## Protocol Version 1
Protocol version 1 allows the Client Program to send a [Timezone Code](#timezone-codes), and receive the local date and time in that timezone, including any daylight savings time currently in effect.

### Timezone Codes
A timezone code is an ASCII string of between 0 and 60 characters, with no spaces. The reference Server Program implementation recognises a list of 139 codes listed [here](https://github.com/Threetwosevensixseven/nxtp/wiki/Timezone-Codes), which broadly correspond to the list returned by the .NET Core 3.0 [TimeZoneInfo.GetSystemTimeZones](https://docs.microsoft.com/en-us/dotnet/api/system.timezoneinfo.getsystemtimezones?view=netcore-3.0) API (with a few additional aliases), although the .NET Core codes contain spaces, whereas the NXTP Timezone Codes do not.

Server Programs may be written to work with different platforms or frameworks, but every Version 1 Server Program must support the 139 Timezone Codes referenced here. They may also support additional Timezone Codes.

Client Programs have no intrinsic knowledge of Timezone Codes. An optional Timezone Code may be supplied to a Client Program by the end user, but this is passed to the Server Program without any semantic validation.

### Version 1 Request Packet

| Name            | No of Bytes  | Status    | Value/Notes                                    |
|:----------------|:------------:|:---------:|:---------------------------------------------- |
| ProtocolVersion | 1            | Mandatory | The value is always 1 for this protocol version|
| TimezoneCodeLen | 1 | Mandatory | The length of TimezoneCode in bytes. Between 0 and 60     |
| TimezoneCode    | 0..60 | Optional| One of the 139 Version 1 [Timezone Codes](https://github.com/Threetwosevensixseven/nxtp/wiki/Timezone-Codes)     |
| RequestChecksum | 1 | Mandatory | The XOR checksum of the Request Packet, as specified [here](#version-1-checksums) |

### Version 1 Response Packet

### Version 1 Checksums

