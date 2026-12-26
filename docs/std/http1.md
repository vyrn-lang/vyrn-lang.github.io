# std/http1

HTTP/1.1 and WebSocket messages as bytes: what `std/serve` reads off a connection and writes to one.

A request is its line, its headers and `Content-Length` bytes of body; any other body is refused with 501. Every response but a stream's announces its length, so the next request may follow on its connection. A stream's end is its connection's.

## NoReply

`type`, at line 16.

```vyrn
type NoReply = "badUrl" | "unreachable" | "untrusted" | "badResponse"
```

Why a request has no response, for `std/fetch` to say: its URL is none, nothing answered or the answer broke off, the server is not who its certificate has to name, or what came is no HTTP response.

## headLimit

`fn`, at line 19.

```vyrn
fn headLimit() -> Int64
```

The most bytes a request's line and headers may take.

## RequestHead

`type`, at line 25.

```vyrn
type RequestHead = {
    export method: String,
    export path: String,
    export headers: Map<String, String>,
    export length: Int64,
    export keeps: Bool,
}
```

The line and the headers of a request, how many bytes of body follow, and whether its connection stays open for the next one.

## Refused

`type`, at line 35.

```vyrn
type Refused = {
    export status: Int64,
    export why: String,
    export method: String,
    export path: String,
}
```

Why a request reaches no handler: the status and the text that answer it, and its method and path for the access line, `-` where it has none.

## malformed

`fn`, at line 43.

```vyrn
fn malformed() -> Refused
```

The refusal of bytes that are no request.

## headEnd

`fn`, at line 49.

```vyrn
fn headEnd(b: Array<UInt8>, from: Int64 where value >= 0) -> Option<Int64>
```

Where the blank line that ends a request's headers starts in `b`, looked for from byte `from` on.

## headTooLarge

`fn`, at line 61.

```vyrn
fn headTooLarge() -> Refused
```

The refusal of a head above `headLimit` (RFC 6585, section 5).

## parseHead

`fn`, at line 68.

```vyrn
fn parseHead(text: String) -> Result<RequestHead, Refused>
```

The request line and headers `text` spells, without the blank line. Names are lower-cased, and the values of a repeated name joined with `, ` (RFC 9110, section 5.3).

## reason

`fn`, at line 135.

```vyrn
fn reason(status: Int64) -> String
```

The reason phrase of `status`, "" for one this module does not know.

## responseBytes

`fn`, at line 205.

```vyrn
fn responseBytes(r: Response, method: String, keeps: Bool) -> Array<UInt8>
```

The bytes of the whole response `r` to a request of method `method`, which says where its connection closes after it. A `HEAD` is answered with the length of the body and no body (RFC 9110, section 9.3.2), and a 204 or a 304 with neither (sections 8.6 and 15.4.5).

## streamBytes

`fn`, at line 219.

```vyrn
fn streamBytes(r: Response) -> Array<UInt8>
```

The bytes that open a stream: `r`'s headers, then its body, which a stream of events starts with. No length: the stream ends with its connection. A 101's headers stand alone, because WebSocket frames follow them.

## CloseCode

`type`, at line 250.

```vyrn
type CloseCode = Int64 where value >= 1000 && value <= 1003 || value >= 1007 && value <= 1014 || value >= 3000 && value <= 4999
```

A code that a close frame may carry (RFC 6455, section 7.4): those the protocol and its registry define, less the ones that only name a missing frame, and 3000 to 4999 for libraries and programs.

## closeFrame

`fn`, at line 253.

```vyrn
fn closeFrame(code: CloseCode) -> Array<UInt8>
```

The frame that closes a WebSocket with `code`.

## pongFrame

`fn`, at line 258.

```vyrn
fn pongFrame(payload: Array<UInt8>) -> Array<UInt8>
```

The frame that answers a ping of `payload`.

## pingFrame

`fn`, at line 263.

```vyrn
fn pingFrame() -> Array<UInt8>
```

The frame that asks a client whether it is still there.

## messageFrames

`fn`, at line 270.

```vyrn
fn messageFrames(opcode: UInt8, whole: Array<UInt8>, limit: Int64) -> Array<UInt8>
```

The message `whole` as one frame of `opcode`, 1 for text and 2 for bytes, or as frames of at most `limit` bytes where `limit` is above 0. A frame may split a character: the whole message is what must be UTF-8.

## part

`fn`, at line 285.

```vyrn
fn part(b: Array<UInt8>, start: Int64, end: Int64) -> Array<UInt8>
```

The bytes of `b` from `start` to the one before `end`.

## Frame

`type`, at line 298.

```vyrn
type Frame = { export opcode: UInt8, export last: Bool, export payload: Array<UInt8>, export end: Int64 }
```

A frame that came on a WebSocket: its opcode, whether it ends its message, its payload unmasked, and the byte it ends before.

## messageLimit

`fn`, at line 301.

```vyrn
fn messageLimit() -> Int64
```

The most bytes one message that comes may have.

## inbound

`fn`, at line 308.

```vyrn
fn inbound(b: Array<UInt8>, from: Int64, masked: Bool) -> Result<Option<Frame>, Int64>
```

The frame of `b` that starts at `from`, `None` while not all of it came, or the code that closes the socket after a frame RFC 6455 forbids: 1002, and 1009 for one above `messageLimit`. `masked` says that a client sent it.

## foreign

`fn`, at line 366.

```vyrn
fn foreign(headers: Map<String, String>) -> Option<String>
```

Why a server that only this machine reaches refuses `head`, or `None`.

A page of any site can make its reader's browser send requests to `localhost`: a form, a `fetch`, a WebSocket. So `Host` must name the loopback address, and an `Origin` must name the same authority. A client that sends no `Origin` is no page.

---

From https://vyrn-lang.github.io/docs/std/http1.html — generated by `site/export.vyrn` from the Vyrn repository.
