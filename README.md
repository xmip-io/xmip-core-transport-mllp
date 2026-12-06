# xmip-core-transport-mllp

MLLP (Minimal Lower Layer Protocol) transport: how HL7 (Health Level Seven) version 2 travels in a hospital, over TCP (Transmission Control Protocol). `<VT>` (0x0B) opens a message and `<FS><CR>` (0x1C 0x0D) closes it; one framed message is one Stream. A Receive Location listens and answers each message with the HL7 acknowledgement on the same connection; a Send Location connects, sends a message and reads its acknowledgement. The frame is this transport's, the acknowledgement's content HL7's, composed by [xmip-core-contract-hl7-v2](https://github.com/xmip-io/xmip-core-contract-hl7-v2). A technology of [xmip-core-transport](https://github.com/xmip-io/xmip-core-transport).

## Connections

A Location's address is where a Receive Location listens and where a Send
Location connects. Both ends keep the connection:

- A Receive Location binds as it is opened (`Configured::listening`) and
  keeps its listener and its senders' connections
  (`transport::serving::Serving`), each frame one receive's turn, from
  whichever sender sends first. A connection waiting for its acknowledgement
  takes no next frame (`src/peer.rs`): what its sender says meanwhile waits
  in the socket.
- A Send Location keeps one connection per target (`transport::Pool`), frame
  after frame, each acknowledgement read before the next frame goes.

The end of a block is the pair: an `<FS>` followed by anything else is inside
the message, as is a `<CR>` on its own, which ends every HL7 segment. A frame
over `net::MAX_BODY` is refused rather than read without end.

## Acknowledgement

The caller holds the connection open for the HL7 acknowledgement, so it is
told after the whole receive cycle. Each framed message arrives whole. On
Accepted the receiver writes an `AA` (application accept) back on the
connection; on Refused an `AE` (application error: understood and refused),
which tells the sender not to send it again; on Failed an `AR` (application
reject: not processed for a reason other than its content), which tells the
sender to send it again. The codes are HL7 v2 Table 0008 (MSA-1), under the
original acknowledgment rules of chapter 2, section 2.9.2. All three are
composed by `hl7_v2::acknowledge`, from the message they answer. A connection
dropped without a verdict is closed unanswered, and the sender sends again.

A send writes the block's start byte, then the Message as it is read from the
Ledger, a piece at a time, never whole in memory, then the block's end
(`Sending::Streamed`). It reads the answer's MSA-1: `AR` or `CR` fails it as
retryable, `AE` or `CE` as permanent; an answer that is not HL7 counts as
delivered.

## Security

- **The wire.** Clear on receive and on send: the listener takes no TLS
  (Transport Layer Security), and a send connects in plain TCP.
- **What it presents.** Nothing. An MLLP frame has no place for an identity,
  so a Location naming a secret is refused as its node starts.
- **Not spoken yet.** MLLP's standard defines no protection. TLS around it,
  the guard the tcp technology's receive keeps, is not spoken on either side
  (open problem 278).

## The declaration

`src/declaration.rs` declares the setting and the scheme `mllp`, which `Configured` reads; the crate builds with its `declaration` feature alone, as the capability's guide says: [The declaration](https://github.com/xmip-io/xmip-core-transport/blob/main/doc/adding-a-transport.md#the-declaration). It names nothing of HL7's, whose acknowledgement the code alone writes.

| setting | side | default | what it sets |
| --- | --- | --- | --- |
| `timeout` | both | optional | the wait for a connection, a frame or an acknowledgement |

## Verification

The included workflow is manual-only and calls the versioned shared workflow at
`xmip-io/.github@v1`.
