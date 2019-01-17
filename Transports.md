## Definition

Transports are the interfaces between protocol implementations and Kalm.
In Kalm v3+, transports are deployed separately from the core packages.

Available transports include

- [ipc](https://npmjs.org/package/@kalm/ipc)
- [tcp](https://npmjs.org/package/@kalm/tcp)
- [udp](https://npmjs.org/package/@kalm/udp)
- [websocket](https://npmjs.org/package/@kalm/ws)

See [this flowchart](https://github.com/kalm/kalm.js/wiki/How-it-works) to see where they tie in.

## Custom transports

You can follow the TS definition for transports to build your own [here](https://github.com/kalm/kalm.js/blob/v3.0.0-lerna/types.ts#L84)