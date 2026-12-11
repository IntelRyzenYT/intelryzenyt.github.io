---
layout: post
title:  "Device-Initiated Pair-Setup"
date:   2026-12-05 
categories: jekyll update
---

An iDevice on iOS 27+ can send a Pair-Setup request to a host broadcasting `_remotepairing-pairable-host._tcp`, and generate a pairing file.


### 1. Broadcasting

`_remotepairing-pairable-host._tcp` is the service type to be broadcasted.

To build the TXT record, these are the values needed:

- `name`: The host's display name
- `identifier`: A UUID string
- `authTag`: The generated authTag (32-bit). For initial pairing, this value can be zeroed out / random, it doesn't really matter.
- `model`: A Mac identifier (e.g. Mac17,7)
- `flags`: usually just "1"
- `ver`: The version of the host (e.g. 26)
- `minVer`: The minimum version the host can communicate with (e.g. 17)

Now build the TXT record:

```swift
let txt = NWTXTRecord(
    [
        "name": name,
        "identifier": identifier,
        "authTag": Data(repeating: 0, count: 32).base64EncodedString(),
        "model": model,
        "flags": "1",
        "ver": 26,
        "minVer": 17
    ]
)
```

And begin broadcasting the service:

```swift
let listener = NWListener(using: .tcp)
listener.service = NWListener.Service(
    name: identifier,
    type: "_remotepairing-pairable-host._tcp",
    domain: nil,
    txtRecord: txt
)
```
The "Pair with (Host)" option will now appear in the device's settings


### 2. Handshake

Accept a new connection and wait for the device to send the handshake.

When the device sends the handshake, build the peer info:

```swift
let peerInfo = [
    "udid": udid, // can be empty
    "deviceKVSIncludesSensitiveInfo": false,
    "identifier": identifier, // can be empty
    "name": name,
    "model": model
]
```

Then respond with:

```json
{
    "response": {
        "forRequestIdentifier": 0,
        "_1": {
            "handshake": {
                "_0": {
                    "wireProtocolVersion": 26,
                    "minimumSupportedWireProtocolVersion": 8,
                    "deviceOptions": {
                        "allowsPairSetup": true,
                        "allowsPinlessPairing": true /* or false depending on your needs */,
                        "allowsIncomingTunnelConnections": false,
                        "allowsUpgradeOfLockdownPairings": false,
                        "allowsSharingSensitiveInfo": false
                    },
                    "peerDeviceInfo": <#peer-info#>
                }
            }
        }
    }
}
```

### Pair-Setup

Some SRP stuff, will update this later 🥀