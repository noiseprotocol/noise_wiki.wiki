This document describes the features provided by various Noise implementations.

# [Cryptographic Primitives](http://noiseprotocol.org/noise.html#dh-functions-cipher-functions-and-hash-functions)
| Library | 25519 | 448 | ChaChaPoly | AESGCM | SHA256 | SHA512 | BLAKE2s | BLAKE2b |
|---------|-------|-----|------------|--------|--------|--------|---------|---------|
| [cacophony](https://github.com/centromere/cacophony) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [Noise-C](https://github.com/rweather/noise-c) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

# [Pre-shared keys](http://noiseprotocol.org/noise.html#pre-shared-symmetric-keys)
| Library | PSKs |
|---------|------|
| [cacophony](https://github.com/centromere/cacophony) | ✓ |
| [Noise-C](https://github.com/rweather/noise-c) | ✓ |

# [One-way Patterns](http://noiseprotocol.org/noise.html#one-way-handshake-patterns)
| Library | N | K | X |
|---------|---|---|---|
| [cacophony](https://github.com/centromere/cacophony) | ✓ | ✓ | ✓ |
| [Noise-C](https://github.com/rweather/noise-c) | ✓ | ✓ | ✓ |

# [Fundamental Patterns](http://noiseprotocol.org/noise.html#interactive-handshake-patterns-fundamental)
| Library | NN | KN | NK | KK | NX | KX | XN | IN | XK | IK | XX | IX |
|---------|----|----|----|----|----|----|----|----|----|----|----|----|
| [cacophony](https://github.com/centromere/cacophony) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| [Noise-C](https://github.com/rweather/noise-c) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

# [Advanced Uses](http://noiseprotocol.org/noise.html#advanced-uses)
| Library | Channel binding | Noise Pipes |
|---------|-----------------|------------|
| [cacophony](https://github.com/centromere/cacophony) | ✓ | fallback pattern only |
| [Noise-C](https://github.com/rweather/noise-c) | ✓ | ✓ | 