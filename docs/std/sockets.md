# std/sockets

Sockets: TCP connections, listeners, Unix sockets, UDP datagrams and name
lookup, for protocols that std does not speak yet.

```vyrn
import { print } from "std/io"
import { Connection, NetError, Socket } from "std/sockets"

fn greet() -> Result<String, NetError> {
    let c = await Connection.open("127.0.0.1", 6379)?
    await c.write(bytes("PING\r\n"))?
    return Ok(String.fromBytesOr(await c.read(1024)?, ""))
}

fn main() -> Int64 {
    match await greet() {
        Ok(said) => print(said),
        Err(e) => print("no answer: \{e}"),
    }
    return 0
}
```

Each operation is a wait (language.md, Waiting): the host runs other tasks
until the socket is ready, and a socket that waits costs no thread. A
connection, a listener and a UDP socket each close when they are released.
A task that a `timeout` or a `race` cancels releases what it holds, so
`readWithin` is the read that gives up and keeps the connection.

A program that opens one needs the `socket` capability, which a page's
artifact lacks.

## HostNotFound

`type`, at line 44.

```vyrn
type HostNotFound = {}
```

No address has that name.

## ConnectionRefused

`type`, at line 47.

```vyrn
type ConnectionRefused = {}
```

Nothing listens at that address.

## ConnectionClosed

`type`, at line 50.

```vyrn
type ConnectionClosed = {}
```

The other side closed the connection, or this program closed the socket.

## AddressInUse

`type`, at line 53.

```vyrn
type AddressInUse = {}
```

Another program or listener has that address.

## AddressDenied

`type`, at line 56.

```vyrn
type AddressDenied = {}
```

The system does not let this program use that address.

## NoRoute

`type`, at line 59.

```vyrn
type NoRoute = {}
```

The network has no way there, or nothing answered in the system's time.

## NotTrusted

`type`, at line 62.

```vyrn
type NotTrusted = { export why: String }
```

The other side is not who its certificate has to name (`std/tls`), and why.

## NetworkFault

`type`, at line 65.

```vyrn
type NetworkFault = { export why: String }
```

Anything else, in the system's words.

## NetError

`type`, at line 68.

```vyrn
type NetError = HostNotFound
    | ConnectionRefused
    | ConnectionClosed
    | AddressInUse
    | AddressDenied
    | NoRoute
    | NotTrusted
    | NetworkFault
```

Why an operation on a socket failed.

## askSocket

`fn`, at line 95.

```vyrn
fn askSocket(head: String, body: consume Array<UInt8>) -> Fields
```

Sends the operation whose fields `head` packs, with `body` as the last one,
and reads the reply. `std/web/server` asks the operations a command's server has
beside a program's through it.

## netReply

`fn`, at line 103.

```vyrn
fn netReply(f: consume Fields) -> Result<Fields, NetError>
```

The reply `f` of `askSocket`, or the error it says.

## takeSocket

`fn`, at line 169.

```vyrn
fn takeSocket(c: consume Connection) -> Int64
```

The number of `c`'s socket, for `askSocket`. The caller closes it from here.

## lookupHost

`fn`, at line 177.

```vyrn
fn lookupHost(host: String) -> Result<Array<String>, NetError>
```

The addresses of `host` as digits, such as `93.184.216.34` or `::1`, in the
order the system would try them. An address is its own.

## ReadLimit

`type`, at line 189.

```vyrn
type ReadLimit = Int64 where value > 0
```

The most bytes one read takes.

## Input

`protocol`, at line 192.

```vyrn
protocol Input {
    /// The next bytes that came, at most `most` of them. The array is empty when the
    /// other side sends no more. An encrypted connection that is cut off is `ConnectionClosed`.
    fn read(self, most: ReadLimit) -> Result<Array<UInt8>, NetError>

    /// `read`, or `None` if nothing came within `limit`.
    fn readWithin(self, limit: Duration, most: ReadLimit) -> Result<Option<Array<UInt8>>, NetError>

    /// Exactly `n` bytes; `ConnectionClosed` if the other side ends before.
    fn readExactly(self, n: Int64) -> Result<Array<UInt8>, NetError>
}
```

What another program sends.

## Output

`protocol`, at line 205.

```vyrn
protocol Output {
    /// Sends `b` whole.
    fn write(self, b: Array<UInt8>) -> Result<Bool, NetError>
}
```

What another program gets.

## Socket

`protocol`, at line 220.

```vyrn
protocol Socket: Input + Output {
    /// Says that no more bytes follow. The other side's still come.
    fn finish(self) -> Result<Bool, NetError>

    /// The two directions as values of their own, so a task may read while
    /// another writes.
    fn directions(consume self) -> Directions
}
```

A connection to another program: a `Connection`, or a `TlsConnection` of
`std/tls`. `any Socket` holds either, and an import of `Socket` brings what it
reads and writes with.

```vyrn
fn greet(c: any Socket) -> Result<Array<UInt8>, NetError> {
    await c.write(bytes("PING\r\n"))?
    return await c.read(1024)
}
```

## Directions

`type`, at line 232.

```vyrn
type Directions = { export input: any Input, export output: any Output }
```

The two directions of a connection that was split. The connection closes
when both are released, and the release of `output` says that no more bytes
follow.

## Connection

`type`, at line 249.

```vyrn
type Connection = { socket: Held, export peerHost: String, export peerPort: Int64 }
```

A connection to another program, over TCP or a Unix socket. `peerHost` and
`peerPort` are the other side's address; "" and 0 for a Unix socket's.

## Connection.open

`fn`, at line 265.

```vyrn
fn open(host: String, port: Int64 where 0 <= value <= 65535) -> Result<Connection, NetError>
```

Connects to `port` of `host`, a name or an address. Each address of a
name is tried in turn; the error is the last one's.

## Connection.openPath

`fn`, at line 291.

```vyrn
fn openPath(path: String) -> Result<Connection, NetError>
```

Connects to the Unix socket at `path`.

## Listener

`type`, at line 367.

```vyrn
type Listener = { socket: Held, export port: Int64 }
```

What takes connections: a port of this machine or a Unix socket.

## Listener.open

`fn`, at line 373.

```vyrn
fn open(host: String, port: Int64 where 0 <= value <= 65535) -> Result<Listener, NetError>
```

Listens on `port` of `host`: `127.0.0.1` reaches it from this machine
alone, `0.0.0.0` or `::` from the network. Port 0 takes a free one, which
`port` then names.

## Listener.openPath

`fn`, at line 385.

```vyrn
fn openPath(path: String) -> Result<Listener, NetError>
```

Listens on a new Unix socket at `path`, which goes when the listener
closes. `AddressInUse` if a file is there, such as one that a program
that was killed left.

## Listener.accept

`fn`, at line 391.

```vyrn
fn accept(self) -> Result<Connection, NetError>
```

The next connection, waited for.

## Datagram

`type`, at line 402.

```vyrn
type Datagram = { export host: String, export port: Int64, export data: Array<UInt8> }
```

One message of UDP and the address it came from.

## Datagrams

`type`, at line 406.

```vyrn
type Datagrams = { socket: Held, export port: Int64 }
```

A UDP socket. A datagram arrives whole or not at all, perhaps twice, and in
any order.

## Datagrams.open

`fn`, at line 412.

```vyrn
fn open(host: String, port: Int64 where 0 <= value <= 65535) -> Result<Datagrams, NetError>
```

Takes `port` of this machine at the address `host`, or a free one for 0:
what a program that only asks passes, with `0.0.0.0`, or `::` if it
sends to IPv6 addresses.

## Datagrams.send

`fn`, at line 419.

```vyrn
fn send(self, host: String, port: Int64, b: Array<UInt8>) -> Result<Bool, NetError>
```

Sends `b` to `port` at the address `host`, which `lookupHost` finds for a
name. `Ok` says that it left, not that it arrived.

## Datagrams.receive

`fn`, at line 427.

```vyrn
fn receive(self) -> Result<Datagram, NetError>
```

The next datagram, waited for.

## Datagrams.receiveWithin

`fn`, at line 432.

```vyrn
fn receiveWithin(self, limit: Duration) -> Result<Option<Datagram>, NetError>
```

`receive`, or `None` if nothing came within `limit`.

---

From https://vyrn-lang.github.io/docs/std/sockets.html — generated by `site/export.vyrn` from the Vyrn repository.
