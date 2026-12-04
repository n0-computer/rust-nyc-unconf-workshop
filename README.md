# Let's build a QUIC protocol

Code for the "Let's build a QUIC protocol" workshop at the Rust NYC Unconf.
We write custom networking protocols on QUIC with [iroh](https://github.com/n0-computer/iroh).

## Get started

```
git clone https://github.com/n0-computer/rust-nyc-unconf-workshop
cd rust-nyc-unconf-workshop
```

## 1. An echo protocol

[`examples/echo.rs`](examples/echo.rs) is a protocol that echoes back any data sent on the first stream.
It covers endpoints, connections, ALPNs, streams, protocol handlers and the router.

```
cargo run --example echo
```

## 2. Framed messages

[`framed_messages`](framed_messages) keeps one bidirectional stream open and sends length-prefixed messages (chess moves) back and forth.

```
cargo run -p framed-messages
```

## 3. Using existing protocols: live browser chat

[browser-chat](https://github.com/n0-computer/iroh-examples/tree/main/browser-chat) is a chat app built on [`iroh-gossip`](https://github.com/n0-computer/iroh-gossip) that runs in the browser and on the command line.

**[Try the live browser chat](https://n0-computer.github.io/iroh-examples/main/browser-chat/index.html)**

## Where this code comes from

- `examples/echo.rs` is the [echo example from iroh](https://github.com/n0-computer/iroh/blob/main/iroh/examples/echo.rs).
- `framed_messages` is the [framed-messages example from iroh-examples](https://github.com/n0-computer/iroh-examples/tree/main/framed-messages).

## License

This project is licensed under either of

 * Apache License, Version 2.0, ([LICENSE-APACHE](LICENSE-APACHE) or
   http://www.apache.org/licenses/LICENSE-2.0)
 * MIT license ([LICENSE-MIT](LICENSE-MIT) or
   http://opensource.org/licenses/MIT)

at your option.
