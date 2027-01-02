# std/web/websocket

Two-way WebSockets: a function that talks with one client, and topics that
carry a message to many.

```vyrn
import { Request } from "std/http"
import { WebSocket, publishTo } from "std/web/websocket"

fn chat(client: WebSocket, req: Request, ps: Map<String, String>) {
    client.subscribe("room")
    while let Some(m) = await client.receive() {
        publishTo("room", m)
    }
}
```

`ws("/chat", chat)` mounts it, `std/web/routes`'s `mount` answers the handshake,
and `std/web/server` runs the function in a task of its own for each client. The
socket closes when the function returns. Once the client is gone, `receive`
answers `None` and `send` answers false.

## TextMessage

`type`, at line 34.

```vyrn
type TextMessage = { export text: String }
```

A message of text.

## BytesMessage

`type`, at line 37.

```vyrn
type BytesMessage = { export bytes: Array<UInt8> }
```

A message of bytes.

## SocketMessage

`type`, at line 40.

```vyrn
type SocketMessage = TextMessage | BytesMessage
```

What one WebSocket message carries.

## Talk

`type`, at line 44.

```vyrn
type Talk = fn(WebSocket, Request, Map<String, String>)
```

The function that talks with one client: it gets the client, the request that
opened the socket and the bindings of its pattern.

## WebSocket

`type`, at line 48.

```vyrn
type WebSocket = { line: Handle<Line> }
```

One client's socket. A plain value: tasks may share it, and one that outlives
the socket finds it closed.

## WebSocket.receive

`fn`, at line 122.

```vyrn
fn receive(self) -> Option<SocketMessage>
```

The next message, or `None` once the socket is closed and every message
that came is read. Waits until a message comes.

## WebSocket.send

`fn`, at line 155.

```vyrn
fn send(self, m: SocketMessage) -> Bool
```

Sends `m`. Waits while the client is a megabyte behind. Answers whether
the socket is still open; a true says nothing of whether `m` arrived.

## WebSocket.sendText

`fn`, at line 169.

```vyrn
fn sendText(self, s: String) -> Bool
```

`send` of the text `s`.

## WebSocket.close

`fn`, at line 176.

```vyrn
fn close(self, code: CloseCode)
```

Closes the socket with `code` once what was sent is written: 1000 for a
talk that is over, 1001 for a server that stops, 4000 to 4999 for a
meaning of the program's own. Does not wait.

## WebSocket.subscribe

`fn`, at line 181.

```vyrn
fn subscribe(self, topic: String)
```

Hears every message `publishTo` sends to `topic` from here on.

## WebSocket.unsubscribe

`fn`, at line 193.

```vyrn
fn unsubscribe(self, topic: String)
```

Hears no more messages of `topic`.

## WebSocket.publish

`fn`, at line 202.

```vyrn
fn publish(self, topic: String, m: SocketMessage) -> Int64
```

`publishTo` for every client that hears `topic` but this one.

## publishTo

`fn`, at line 209.

```vyrn
fn publishTo(topic: String, m: SocketMessage) -> Int64
```

Sends `m` to every client that hears `topic`, and answers how many that are.
Does not wait: a client 16 megabytes behind is closed with 1013.

## hearers

`fn`, at line 214.

```vyrn
fn hearers(topic: String) -> Int64
```

How many clients hear `topic`.

## openSocket

`fn`, at line 307.

```vyrn
fn openSocket(talk: Talk, req: Request, ps: Map<String, String>)
```

The running handler answers its request with a socket that runs `talk`: the
server writes the handler's response, the handshake, and then starts it.
`std/web/live-routes`'s `ws` is the one to call.

## asksSocket

`fn`, at line 317.

```vyrn
fn asksSocket(task: Int64) -> Bool
```

Whether the handler that task `task` ran asked for a socket.

## dropOpening

`fn`, at line 328.

```vyrn
fn dropOpening(task: Int64)
```

Forgets the socket the handler of task `task` asked for, whose handshake is
not written.

## runTalk

`fn`, at line 334.

```vyrn
fn runTalk(task: Int64, client: WebSocket)
```

Runs the function the handler of task `task` gave for its socket `client`, in
a step of its own: a trap ends the whole step it comes in.

## socketBegin

`fn`, at line 353.

```vyrn
fn socketBegin(most: Int64, masked: Bool) -> WebSocket
```

A socket whose handshake is written, with frames of at most `most` bytes.
`masked` says that a client is at the other end.

## socketEnd

`fn`, at line 378.

```vyrn
fn socketEnd(client: WebSocket)
```

Forgets the socket: everything that still names it finds it closed.

## socketGone

`fn`, at line 400.

```vyrn
fn socketGone(client: WebSocket)
```

The client is gone, and no frame reaches it.

## socketSays

`fn`, at line 409.

```vyrn
fn socketSays(client: WebSocket) -> Option<Array<UInt8>>
```

The bytes to write next, or `None` once the socket is closed and all of them
were, its close frame last. Waits until there are bytes.

## socketHears

`fn`, at line 440.

```vyrn
fn socketHears(client: WebSocket, b: consume Array<UInt8>) -> Bool
```

Takes the bytes `b` the client sent. An empty array means that it left. Answers
whether to read on. Waits while the program is a megabyte of messages behind.

## socketsBeat

`fn`, at line 549.

```vyrn
fn socketsBeat() -> Int64
```

Asks every client that was silent since the last beat whether it is there.
One that did not answer the last question is gone. Answers how many sockets
are open.

## closeSockets

`fn`, at line 564.

```vyrn
fn closeSockets(code: CloseCode)
```

Closes every socket with `code`, once what was sent to it is written.

---

From https://vyrn-lang.github.io/docs/std/web/websocket.html — generated by `site/export.vyrn` from the Vyrn repository.
