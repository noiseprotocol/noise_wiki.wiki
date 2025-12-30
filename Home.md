# Explanations
[Presentation at Real World Crypto 2018 by Trevor Perrin](https://www.youtube.com/watch?v=3gipxdJ22iM)

[Video explanation by David Wong](https://cryptoservices.github.io/cryptography/protocols/2016/04/27/noise-protocol.html)

# Developer Resources
[[Test vectors]]

[[Unofficial Crypto Algorithms List]]

[noise-gen](https://github.com/justincormack/noise-gen) - generates handshake patterns

[Noise Explorer](https://noiseexplorer.com) - analyzes handshake patterns

# Proposed Extensions and Spec Updates
[spectemplate](https://github.com/noiseprotocol/spectemplate) and [spectools](https://github.com/noiseprotocol/spectools) - use these to write extensions

**Symmetric Crypto**

 * [[Symmetric-Crypto Overhaul]]

 * [[Additional Symmetric Keys]]

 * [[Additional Hashing]]

**Advanced 0-RTT**

 * [[PSK Resumption]]

 * [[Short-lived Statics with Offline Signing Keys]]

**New Patterns**

 * [[Static-Static DH Modifiers]] (extension spec in progress)

 * [[Hybrid Forward Secrecy]] (extension spec in progress)

 * [[Multi-Algorithm Patterns]] (extension spec in progress for signatures)

 * [[Wildcard Patterns]]

**Framing and Negotiation**

 * [[NoiseSocket]] (extension spec in progress)

 * [[NLS]] (extension spec in progress)

**Noise Core Specification**

 * [[Rev35]]

Libraries and tools in progress (not yet on main website)
-------
[Nyquist](https://gitlab.com/yawning/nyquist) - Another Go library

[Dissononce](https://github.com/tgalal/dissononce) - Another Python library

[NoiseGo](https://github.com/mimoo/NoiseGo/tree/master/noise)

[noise-ruby](https://github.com/Yamaguchi/noise)

[Noise-Rust](https://github.com/sopium/noise-rust) - Another Rust library

[noisecat](https://github.com/gedigi/noisecat)

[enoise](https://github.com/aeternity/enoise) - An Erlang implementation

[Noise.framework](https://github.com/OuterCorner/Noise) - An Objective-C/Swift wrapper around [noise-c](https://github.com/rweather/noise-c)

[racket-salty-crypto/noise-protocol](https://git.leastfixedpoint.com/tonyg/racket-salty-crypto/src/branch/main/noise-protocol) - an implementation for Racket

[typescript-salty-crypto](https://git.leastfixedpoint.com/tonyg/typescript-salty-crypto) - an implementation for (pure) TypeScript

Old Documents
------
[Old specification](https://github.com/noiseprotocol/noise_spec/wiki) (from 2013 to mid-2014 the Noise "spec" was kept in a wiki)