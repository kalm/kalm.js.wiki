## What are they

Serials - short for serializers - are the transformation blocks that turn the message you want to send over the internet from a code object to a binary Buffer. The only bundled serial present in Kalm by default is `JSON`.

See [this flowchart](https://github.com/kalm/kalm.js/wiki/How-it-works) to see where serials tie in.

## Custom serials

Building your own serials is very simple. Serials require these two methods:

### encode

```node
/**
 * Transforms an arbitrary payload into it's binary representation
 * @param {?} payload The message to send over. Could be an object, a string, a Buffer, ...Type needs to be preserve on the decoder!
 * @returns {UInt8Array|Buffer} The Binary representation. The next steps of processing accept both (Buffers) and (UInt8Arrays)
 */
function encode(payload) {}
```

### decode

```node
/**
 * Parses back a binary Buffer into it's original form
 * @param {UInt8Array|Buffer} payload The Buffer to parse
 * @returns {?} The original value of the payload before serialization
 */
function decode(payload) {}
```