
# NoiseSocket and NLS
[NoiseSocket revision 1 spec](https://github.com/noisesocket/spec)

[NoiseSocket revision 2 draft for NLS](https://github.com/noiseprotocol/noisesocket_spec/blob/master/output/noisesocket.pdf)

[NLS revision 2 draft](https://github.com/noiseprotocol/nls_spec/blob/rev2/output/nls.pdf)

[Go library for NoiseSocket revision 0](https://github.com/go-noisesocket/noisesocket/)

[Nginx module for NoiseSocket revision 0](https://github.com/VirgilSecurity/virgil-nginx-noise-socket)

# Developer Resources
[[Test vectors]]

[[Unofficial crypto algorithms list]]

[noise-gen](https://github.com/justincormack/noise-gen) - generates handshake patterns

[Noise Explorer](https://noiseexplorer.com) - analyzes handshake patterns

[noisecat](https://github.com/gedigi/noisecat)

# Explanation
[Presentation at Real World Crypto 2018 by Trevor Perrin](https://www.youtube.com/watch?v=3gipxdJ22iM)

[Video explanation by David Wong](https://cryptoservices.github.io/cryptography/protocols/2016/04/27/noise-protocol.html)

# Proposed Extensions
[spectemplate](https://github.com/noiseprotocol/spectemplate) and [spectools](https://github.com/noiseprotocol/spectools) - use these to write extensions

## Symmetric Crypto

[[Additional Symmetric Keys]]

[[Additional Hashing]]

[[Symmetric-Crypto Overhaul]]

## Advanced 0-RTT

[[PSK Resumption]]

[[Short-lived Statics with Offline Signing Keys]]

## New Patterns

[[Static-Static DH Patterns]]

[[Multi-Algorithm Patterns]]

[[Wildcard Patterns]]


Framing and Negotiation
------------------------
NoiseSocket
 - Adds framing headers and plaintext-padding for Noise over
stream-based transports

NLS
 - Combines the "NoiseLingo" protobuf-based negotiation language with
NoiseSocket to form "NoiseLingoSocket", plus default NLS profiles
(NoiseLink and NoiseBox variants)
 - depends on: NoiseSocket


[Additional Symmetric Keys](https://github.com/rot256/noise-extension-ask/raw/f392d5e7aa48501c4e41b58ecf58ee8a077128d6/output/ask.pdf)

[Disco: Noise with Strobe](https://github.com/mimoo/NoiseGo/blob/master/disco/specification.md)

Libraries in progress (not yet on main website)
-------
[NoiseGo](https://github.com/mimoo/NoiseGo/tree/master/noise)

[noise-ruby](https://github.com/Yamaguchi/noise)

[Noise-Rust: Another Rust library](https://github.com/sopium/noise-rust)

Old Documents
------
[Old specification](https://github.com/noiseprotocol/noise_spec/wiki) (from 2013 to mid-2014 the Noise "spec" was kept in a wiki)